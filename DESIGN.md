# Search & Destroy v6 — Design Document

This document is the authoritative specification for the v6 alpha implementation.
Claude Code should read this document first, ask clarifying questions if needed,
and work from it without relitigating the decisions recorded here.

---

## Table of Contents

1. [Project Context](#1-project-context)
2. [Architectural Goals](#2-architectural-goals)
3. [File Structure](#3-file-structure)
4. [Bootstrap & Self-Download Mechanism](#4-bootstrap--self-download-mechanism)
5. [Database Schema](#5-database-schema)
6. [Migration Plan](#6-migration-plan)
7. [Settings Split](#7-settings-split)
8. [Area Data Strategy](#8-area-data-strategy)
9. [Character Identity](#9-character-identity)
10. [Module Responsibilities](#10-module-responsibilities)
11. [Key Decisions & Rationale](#11-key-decisions--rationale)
12. [Known Issues in Beta to Fix in v6](#12-known-issues-in-beta-to-fix-in-v6)
13. [Implementation Order](#13-implementation-order)

---

## 1. Project Context

Search & Destroy (SnD) is a MUSHclient plugin for the MUD Aardwolf. It is written
in Lua 5.1 (hard constraint — MUSHclient's embedded runtime) and uses SQLite via
the `sqlite3` global that MUSHclient exposes. The plugin helps players navigate to
campaign, global quest, and quest targets faster using the mapper database.

The repository is at: https://github.com/AardCrowley/Search-and-Destroy

The active branches are:
- `master` — stable baseline, SCHEMA_VERSION 4, rarely updated
- `beta` — what most users actually run via `snd force update beta`, SCHEMA_VERSION 6
- `alpha` — this branch, v6 development, target SCHEMA_VERSION 7

The alpha branch was created from beta, so all beta features are the starting point.
v6 is NOT a clean break — existing user data must be migrated forward.

### Runtime Constraints

- Lua 5.1 only. No `//` integer division, no `<< >>` bitwise (use `bit` library),
  no `goto`, no `table.move`, no string `utf8` library.
- SQLite is available as the global `sqlite3`.
- HTTP requests use `async.doAsyncRemoteRequest(url, callback, "HTTPS")` — non-blocking.
- `lfs` (LuaFileSystem) is available for directory/file operations.
- `GetInfo(60)` returns the plugins folder path.
- `GetInfo(66)` returns the MUSHclient data folder path (where SnDdb.db lives).
- `serialize`, `json`, `tprint`, `movewindow`, `wait` are available via `require`.

---

## 2. Architectural Goals

### What v6 is trying to achieve

1. **Single-file install** — Users download only `Search_and_Destroy.xml`. All Lua
   modules are fetched automatically from GitHub on first install.

2. **Modular code** — The monolithic XML script block is split into focused Lua files.
   The XML contains only: plugin metadata, timers, triggers, aliases, and a bootstrap
   loader that downloads and `dofile()`s the modules.

3. **Clean database** — SQLite is the single source of truth. No more dual sources
   (hardcoded Lua tables AND a DB table for the same data). `mcvar_` plugin variables
   are migrated into the `settings` table and retired.

4. **Multi-character support** — Mob sightings and kills are global (shared across
   characters). History (quests, campaigns) is per-character. Settings can be either
   global or per-character depending on their nature.

5. **Remove one-time bloat** — Code that only runs once (initial area indexing, DB
   setup) should not live permanently in the plugin. Area data is fetched from a hosted
   JSON file and stored in the DB. Subsequent runs read from the DB.

6. **Preserve all user data** — No one loses mob sightings, kills, keyword exceptions,
   area start rooms, maze rooms, or history records.

---

## 3. File Structure

### Repository layout

```
Search_and_Destroy.xml     Plugin shell: metadata, timers, triggers, aliases,
                           bootstrap loader (dofile calls only, no game logic)
lua/
  constants.lua            NOTE_COLORS, TEXT_COLOR_DETAILS, SCHEMA_VERSION,
                           activity type/status enums, shared read-only tables
  util.lua                 fixsql, gmcp, ifc, ellipsify, strip_colours,
                           helpWrap, split, spairs, round_banker, tier_level,
                           format_duration, sanitize_filename, set_variable,
                           InfoNote, ErrorNote, ImportantNote, DebugNote
  db.lua                   DB open/close helpers, execute_in_transaction,
                           migrate_database (entry point for all migrations),
                           dbcheck, schema creation functions
  settings.lua             snd_get_setting(), snd_set_setting(),
                           mcvar_ migration, settings cache
  characters.lua           Character table ops, get_or_create_character(),
                           pending character resolution, char_id cache
  areas.lua                areas table ops, area JSON fetch + in-game fallback,
                           get_start_room(), xrun_to(), is_vidblain_area(),
                           areaNameXref lookup, area_range_index management
  mobs.lua                 mob_sightings and mob_kills table ops,
                           write_mob_list_to_db(), record_target_killed(),
                           lookup_not_found_mob()
  keywords.lua             mob_keywords table ops, gmkw() keyword guesser,
                           set_mob_keyword(), gmkw_exceptions, gmkw_area_filters
  targets.lua              build_main_target_list(), build_area_targets(),
                           build_room_targets(), cp/gq processing, parse_mob_target(),
                           area_room_type_check(), color_for_target()
  navigation.lua           xcp_goto_target(), execute_in_area(), execute_in_room(),
                           vidblain_nav(), goto_room_id(), goto_number(),
                           goto_next(), goto_previous(), search_rooms_exact(),
                           search_rooms_fuzzy(), search_rooms_results()
  express.lua              is_express_target(), xset_express()
  hunting.lua              hunt trick functions (ht_*), auto hunt functions
                           (auto_hunt_*), quick where functions (qw_*)
  scanning.lua             scan_*, consider_*, smartscan, roomchars_*,
                           mob_activity_tags(), write_mob_list_to_db()
  history.lua              history_start(), history_end(), history_quest_end(),
                           alias_print_history(), alias_print_stats(),
                           history_stats(), history_stats_over_time(),
                           all reward trigger handlers
  window.lua               xg_create_window(), xg_draw_window(), all draw_*
                           functions, button handlers, hotspot handlers,
                           miniwindow resize/drag logic
  help.lua                 onHelp() and all xhelp text
VERSION                    Plain text version number
changelog                  JSON changelog
README.md
ReleaseChecklist.md
DESIGN.md                  This file
```

### Local module path (on user's machine)

Modules are downloaded to a subdirectory of the plugins folder:

```
{GetInfo(60)}snd_modules/
  constants.lua
  util.lua
  db.lua
  ... etc
```

This keeps SnD's modules separate from other plugins and from MUSHclient's own
Lua files.

---

## 4. Bootstrap & Self-Download Mechanism

### How it works

The XML `<script>` block contains ONLY the bootstrap loader. No game logic lives
there. On load:

1. Check if `snd_modules/` directory exists; create it if not.
2. For each module in the ordered `modules` table, check if the file exists locally.
3. All missing modules are downloaded in parallel via `async.doAsyncRemoteRequest()`.
4. A completion counter tracks how many downloads have finished.
5. When ALL downloads are complete (counter equals number needed), the `dofile()`
   loop runs through the full `modules` table IN ORDER (respecting dependencies).
6. After all modules are loaded, `OnPluginInstall` logic begins.

### Why parallel download + ordered dofile works

Downloads fire in parallel and arrive in arbitrary order — that's fine because we
don't `dofile()` anything until every file is on disk. The `dofile()` loop uses
the original ordered `modules` table, so dependency order (util before db, db before
settings, etc.) is always respected regardless of download arrival order.

### Bootstrap pseudocode

```lua
local plugin_path = GetInfo(60)
local lua_path = plugin_path .. "snd_modules/"
local base_url = "https://raw.githubusercontent.com/AardCrowley/Search-and-Destroy/alpha/lua/"

local modules = {
    "constants.lua",
    "util.lua",
    "db.lua",
    "settings.lua",
    "characters.lua",
    "areas.lua",
    "mobs.lua",
    "keywords.lua",
    "targets.lua",
    "navigation.lua",
    "express.lua",
    "hunting.lua",
    "scanning.lua",
    "history.lua",
    "window.lua",
    "help.lua",
}

local function module_exists(filename)
    local f = io.open(lua_path .. filename, "r")
    if f then f:close() return true end
    return false
end

local function bootstrap_modules(on_complete)
    -- Create directory if needed
    lfs.mkdir(lua_path)

    local needed = {}
    for _, filename in ipairs(modules) do
        if not module_exists(filename) then
            table.insert(needed, filename)
        end
    end

    if #needed == 0 then
        -- All modules present, load immediately
        for _, filename in ipairs(modules) do
            dofile(lua_path .. filename)
        end
        on_complete()
        return
    end

    local completed = 0
    local failed = {}

    for _, filename in ipairs(needed) do
        local fname = filename  -- capture for closure
        async.doAsyncRemoteRequest(
            base_url .. fname,
            function(retval, page, status)
                completed = completed + 1
                if status == 200 then
                    local f = io.open(lua_path .. fname, "wb")
                    f:write(page)
                    f:close()
                else
                    table.insert(failed, fname)
                end

                if completed == #needed then
                    if #failed > 0 then
                        -- Show error but attempt to continue with whatever downloaded
                        ColourNote("#FFFFFF", "#650101",
                            "SnD: Failed to download modules: " ..
                            table.concat(failed, ", "))
                        ColourNote("#FFFFFF", "#650101",
                            "SnD: Try reloading the plugin or check your connection.")
                        return
                    end
                    for _, mod in ipairs(modules) do
                        dofile(lua_path .. mod)
                    end
                    on_complete()
                end
            end,
            "HTTPS"
        )
    end
end

-- async is required before bootstrap runs
async_ok, async = pcall(require, "async")
if not async_ok then
    error("SnD: async library not available. Cannot load modules.")
end

-- json is also needed before modules load (used in areas.lua and history.lua)
json = require "json"
```

### OnPluginInstall

```lua
function OnPluginInstall()
    bootstrap_modules(function()
        -- All modules are now loaded. Real init begins here.
        init_plugin_after_load()
    end)
end
```

`init_plugin_after_load()` lives in `db.lua` (or a top-level init function
that db.lua exposes) and handles: window creation, DB migration, changelog fetch,
area data fetch if needed, and GMCP request.

### Module updates

When SnD updates, modules on disk may be stale. The update mechanism
(`snd update`, `snd force update`) should delete the `snd_modules/` directory
(or individual files) before reloading the plugin, forcing a fresh download.
This is simpler than version-checking individual files.

---

## 5. Database Schema

**Target: SCHEMA_VERSION 7**

The database file remains at `{GetInfo(66)}/SnDdb.db`.

### Complete schema

```sql
PRAGMA user_version = 7;
PRAGMA foreign_keys = ON;

-- Character identity
-- char_id is used throughout for per-character data.
-- Mob sightings/kills use char_id = NULL (global).
-- History uses char_id = (logged-in character).
-- Settings use char_id = NULL (global) or char_id = N (per-character).
CREATE TABLE IF NOT EXISTS characters (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    name        TEXT    NOT NULL UNIQUE COLLATE NOCASE,
    created_at  INTEGER NOT NULL DEFAULT (strftime('%s','now'))
);

-- Areas — single source of truth, replaces hardcoded areaDefaultStartRooms Lua table
-- and the old 'area' table.
CREATE TABLE IF NOT EXISTS areas (
    key         TEXT    PRIMARY KEY,          -- short keyword e.g. "diatz"
    name        TEXT    NOT NULL,             -- full name e.g. "The Three Pillars of Diatz"
    minlvl      INTEGER NOT NULL DEFAULT 1,
    maxlvl      INTEGER NOT NULL DEFAULT 201,
    lock        INTEGER NOT NULL DEFAULT 0,
    start_room  INTEGER,                      -- room ID for xrt/xrun
    noquest     INTEGER NOT NULL DEFAULT 0,   -- 1 = not questable
    vidblain    INTEGER NOT NULL DEFAULT 0,   -- 1 = in Vidblain dimension
    updated_at  INTEGER                       -- unix timestamp of last update
);

-- Mob sightings — global (no char_id), tracks where mobs have been seen
CREATE TABLE IF NOT EXISTS mob_sightings (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    mob         TEXT    NOT NULL COLLATE NOCASE,
    room_name   TEXT    NOT NULL COLLATE NOCASE,
    roomid      INTEGER NOT NULL,
    zone        TEXT    NOT NULL REFERENCES areas(key),
    seen_count  INTEGER NOT NULL DEFAULT 0,
    last_seen   INTEGER,                      -- unix timestamp
    UNIQUE(mob, roomid)
);

-- Mob kills — global (no char_id), tracks kills per mob per room
-- Kept separate from sightings because Express mode queries kills independently.
CREATE TABLE IF NOT EXISTS mob_kills (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    mob         TEXT    NOT NULL COLLATE NOCASE,
    roomid      INTEGER NOT NULL,
    zone        TEXT    NOT NULL REFERENCES areas(key),
    kill_count  INTEGER NOT NULL DEFAULT 0,
    last_killed INTEGER,                      -- unix timestamp
    UNIQUE(mob, roomid)
);

-- Mob keyword exceptions — global (char_id NULL) or per-character override
-- char_id NULL means "applies to all characters"
-- A character-specific row overrides the global row for that character.
CREATE TABLE IF NOT EXISTS mob_keywords (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    char_id     INTEGER REFERENCES characters(id),
    zone        TEXT    NOT NULL REFERENCES areas(key),
    mob_name    TEXT    NOT NULL COLLATE NOCASE,
    keyword     TEXT    NOT NULL,
    UNIQUE(char_id, zone, mob_name)
);

-- Maze start rooms
CREATE TABLE IF NOT EXISTS maze_rooms (
    roomid      INTEGER PRIMARY KEY,
    zone        TEXT    NOT NULL REFERENCES areas(key),
    added_by    INTEGER REFERENCES characters(id),
    added_at    INTEGER NOT NULL DEFAULT (strftime('%s','now'))
);

-- Activity history — per-character
-- type:   1=quest, 2=global quest, 3=campaign
-- status: 1=in_progress, 2=complete, 3=timeout, 4=failed, 5=reset, 6=skipped
CREATE TABLE IF NOT EXISTS history (
    id              INTEGER PRIMARY KEY AUTOINCREMENT,
    char_id         INTEGER NOT NULL REFERENCES characters(id),
    type            INTEGER NOT NULL,
    level_taken     INTEGER NOT NULL,
    start_time      INTEGER NOT NULL,
    end_time        INTEGER,
    status          INTEGER NOT NULL DEFAULT 1,
    qp_base         INTEGER NOT NULL DEFAULT 0,
    qp_bonus        INTEGER NOT NULL DEFAULT 0,  -- daily first-cp bonus
    tp_rewards      INTEGER NOT NULL DEFAULT 0,
    train_rewards   INTEGER NOT NULL DEFAULT 0,
    prac_rewards    INTEGER NOT NULL DEFAULT 0,
    gold_rewards    INTEGER NOT NULL DEFAULT 0
);

-- Settings — replaces all mcvar_ GetVariable/SetVariable usage
-- char_id NULL = global setting (applies to all characters, or non-character-specific)
-- char_id N    = per-character setting (overrides global for that character)
CREATE TABLE IF NOT EXISTS settings (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    char_id     INTEGER REFERENCES characters(id),
    name        TEXT    NOT NULL,
    value       TEXT    NOT NULL,
    UNIQUE(char_id, name)
);

-- Indexes for common query patterns
CREATE INDEX IF NOT EXISTS idx_mob_sightings_zone_mob
    ON mob_sightings (zone, mob, room_name);

CREATE INDEX IF NOT EXISTS idx_mob_sightings_roomid
    ON mob_sightings (roomid);

CREATE INDEX IF NOT EXISTS idx_mob_kills_zone_mob
    ON mob_kills (zone, mob);

CREATE INDEX IF NOT EXISTS idx_mob_kills_roomid_kill
    ON mob_kills (roomid, kill_count DESC);

CREATE INDEX IF NOT EXISTS idx_mob_keywords_zone_mob
    ON mob_keywords (zone, mob_name, char_id);

CREATE INDEX IF NOT EXISTS idx_history_char_type_start
    ON history (char_id, type, start_time DESC);

CREATE INDEX IF NOT EXISTS idx_history_end_status_type
    ON history (end_time, status, type);

CREATE INDEX IF NOT EXISTS idx_settings_char_name
    ON settings (char_id, name);

CREATE INDEX IF NOT EXISTS idx_areas_key
    ON areas (key);
```

### Notes on design decisions

**mob_sightings vs mob_kills are separate tables.** The beta conflated these in
a single `mobs` table. Separating them makes Express mode queries cleaner (kills
only) and mob-finding queries cleaner (sightings only), and allows independent
optimization.

**Global sightings/kills.** There is no `char_id` on `mob_sightings` or
`mob_kills`. All characters share the accumulated mob location data. This is the
correct behavior — if Character A has mapped where a mob lives, Character B benefits
from that knowledge.

**Per-character history.** `history` has `char_id`. Quest and campaign stats are
meaningful per-character (different characters level at different rates, take
different campaigns, etc.).

**qp_base vs qp_bonus.** The beta stored these combined. Splitting them allows
accurate "average QP per campaign" stats that aren't inflated by the daily bonus.

**mob_keywords allows NULL char_id.** A NULL char_id means "global default." A
row with char_id = N overrides the global for that character. The query pattern
is: find the char-specific row first; fall back to the global row.

**areas replaces the hardcoded areaDefaultStartRooms Lua table.** Once populated,
the DB is the only source. The Lua table is not present in v6.

---

## 6. Migration Plan

### Starting states

A user's DB when upgrading to v6 alpha may be in one of three states:

| State | PRAGMA user_version | Description |
|-------|---------------------|-------------|
| Fresh | 0 (no DB) | New install, no existing data |
| Master | 0–4 | Shipped with master branch |
| Beta | 6 | Currently using beta branch |

The migration must handle all three. SCHEMA_VERSION 7 is the v6 alpha target.

### Migration sequence

All migration logic lives in `db.lua` in the `migrate_database()` function.
The function is idempotent — safe to call multiple times.

```
Step 0: Open DB, read PRAGMA user_version.
        If already 7, return immediately.

Step 1: Create characters table if not exists.
        Attempt gmcp("char.base.name") to get current character name.
        If GMCP is ready: INSERT OR IGNORE INTO characters (name) VALUES (name).
        If GMCP not ready: INSERT OR IGNORE INTO characters (name) VALUES ('__pending__').
        Store the char_id for use in subsequent steps.
        (The __pending__ row is resolved in OnPluginBroadcast — see Section 9.)

Step 2: Create all v6 tables if not exists (areas, mob_sightings, mob_kills,
        mob_keywords, maze_rooms, history v7, settings).
        Use CREATE TABLE IF NOT EXISTS for safety.

Step 3: Migrate 'mobs' table → mob_sightings + mob_kills.
        Run only if old 'mobs' table exists.

        INSERT OR IGNORE INTO mob_sightings (mob, room_name, roomid, zone, seen_count)
        SELECT mob, room, roomid, zone, seen_count FROM mobs;

        INSERT OR IGNORE INTO mob_kills (mob, roomid, zone, kill_count)
        SELECT mob, roomid, zone, kill_count FROM mobs WHERE kill_count > 0;

        Rename old table: ALTER TABLE mobs RENAME TO _legacy_mobs;
        (Kept for one version cycle. Drop in v8.)

Step 4: Migrate 'mob_keyword_exceptions' → mob_keywords.
        Run only if old table exists.

        INSERT OR IGNORE INTO mob_keywords (char_id, zone, mob_name, keyword)
        SELECT NULL, area_name, mob_name, keyword FROM mob_keyword_exceptions;

        Rename: ALTER TABLE mob_keyword_exceptions
                RENAME TO _legacy_mob_keyword_exceptions;

Step 5: Migrate old 'area' table → new 'areas' table.
        Run only if old 'area' table exists.

        The old table has columns: name, key, minlvl, maxlvl, lock, startRoom,
        noquest (text 'true'/'false'), vidblain (text 'true'/'false'), userKey.

        INSERT OR IGNORE INTO areas (key, name, minlvl, maxlvl, lock,
                                     start_room, noquest, vidblain)
        SELECT
            key,
            name,
            CAST(minlvl AS INTEGER),
            CAST(maxlvl AS INTEGER),
            CAST(lock AS INTEGER),
            CAST(startRoom AS INTEGER),
            CASE WHEN noquest = 'true' THEN 1 ELSE 0 END,
            CASE WHEN vidblain = 'true' THEN 1 ELSE 0 END
        FROM area
        WHERE key IS NOT NULL AND key != '';

        Rename: ALTER TABLE area RENAME TO _legacy_area;

Step 6: Migrate 'history' table (beta schema → v7 schema).
        Run only if old history table exists and lacks char_id column.

        CREATE TABLE history_new (... v7 schema with char_id and qp_base/qp_bonus ...);

        INSERT INTO history_new (char_id, type, level_taken, start_time, end_time,
                                  status, qp_base, tp_rewards, train_rewards,
                                  prac_rewards, gold_rewards)
        SELECT char_id_from_step_1, type, level_taken, start_time, end_time,
               status, qp_rewards, tp_rewards, train_rewards, prac_rewards, gold_rewards
        FROM history;
        -- Note: qp_rewards maps to qp_base; qp_bonus starts at 0 for migrated rows.

        DROP TABLE history;
        ALTER TABLE history_new RENAME TO history;

Step 7: Migrate mcvar_ plugin variables → settings table.
        Call GetVariableList(), iterate all variables.
        For each variable whose name matches the known settings list (see Section 7),
        determine if it is global or per-character.
        INSERT OR IGNORE INTO settings (char_id, name, value) VALUES (...).

        Global settings use char_id = NULL.
        Per-character settings use char_id = char_id_from_step_1.

Step 8: Migrate mazeStartRooms from plugin variable → maze_rooms table.
        GetVariable("mazeStartRooms") returns a serialized Lua table.
        Deserialize with loadstring("obj = " .. value)() pattern.
        For each entry: INSERT OR IGNORE INTO maze_rooms (roomid, zone, added_by)
        VALUES (roomid, areaname, char_id_from_step_1).

Step 9: Set PRAGMA user_version = 7.

Step 10: Close DB.
```

### Area data after migration

After migration, the `areas` table will have data from the old `area` table
(if upgrading) or will be empty (fresh install). In both cases:

- On first install (areas table empty after migration): fetch area JSON from GitHub.
- On upgrade (areas table populated): do NOT overwrite. User's `start_room` values
  from `xset mark` must be preserved. The remote JSON is only used for fresh installs.
- If the user explicitly runs `xset index areas`, the in-game scrape populates/updates
  the areas table, merging with existing data (preserving start_room values).

---

## 7. Settings Split

### Global settings (char_id = NULL in settings table)

These are stored once and apply to all characters.

| Setting name | Old mcvar_ variable | Default |
|---|---|---|
| sound_onoff | xset_sound_onoff | "off" |
| gq_check_extra_aliases | xset_gq_check_extra_aliases | "on" |
| window_pos_x | window_pos_x | 0 |
| window_pos_y | window_pos_y | 0 |
| window_width | window_width | 325 |
| window_height | window_height | 280 |
| window_width_max | window_width_max | 325 |
| window_height_max | window_height_max | 280 |
| window_state | window_state | "max" |
| window_font | window_font | "Lucida Sans Unicode" |
| window_font_size | window_font_size | 8 |
| window_font_bold | window_font_bold | 0 |
| window_font_italic | window_font_italic | 0 |
| window_font_underline | window_font_underline | 0 |
| window_hide_settings_button | window_hide_settings_button | "off" |
| table_notes | xset_table_notes | "off" |
| table_width | xset_table_width | 80 |
| automatic_update_checks | automatic_update_checks | "on" |
| debug_mode | debug_mode | "off" |
| express_onoff | xset_express_onoff | "on" |
| express_min_kill_count | xset_express_min_kill_count | 2 |
| color_normal | color_normal | "#E0E0E0" |
| color_targeted | color_targeted | "#FF4000" |
| color_dead | color_dead | "#484848" |
| color_unknown | color_unknown | "#FF0000" |
| color_unknown_dead | color_unknown_dead | "#900000" |
| color_unlikely | color_unlikely | "#484848" |
| color_unlikely_tag | color_unlikely_tag | "#0000CD" |
| color_quest_available | color_quest_available | "#1E90FF" |
| color_quest_complete | color_quest_complete | "#7CFC00" |
| color_quest_waiting | color_quest_waiting | "#FF7A7A" |
| color_alternating_row | color_alternating_row | "#000040" |
| last_installed_version | last_installed_version | "" |
| index_already_checked | index_already_checked | "" |

### Per-character settings (char_id = N in settings table)

These are stored per character and can differ between characters.

| Setting name | Old mcvar_ variable | Default |
|---|---|---|
| cp_level_taken | cp_level_taken | 0 |
| xcp_action_mode | xcp_action_mode | "qw" |
| xcp_targets_quest_onoff | xcp_targets_quest_onoff | "off" |
| silent_mode | silentMode_command | "off" |
| anex_tnl_cutoff | anex_tnl_cutoff | 0 |
| anex_automatic_onoff | anex_automatic_onoff | "on" |
| vidblain_level | xset_vidblain_level | 300 |
| vidblain_onoff | xset_vidblain_onoff | "off" |
| nx_action | xset_nx_action | "qs" |
| con_overwrite | xset_overwrite_con | "on" |
| quick_kill_command | quick_kill_command | "k" |
| gqid_joined | gqid_joined | "-1" |
| gqid_started | gqid_started | "-1" |
| gqid_extended | gqid_extended | "-1" |
| gq_info_efflvl | gq_info_efflvl | 0 |
| qt_mob | qt_mob | "" |
| qt_arid | qt_arid | "" |
| qt_areaName | qt_areaName | "" |
| qt_room | qt_room | "" |
| cp_info_qp_reward | cp_info_qp_reward | 0 |
| cp_info_gold_reward | cp_info_gold_reward | 0 |
| cp_info_train_reward | cp_info_train_reward | 0 |
| cp_info_practices_reward | cp_info_practices_reward | 0 |
| cp_info_tp_reward | cp_info_tp_reward | 0 |
| xgui_window_onoff | xgui_window_onoff | "on" |

### Settings API

Two functions in `settings.lua` provide all access:

```lua
-- Get a setting value. Checks per-character row first, falls back to global.
-- Returns default_value if neither exists.
function snd_get_setting(name, default_value)

-- Set a setting value. is_global=true writes char_id=NULL, false writes char_id=current.
function snd_set_setting(name, value, is_global)
```

A settings cache (Lua table in memory) is populated on first access per session.
Cache is invalidated on `snd_set_setting()`. This avoids repeated SQLite reads
for frequently-checked settings (sound, debug mode, etc.).

The old `set_variable()` / `GetVariable()` pattern is fully retired. All plugin
state goes through `snd_get_setting()` / `snd_set_setting()`.

---

## 8. Area Data Strategy

### JSON format (hosted on GitHub)

The file lives at:
`https://raw.githubusercontent.com/AardCrowley/Search-and-Destroy/alpha/areas.json`

Format:
```json
[
  {
    "key": "diatz",
    "name": "The Three Pillars of Diatz",
    "minlvl": 60,
    "maxlvl": 80,
    "lock": 25,
    "start_room": 1254,
    "noquest": false,
    "vidblain": false
  }
]
```

This file is maintained in the repo and kept up to date as new areas are added
to Aardwolf. It is the seed data for fresh installs.

### Fetch strategy

1. **Fresh install** (areas table is empty after migration): Fetch JSON. On success,
   populate areas table with `INSERT OR IGNORE`. On failure, log warning and proceed
   — the in-game scrape will populate areas when the user first runs `xset index areas`
   or when the `area_index_process()` auto-runs.

2. **Upgrade** (areas table already has data): Do NOT fetch. Existing data including
   `start_room` values from `xset mark` must be preserved.

3. **`xset index areas`**: Always runs the in-game scrape regardless. Scrape results
   use `INSERT OR IGNORE` so existing `start_room` values are never overwritten. After
   scrape, also updates `minlvl`/`maxlvl`/`lock` with fresh values via `UPDATE`.

4. **`xset mark`**: Updates `start_room` in the areas table for the current area.
   Also updates the in-memory `area_range_index` cache.

### areaNameXref

The `areaNameXref` lookup table (full name → short key) is still needed for
parsing cp/gq target location strings like "The Three Pillars of Diatz" → "diatz".
In v6, this table is built dynamically from the `areas` DB table on startup rather
than being hardcoded in Lua:

```lua
function build_area_name_xref()
    local db = sqlite3.open(snd_db_file)
    area_name_xref = {}
    for row in db:nrows("SELECT key, name FROM areas") do
        area_name_xref[row.name] = row.key
    end
    db:close_vm()
end
```

This means the xref is always in sync with the areas table, including user-added
areas from `xset index areas`.

---

## 9. Character Identity

### The timing problem

`OnPluginInstall` fires before the first GMCP broadcast. `gmcp("char.base.name")`
returns nil at that point. We need a `char_id` for migration, but we don't know
the character name yet.

### Solution: __pending__ character

1. During `migrate_database()`, attempt `gmcp("char.base.name")`.
2. If it returns a valid name: `INSERT OR IGNORE INTO characters (name) VALUES (name)`.
3. If it returns nil: `INSERT OR IGNORE INTO characters (name) VALUES ('__pending__')`.
4. Store the resulting `char_id` in a module-level variable in `characters.lua`.
5. When `OnPluginBroadcast` fires with `char.status` or `char.base`:
   - Get the real character name from `gmcp("char.base.name")`.
   - If the current `char_id` corresponds to `__pending__`:
     - Check if a row already exists for the real name.
     - If yes: re-point `char_id` to that existing row.
     - If no: `UPDATE characters SET name = realname WHERE name = '__pending__'`.
   - Update the in-memory `char_id` cache.
   - Re-run any per-character settings queries that were deferred.

### Character API (characters.lua)

```lua
-- Returns the char_id for the currently logged-in character.
-- May return the __pending__ char_id if GMCP hasn't resolved yet.
function get_current_char_id()

-- Call this from OnPluginBroadcast when char name becomes available.
function resolve_pending_character(char_name)

-- Get or create a character record, returning char_id.
function get_or_create_character(name)
```

### Multi-character usage

When a second character logs in (plugin reload or world reconnect):
- `resolve_pending_character()` is called with the new name.
- If that name exists in `characters`, use that `char_id`.
- If not, create a new row.
- All subsequent history writes and per-character setting reads use the new `char_id`.
- Global sightings/kills remain unaffected.

---

## 10. Module Responsibilities

Brief description of what each module owns. Implementation details are in the
module files themselves. This section prevents accidental overlap.

### constants.lua
Read-only data only. No functions. No DB access. No side effects on load.
Defines: `SCHEMA_VERSION`, `PLUGIN_VERSION`, `NOTE_COLORS`, `TEXT_COLOR_DETAILS`,
`history_type_*` enums, `history_status_*` enums, `SCAN_FLAGS`, `CONSIDER_OUTCOMES`.

### util.lua
Pure utility functions. No DB access. No game state. Safe to call from anywhere.
Defines: `fixsql`, `gmcp`, `send_gmcp_packet`, `ifc`, `ellipsify`, `strip_colours`,
`helpWrap`, `split`, `spairs`, `round_banker`, `rtrim`, `sanitize_filename`,
`tier_level`, `format_duration`, `InfoNote`, `ErrorNote`, `ImportantNote`,
`DebugNote`, `print_alternating_note`.

Also defines `set_variable()` as a thin wrapper that writes to the settings table
AND calls `SetVariable()` for any code still using the MUSHclient variable system
during the transition period. This shim can be removed in a later version.

### db.lua
Owns all database lifecycle: open/close helpers, connection pooling if needed,
`execute_in_transaction()`, `dbcheck()`, `migrate_database()` (the migration
entry point that calls all step functions in order), and the schema creation
DDL functions (one function per table).

Does NOT contain game logic. Does NOT know about campaigns or quests.

### settings.lua
Owns the settings table. Exposes `snd_get_setting()`, `snd_set_setting()`,
settings cache, and the `migrate_mcvars()` function called from migration Step 7.
Loads the in-memory settings cache on startup.

### characters.lua
Owns the characters table. Exposes `get_current_char_id()`,
`resolve_pending_character()`, `get_or_create_character()`.
Maintains module-level `_current_char_id` and `_current_char_name` variables.

### areas.lua
Owns the areas table. Exposes: start room lookup, xrt/xrun logic, vidblain
detection, area name→key xref, area level range index (built from areas table
on startup, cached in memory), area JSON fetch, in-game areas scrape processing.

The `areaDefaultStartRooms` hardcoded Lua table from the beta is GONE. All
start room data lives in the `areas` table.

### mobs.lua
Owns `mob_sightings` and `mob_kills`. Exposes: `write_mob_list_to_db()`,
`record_target_killed()`, `lookup_not_found_mob()`, mob room percentage queries.

### keywords.lua
Owns `mob_keywords`. Exposes: `gmkw()` (the keyword guesser, now queries DB
instead of hardcoded table), `set_mob_keyword()`, `set_current_mob_keyword()`,
`update_main_target_list_keyword()`. The `gmkw_exceptions` and `gmkw_area_filters`
hardcoded tables from the beta are migrated into the DB on first run and then
gone from Lua. The `gmkw_area_filters` table (regex-based area-specific keyword
rules) stays in Lua as it is logic, not data.

### targets.lua
Owns target list building. No DB writes. Reads from `mob_sightings`, `mob_kills`,
`areas`. Exposes all `build_*` functions, `parse_mob_target()`,
`area_room_type_check()`, `color_for_target()`, `print_target_links()`,
`xg_show_target_links()`.

Also owns current target state: `current_target`, `main_target_list`,
`room_targets_ignored`, `current_activity`, `area_room_type`.

### navigation.lua
Owns movement: xcp_goto_target, xrun_to, goto_room_id, goto_number, goto_next,
goto_previous, execute_in_area, execute_in_room, vidblain_nav, search_rooms_*,
search_rooms_results, do_mapper_goto.

Also owns goto state: `gotoArea`, `gotoIndex`, `gotoList`, `next_room`,
`going_to_room`, `execute_in_area_tbl`, `execute_in_room_tbl`, `vidblain_nav_tbl`.

### express.lua
Owns Express mode logic. Reads from `mob_kills`. Exposes `is_express_target()`,
`xset_express()`. The `is_express_target()` function is called from `targets.lua`
and `navigation.lua` but lives here to keep Express logic isolated.

### hunting.lua
Owns hunt trick (ht_*), auto hunt (auto_hunt_*), quick where (qw_*), quick kill,
quick scan. No DB access. Reads current target from targets.lua globals.

### scanning.lua
Owns scan/consider processing. Writes to `mob_sightings` via `mobs.lua`. Exposes
`scan_start()`, `scan_end()`, `scan_mob()`, `consider_trigger()`, `consider_end()`,
`smart_scan()`, `quick_scan()`, `roomchars_*`, `mob_activity_tags()`.

### history.lua
Owns `history` table. Exposes `history_start()`, `history_end()`,
`history_quest_end()`, `alias_print_history()`, `alias_print_stats()`,
`history_stats()`, `history_stats_over_time()`, all campaign reward trigger
handlers. All queries are char-id-scoped.

### window.lua
Owns miniwindow rendering. Reads from targets.lua for target list. Reads from
characters.lua for display. No DB access. Exposes `xg_create_window()`,
`xg_draw_window()`, `draw_*` functions, mouse event handlers.

### help.lua
Owns `onHelp()` and all xhelp text. No DB access. No game state. Updated to
reflect v6 commands (including new commands: `snd history`, `snd stats`,
`xset express`, `xset maze`).

---

## 11. Key Decisions & Rationale

**Do not relitigate these. They were decided after discussion.**

| Decision | Rationale |
|---|---|
| Single XML file install | Users download one file. Lua modules self-download. |
| Parallel download + ordered dofile | Simpler than sequential async. Downloads don't need to be ordered; only the dofile() calls do. |
| SCHEMA_VERSION 7 | Beta already used 6. Avoids ambiguity between "beta schema 6" and "v6 alpha schema 7". |
| Global mob sightings/kills | Mob location data benefits all characters. No reason to silo it. |
| Per-character history | Campaign and quest stats are character-specific. |
| Separate mob_sightings and mob_kills tables | Express mode needs kills independently. Conflation caused bugs in beta. |
| qp_base + qp_bonus split | Preserves accuracy of average QP calculations. Daily bonus was polluting stats in beta. |
| areas table replaces hardcoded Lua table | Single source of truth. Eliminates drift between hardcoded data and DB data. |
| area JSON fetched on fresh install only | Upgrades preserve user's xset mark data. In-game scrape handles updates. |
| __pending__ character for migration timing | OnPluginInstall fires before GMCP. We need a char_id immediately. |
| Settings in DB | Eliminates GetVariable/SetVariable calls. Enables per-character settings. |
| _legacy_* tables kept for one version | Safe rollback path if migration has issues. Dropped in v8. |
| gmkw_exceptions migrated to mob_keywords | Data belongs in DB, not hardcoded in Lua. New exceptions added via xset kw. |
| areaNameXref built from areas table | Always in sync. No more hardcoded name→key mapping in Lua. |
| snd_modules/ subdirectory | Keeps SnD modules separate from other plugins. |

---

## 12. Known Issues in Beta to Fix in v6

These are confirmed bugs or incomplete features in the beta branch that v6 must address.

1. **Express mode edge cases** — Express targets sometimes fire when the kill_count
   threshold hasn't actually been met, or fail to fire when it has. Root cause:
   the kill_count query in `build_area_targets()` uses a prepared statement
   pattern that has Lua 5.1 iteration issues. Fix: use the separated `mob_kills`
   table with clean query patterns.

2. **History tracking incomplete** — Campaign rewards are captured via triggers
   but the `history_end()` call for campaigns fires before some reward triggers
   have processed. Fix: use a short `DoAfterSpecial()` delay before `history_end()`
   on campaign complete (already partially in beta as the 0.5s delay in `do_cp_complete`).
   The `qp_bonus` split also fixes double-counting.

3. **Migration fragility** — The beta migration functions use `db:execute()` for
   multi-statement strings that sometimes fail silently on SQLite constraint errors.
   Fix: use `execute_in_transaction()` for all migrations with proper `dbcheck()` calls.

4. **dbcheck() signature** — The beta's `dbcheck()` takes `(code, query)` but is
   sometimes called incorrectly. The v6 version takes `(db, code, query)` so it
   can access the DB error message directly.

5. **cp_check uses trigger for end detection** — The negative-lookahead trigger
   pattern for detecting end of `cp check` output is fragile and occasionally
   fires prematurely. Consider using `SendNoEcho("echo")` after `SendNoEcho("cp ch")`
   and triggering on the echo response instead (already done in beta's `do_cp_check`
   and `send_gq_check` but not consistently).

6. **area table has rows with empty key** — Some installs have `area` table rows
   where `key` is an empty string. Migration Step 5 must filter these out
   (`WHERE key IS NOT NULL AND key != ''`) to avoid FK constraint violations.

7. **mazeStartRooms not in DB** — In beta, maze rooms are stored as a serialized
   Lua table in a plugin variable. Migration Step 8 moves these into the `maze_rooms`
   table. After migration, all maze room reads/writes go through the DB.

8. **Window position uses wrong GetSystemMetrics constants** — The beta uses
   `GetSystemMetrics(78)` and `GetSystemMetrics(79)` for screen dimensions in
   `xg_create_window()`. The correct constants for work area width/height in
   MUSHclient are `GetInfo(281)` and `GetInfo(280)`. Verify and fix.

---

## 13. Implementation Order

Build in this order. Each layer depends on the ones above it.

### Layer 1 — Foundation (no dependencies)
1. `constants.lua` — enums, color tables, SCHEMA_VERSION = 7
2. `util.lua` — pure utility functions
3. `db.lua` — schema DDL, migration entry point, helpers
4. `settings.lua` — settings table ops, migration of mcvars
5. `characters.lua` — character table ops, pending resolution

### Layer 2 — Data (depends on Layer 1)
6. `areas.lua` — areas table, JSON fetch, in-game scrape handler
7. `mobs.lua` — mob_sightings, mob_kills
8. `keywords.lua` — mob_keywords, gmkw()
9. `history.lua` — history table, stats queries

### Layer 3 — Game Logic (depends on Layers 1-2)
10. `targets.lua` — target list building, cp/gq processing
11. `express.lua` — express mode
12. `navigation.lua` — movement, room search
13. `hunting.lua` — hunt trick, auto hunt, quick where
14. `scanning.lua` — scan, consider, smartscan

### Layer 4 — Presentation (depends on Layers 1-3)
15. `window.lua` — miniwindow
16. `help.lua` — xhelp text

### Layer 5 — Plugin Shell
17. `Search_and_Destroy.xml` — bootstrap loader, triggers, aliases, timers
18. `areas.json` — seed area data for fresh installs

### Testing checkpoints
- After Layer 1: migration runs without error on master DB, beta DB, and empty DB
- After Layer 2: `xset index areas` populates areas table correctly; mob sightings/kills write and read correctly
- After Layer 3: cp check → build target list → xcp → arrive in area → qw works end to end
- After Layer 4: miniwindow renders, all buttons function
- After Layer 5: fresh install downloads all modules and initializes correctly

---

*End of DESIGN.md*
