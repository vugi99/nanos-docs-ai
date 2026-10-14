# Nanos World AI Instructions & Repository Navigation Guide

Welcome! This repository houses the documentation, API references, configuration schemas, and architectural guides for **Nanos World** (a multiplayer sandbox game with a powerful Lua scripting API). 

This guide is designed for **AI coding agents** and developers to easily find files, query API interfaces, and follow core programming paradigms when building packages for Nanos World.

---

## 📂 Repository Layout & File Finder

Below is a map of the repository's main files and directories to help you find information quickly.

* **Root Reference Files**
  * `[Context.md](Context.md)`: Core architectural overview, server-client boundaries, and remote events model.
  * `[verified_engine_behaviors.md](verified_engine_behaviors.md)`: **Empirically verified engine behaviors** (with provenance markers and the current Nanos version) — read this before planning features that rely on `Package`/`File`/`Events`/client-lifecycle behavior.
  * `[historical_engine_behaviors.md](historical_engine_behaviors.md)`: **Historical engine behaviors & resolved bugs** — archived records of obsolete mechanisms (e.g. `debug.getregistry()` class and environment discovery) and fixed bugs (e.g. `Server.LoadPackage` client distribution and `Class.Inherit` parameter reporting fixed in 1.160.0).
  * `[nanos_configuration_files.md](nanos_configuration_files.md)`: Guide to server (`Config.toml`), package (`Package.toml`), and asset (`Assets.toml`) configuration files.
  * `[running_and_debugging.md](running_and_debugging.md)`: Standalone headless server execution, command-line overrides, and direct log paths (for standalone use when NOT using `nanos-middleware`; when using middleware, refer to `nanos-middleware/AGENTS.md` instead).
  * `[file_access_and_package_downloads.md](file_access_and_package_downloads.md)`: What the game downloads to clients, `File` class sandbox/whitelist, `Package.GetFiles`/`Package.LoadFile` behavior (current-package-only enumeration; `LoadFile` raises on missing files), and the `--enable_unsafe_libs` policy.
  * `[engine_class_discovery_and_deprecations.md](engine_class_discovery_and_deprecations.md)`: Class structure, raw inspection without metamethod triggers, safe detection of deprecated class aliases (`Vehicle`, etc.), and historical registry discovery (`debug.getregistry()`).


* **`[architecture/](architecture/)`**: Deeper structural details.
  * `[architecture/client_server_communication.md](architecture/client_server_communication.md)`: High-level spec detailing the network boundary, remote events, and WebUI CEF bridge.

* **`[official/api/](official/api/)`**: The single source of truth for the Nanos World Lua API.
  * `[official/api/APIFiles.json](official/api/APIFiles.json)`: Registry mapping API classes, structs, static classes, and utilities to their JSON schema files.
  * `[official/api/Enums.json](official/api/Enums.json)`: Catalog of all game-engine enums (e.g., entity damage types, collision channels, event parameters).
  * `[official/api/Classes/](official/api/Classes/)`: JSON specifications for instantiable classes (e.g., `Player`, `Character`, `Weapon`, `VehicleWheeled`, `Trigger`).
  * `[official/api/StaticClasses/](official/api/StaticClasses/)`: JSON specifications for global engine interfaces (e.g., `Server`, `Client`, `Events`, `Chat`, `Level`, `Timer`).
  * `[official/api/Structs/](official/api/Structs/)`: JSON specifications for mathematical primitives (e.g., `Vector`, `Rotator`, `Color`, `Quat`).
  * `[official/api/UtilityClasses/](official/api/UtilityClasses/)` / `[official/api/StandardLibraries/](official/api/StandardLibraries/)`: Support utilities (JSON, TOML serialization, math, string, table extensions).

* **`[official/docs/](official/docs/)`**: Docusaurus website source code.
  * `[official/docs/docs/](official/docs/docs/)`: The markdown documentation files compiled into the official website.

* **`[official/native-lua-library/](official/native-lua-library/)`**: The community's official Lua utilities library for nanos world (`nanos-world-lua-lib`).
  * `[official/native-lua-library/Classes/](official/native-lua-library/Classes/)`: Pure-Lua reimplementations/extensions of the engine math structs (`Vector`, `Vector2D`, `Rotator`, `Quat`, `Color`, `Matrix`) — usable without engine userdata.
  * `[official/native-lua-library/NanosMath.lua](official/native-lua-library/NanosMath.lua)`: `NanosMath` helpers (`Round`, `Clamp`, `ClampAxis`, `NormalizeAxis`, ...).
  * `[official/native-lua-library/NanosTable.lua](official/native-lua-library/NanosTable.lua)`: `NanosTable` helpers (`ShallowCopy`, `Dump`, ...).
  * `[official/native-lua-library/NanosUtils.lua](official/native-lua-library/NanosUtils.lua)`: `NanosUtils` helpers (`IsEntityValid`, `Benchmark`, ...).
  * `[official/native-lua-library/string.lua](official/native-lua-library/string.lua)`: Extended `string` methods (`StartsWith`, `EndsWith`, `Trim`, `FormatArgs`, `ToTable`, ...).
  * `[official/native-lua-library/Shared.lua](official/native-lua-library/Shared.lua)`: Overrides `print` to call `Console.Log` and seeds `math.randomseed(os.time())`.
  * `[official/native-lua-library/Server.lua](official/native-lua-library/Server.lua)`: Registers `Package.Require` into `package.searchers`.
  * `[official/native-lua-library/Client.lua](official/native-lua-library/Client.lua)`: Aliases `require = Package.Require`.

* **`[changelogs/](changelogs/)`**: Complete historical release notes archive and version index.
  * `[changelogs/CHANGELOG_MAP.md](changelogs/CHANGELOG_MAP.md)`: Master index mapping all game releases with versions, release dates, and highlights.
  * `[changelogs/changelogs/](changelogs/changelogs/)`: Per-version markdown release note files (e.g. `1.151.3.md`).
  * `[changelogs/fetch_changelogs.py](changelogs/fetch_changelogs.py)`: Automation script for fetching updates from the nanos world API.

---

## 🔍 How to Query & Access the Nanos World API

To avoid hallucinating Lua classes and method calls, AI agents should always consult the JSON specifications under `official/api/` as the **source of truth**.

### API Schema Structure
Every API JSON file conforms to a standard schema representing a Lua class or module:
1. **`name`** (string): The class/module name (e.g. `"Weapon"`).
2. **`description`** (string): High-level usage of the class.
3. **`authority`** (string: `server` | `client` | `both`): Tells you which network side can invoke/instantiate this component.
4. **`constructors`** (array): List of argument signatures for spawning the class in Lua.
5. **`functions`** (array): List of functions available on instances of the class.
6. **`events`** (array): List of events that can be subscribed to on instances.

### Reading a Function Definition (Example)
Looking at a function in `[official/api/Classes/Database.json](official/api/Classes/Database.json)`:
```json
{
  "name": "Select",
  "authority": "server",
  "description": "Selects a query synchronously",
  "parameters": [
    { "type": "string", "name": "query" },
    { "type": "any", "name": "parameters...", "default": "nil" }
  ],
  "return": [
    { "type": "table[]", "description": "rows fetched" },
    { "type": "string", "description": "error (if any)" }
  ]
}
```
* **Translation to Lua**:
  ```lua
  -- This is a server-side synchronous call returning two values:
  local rows, err = database:Select("SELECT * FROM Accounts WHERE id = :0", player_id)
  ```

---

## 💡 Nanos World Lua API Cheat Sheet

Here is a summary of the core scripting concepts required when writing packages.

### 1. Package File Structure & Loading
See [Context.md](Context.md#package-execution--loading-order) for standard package layout (`Shared/`, `Server/`, `Client/`), execution boundaries, and automatic `Index.lua` loading order (`Shared/Index.lua` -> `[Side]/Index.lua`).

### 2. Events & Subscriptions

#### Local Event Subscriptions
Use `Events.Subscribe` to hook into engine/package lifecycle actions locally. [verified 2026-08-15 · Nanos 1.151.2 — `Events.Subscribe`/`Events.Call` fire locally; engine class events use `<Class>.Subscribe` instead, e.g. `Console.Subscribe("LogEntry")`]
```lua
-- Subscribing to an event:
Events.Subscribe("PlayerSpawn", function(player)
    -- Triggered when any player spawns
end)
```

#### Package Hooks
Listen for package-specific lifetime events: [verified 2026-08-15 · Nanos 1.151.2 — official API `StaticClasses/Package.json`]
```lua
Package.Subscribe("Load", function()
    -- Run initialization logic (e.g., load database, create spawn points)
end)

Package.Subscribe("Unload", function()
    -- Clean up manually if auto_cleanup is false
end)
```

#### Cross-Boundary Remote Events
To cross the boundary from client to server or vice versa: [verified 2026-08-15 · Nanos 1.151.2 — round-trip probes; the server handler always receives the sending `Player` as its first parameter]
```lua
-- 1. Client to Server
-- Client/Index.lua
Events.CallRemote("DepositCash", 500)

-- Server/Index.lua (Always receives the sending Player object as the first parameter)
Events.SubscribeRemote("DepositCash", function(player, amount)
    Console.Log("Player " .. player:GetName() .. " deposited: " .. tostring(amount))
end)

-- 2. Server to Client
-- Server/Index.lua
Events.CallRemote("NotifyUI", player, "Transaction succeeded!")

-- Client/Index.lua
Events.SubscribeRemote("NotifyUI", function(message)
    -- Show notification in WebUI
end)
```

> [!NOTE]
> The logging calls above use `Console.Log` (capital L) — `Console.log` (lowercase) does not exist and raises `attempt to call a nil value`. [verified 2026-08-15 · Nanos 1.151.2]

### 3. Spawning Entities & Asset References
Entities must be spawned with correct parameters, and custom meshes require namespace prefixes. [verified 2026-08-15 · Nanos 1.151.2 — server-side entity spawn confirmed (asset-free `Trigger`); asset-based spawns require the asset pack listed in `Config.toml` `[game].assets` (else `Asset Pack 'X' not found!`)]
```lua
-- Spawning standard weapon (built-in)
local rifle = Weapon(Vector(0, 0, 100), Rotator(0, 0, 0), "nanos-world::SK_Blaster")

-- Spawning custom assets using double-colon syntax:
-- "AssetPackName::AssetName" as configured in Assets.toml
local customProp = Prop(Vector(100, 0, 100), Rotator(0, 90, 0), "MyCustomAssets::SM_WoodenChair")
```

> [!NOTE]
> The built-in asset pack namespace is lowercase `nanos-world::` (per official docs, e.g. `StaticMesh(..., "nanos-world::SM_Cube")`) — the previous `NanosWorld::` casing in this guide was corrected on 2026-08-15. [inferred for exact casing — the pack is not installed on the audit server, so no live spawn probe was possible]

---

## 🚨 Critical Guidelines for AI Agents

When interacting with this codebase or generating Lua scripts:

1. **Keep File Paths Relative in Markdown**:
   > [!IMPORTANT]
   > Whenever referencing or linking to files inside documentation, READMEs, or guide files, **always use relative file paths** (e.g., `[Context.md](Context.md)` or `[Classes/Weapon.json](official/api/Classes/Weapon.json)`). Do not use absolute paths or absolute file:// URIs inside markdown files.

2. **Network Authority & Security**:
   - Never trust input parameters received via `Events.SubscribeRemote`. Always validate that the invoking `player` has permission, is nearby, and has the correct state/balance before making changes.
   - Separate server logic (e.g., DB connections, player state files) from client logic. Client logic should only govern inputs, UI presentation, visuals (particles, sounds), and local camera angles.

3. **Debugging Reference**:
   - Refer to `[running_and_debugging.md](running_and_debugging.md)` to find stdout log file paths (`.logs/NanosWorldCore.log`) and startup configurations when operating without middleware. When `nanos-middleware` is available, manage and inspect the server via `nanos-middleware` instead (see `nanos-middleware/AGENTS.md`). [verified 2026-08-15 · Nanos 1.151.2]
   - To find the current Nanos World version, start the server and read the `Server Version:` line in the startup log (see `[verified_engine_behaviors.md](verified_engine_behaviors.md)`). [verified 2026-08-15 · Nanos 1.151.2]

4. **Verify Engine Assumptions Before Building**:
   > [!IMPORTANT]
   > Nanos World is in closed alpha and the official docs are sometimes incomplete or imprecise. Before building a plan on a `Package`, `File`, `Events`, or client-lifecycle behavior, consult `[verified_engine_behaviors.md](verified_engine_behaviors.md)`. If the behavior you need is not listed (or is marked `[inferred]`), verify it with a 30-second live probe before implementation — do not assume it from wording alone.
