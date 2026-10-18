# Empirically Verified Engine Behaviors (Nanos World)

A curated list of **empirically verified** Nanos World engine behaviors for AI agents and planners. These are engine facts that plans frequently get wrong (and that are hard or impossible to infer from the official API docs alone).

Each fact carries a provenance marker:

- `[verified <date> · Nanos <version>]` — confirmed against a live server/client on that date.
- `[inferred]` — not yet confirmed; **verify before building on it**.

> [!IMPORTANT]
> Nanos World is in **closed alpha** and moves fast. These facts may become obsolete within months. Always re-verify a fact against the current engine version before relying on it.

> [!NOTE]
> For historical behaviors that have been superseded or bugs fixed in recent engine versions (such as `debug.getregistry()` access, `Server.LoadPackage` client distribution fixed in 1.160.0, or `Class.Inherit` parameter reporting fixed in 1.160.0), see **[`historical_engine_behaviors.md`](historical_engine_behaviors.md)**.

## Getting the current Nanos World version

Start the server and read the startup line in the server log:

```bash
python nanos-middleware/scripts/runner.py server start
python nanos-middleware/scripts/runner.py logs --target server --grep "Server Version"
```

The startup line looks like:

```
Starting Server at Port: 7777. Server Version: 1.151.2. Unreal Version: 5.7.4. Map: 'default-blank-map'. Offline Mode.
```

Use the `Server Version` value (`1.151.2`) in provenance markers. (The package `compatibility_version` field in `Package.toml` is the `major.minor` form, e.g. `1.151`.)

---

## Package lifecycle timing on Nanos 1.159.0

- [verified 2026-10-13 · Nanos 1.159.0] On an offline server and two native Windows clients, the target's exported `_ENV` and correctly owned `Package.GetName()` were already available inside the native `PackageLoad` callback. Inside `PackageUnload`, native `IsPackageLoaded(name)` still returned true and the previous export remained visible. Treat the unload notification as authoritative for invalidation until a subsequent load; checking native membership alone inside that callback admits stale state. A native target reload produced a different environment identity in both realms. Evidence: Collider task 062, `062-native-after-results.json` and `062-native-after-runtime.log` under `Packages/collider/.agents/NAT/evidence/plans/`.

- [verified 2026-10-14 · Nanos 1.159.0] On a native client, a consumer's package main chunk executed before its native `PackageLoad` event. During that entry, `Client.GetPackages()` omitted the package and `Client.IsPackageLoaded(name)` returned false even though `Package.GetName()` identified the executing consumer; the later `PackageLoad` event included it in the snapshot and returned true. The server probe also confirmed the callback-to-event unload ordering on the same build. A live package main chunk and the later native event are therefore distinct lifecycle stages. Evidence: VClass task 034, `034-native-reload-client.log` and `034-native-reload-server.log` under `Packages/vclass/.agents/NAT/evidence/plans/`.

## Package lifecycle on Nanos 1.160.0

- [verified · Nanos 1.160.0] Separate native target unload → load preserved raw remote replies from both the target and an unchanged observer on two connected Windows clients, before any recovery reload. Shared/Client entry points executed updated markers and native load callbacks exposed fresh exported environment identities. A one-client control with Collider unloaded also retained raw replies. Cold startup in both target/Collider orders, target reload, Collider-only reload and reload-all passed. Evidence: Collider Task 062, [main runtime](../Packages/collider/.agents/NAT/evidence/plans/062-1160-main-runtime.log), [reverse-order/raw control](../Packages/collider/.agents/NAT/evidence/plans/062-1160-before-runtime.log), [nonce-bound replies](../Packages/collider/.agents/NAT/evidence/plans/062-1160-roundtrips.jsonl). This supersedes the historical BR-004 delivery limitation for the tested build.
- [verified · Nanos 1.160.0] In Collider's native `Package.Require` proxy, reloading an external target did not by itself refresh an already-imported external Config module in the caller's cache. The next native import with `force_load=true` returned the edited source on the server and both clients; the pre-reload control retained the old value. Collider now forces its previously imported modules once per owner lifecycle revision. Evidence: [Task 062 native cache assertions](../Packages/collider/.agents/NAT/evidence/plans/062-1160-commands.log).

- [verified 2026-10-15 · Nanos 1.160.0] After `Server.UnloadPackage("nclasses")` and `Server.LoadPackage("nclasses")`, the server and one connected Windows client both received the native unload/load lifecycle events and initialized a fresh NClasses API in a distinct package environment. The replacement accepted native inherited-class registrations on both sides while the retired API remained inactive. This confirms the BR-004 connected-client load fix on this runtime path. Evidence: [`010-native-unload-load.log`](../Packages/nclasses/.agents/NAT/evidence/plans/010-native-unload-load.log), [`010-replacement-check-server.log`](../Packages/nclasses/.agents/NAT/evidence/plans/010-replacement-check-server.log), and [`010-replacement-check-client.log`](../Packages/nclasses/.agents/NAT/evidence/plans/010-replacement-check-client.log).

---

## 1. Package loading

### `Package.LoadFile` raises on missing files (does NOT return `nil, err`)
[verified 2026-08-15 · Nanos 1.151.2]

- `Package.LoadFile("missing.lua")` raises a runtime error (`File '...' not found!` plus the searcher list). It does **not** return `nil, error`.
- Use it as an existence probe only inside `pcall`.

### Syntax errors are swallowed by `Package.LoadFile`
[verified 2026-08-15 · Nanos 1.151.2]

- When a file fails to compile, the engine logs `Lua Error on loading file ...: syntax error`, but `Package.LoadFile` still returns a (stub) function. Syntax errors cannot be detected from the return value.

### `Package.GetFiles` resolves the CALLING package, not the target environment
[verified 2026-08-15 · Nanos 1.151.2]

- `pkg_env.Package.GetFiles(...)` called from package A returns package **A**'s files, regardless of which environment table is used to reach the `Package` class — the engine resolves the package of the chunk that called `GetFiles`.
- Server-side: enumerate **any** package with `File.GetFiles("Packages/<pkg>/<dir>", ".lua", -1)`.
- Client-side: **cross-package enumeration IS possible via `File.GetFiles`** (path-based, returns file names only — reading is blocked). Combined with `Package.LoadFile("<pkg>/<path>.lua")` (works for any downloaded package) and the optional custom-env parameter on the returned function, a client package can enumerate, load and run another package's Lua files **without the server sending a file list**. [verified 2026-08-15 · Nanos 1.151.2 — from the `agent-tools` client context: `File.GetFiles("../clogs-bridge/Shared", ".lua", -1)` → 4 files; `Package.LoadFile("clogs-bridge/Shared/Config.lua")` loaded and ran, with and without the target package's env table] The older guidance ("the client must receive an explicit file list from the server") is **outdated**. `Package.GetFiles` itself still resolves the calling package only.

### `Package.Require`/`Package.LoadFile` resolve relative paths against the LOADER package, not the file's own package
[verified 2026-08-15 · Nanos 1.151.2]

- A package-relative path (`Package.Require("TestHelpers.lua")` or `Package.LoadFile("Client/Tests/X.lua")`) resolves against the package that is **currently executing** (the "current-file-path" searcher is relative to the loader), not the package the file physically belongs to.
- Consequence for sandbox execution (e.g. collider running another package's test file): when collider loads `clogs-bridge/Client/Tests/X.lua` and runs it in its sandbox, a relative `Package.Require("TestHelpers.lua")` inside X.lua resolves against **collider** (the loader), not clogs-bridge, and fails. Use the fully-qualified `Package.Require("clogs-bridge/Client/Tests/TestHelpers.lua")`.
- Verified on the client: `Package.LoadFile("clogs-bridge/Client/Tests/TestHelpers.lua")` succeeds, while `Package.LoadFile("Client/Tests/TestHelpers.lua")` raises `File 'Client/Tests/TestHelpers.lua' not found!` and lists search paths under the **executing** package's directories (not clogs-bridge's) — e.g. `Saved/Packages///Client/Tests/TestHelpers.lua`, `/Client/Client/...`, `/Shared/Client/...`.

### `Package.Require` caches per requiring package and returns only the first value
[verified 2026-10-16 · Nanos 1.160.1]

- The module cache belongs to the **requiring** package. Requiring `collider-external/Shared/Config.lua` from a collider-scope chunk and `Shared/Config.lua` from a collider-external-scope chunk (`lua_run` with `package: "collider-external"`) returned different table addresses in one server process; inside collider-external, both spellings returned the same address. Loading another package's runtime module therefore creates a second copy in the loader's cache instead of sharing the target package's instance. Evidence: [Task 056 cache ownership probe](../Packages/collider/.agents/NAT/evidence/plans/056-native-cache-server.log).
- `Package.Require` returns **one** value. A module whose body is `return "val1", "val2", 123` yields `n=1` from `table.pack(Package.Require(path))`, on a cold load and on a cache hit. Multi-return modules must be loaded with `Package.LoadFile` and executed explicitly if the extra values are needed.
- The cached instance is also what a package's own internals receive: for modules of the calling package, `Package.Require("collider/Shared/Mocking.lua")`, the package-scoped `Package.Require("Shared/Mocking.lua")` and the instance stored at package load time were `rawequal` on server and client.

### `Package.Subscribe("Unload")` and `package reload` Lifecycle Pattern
[verified 2026-10-06 · Nanos 1.157.1]

- When a package is reloaded via console command (`package reload <pkg>`) or API (`Server.ReloadPackage(<pkg>)`), the engine executes the target package's `Package.Subscribe("Unload")` callbacks, terminates its Lua environment, and reinstantiates it.
- **Cross-package lifecycle observation**: If a shared service or event library (e.g. `events`) monitors consumer package lifetimes:
  - An explicit unregistration call (such as a consumer calling `ReleaseOwner` during manual teardown) must **not** prematurely unregister generation observer hooks (`Package.Subscribe("Unload")`) or erase consumer tracking records for that package.
  - If observer hooks are removed upon explicit release, subsequent real reloads of that consumer package will **not** trigger unload observers, leaving the library's internal generation counter stale and preventing the reloaded consumer from establishing new owned registrations.
  - **Stale generation callbacks**: Because delayed or manual callbacks can fire after a generation transition, lifecycle handlers observing unload events must guard against stale generation parameters (`if generation and generation < current_generation then return end`). Stale callbacks must not increment current generation counters or remove active unload hooks.

### `Server.ReloadPackage` can replace the environment before target initialization finishes
[verified 2026-10-10 · Nanos 1.158.2]

- In an owned offline server probe, `Server.ReloadPackage` exposed a new target environment before the target's `Server/Index.lua` had set its revision sentinel. A selected test started during that gap and observed `nil`; a manual reload showed the target index setting the sentinel before the load-complete log.
- A path runner that needs fresh package state should wait for the target environment to change, then confirm the same loaded environment remains present through a short settle interval before dispatch. The probe passed after adding that gate; see [Collider task 052 evidence](../Packages/collider/.agents/NAT/evidence/plans/052-reload-probe.log) and [server freshness evidence](../Packages/collider/.agents/NAT/evidence/plans/052-server-freshness.log).
- This probe confirms an ordering race and a successful 100 ms settle on this fixture. It does not establish a universal upper bound for arbitrary package initialization time.

---

## 2. The `File` class

### Extension whitelist (applies to reads AND writes)
[verified 2026-08-15 · Nanos 1.151.2]

```
.txt .dat .json .toml .xml .csv .log .png .jpg .jpeg .webp .webm .mp3 .wav .ogg .mp4
```

- `.lua` is **not** whitelisted — the `File` class cannot read or write Lua files on either side.
- The `File` constructor raises on a non-whitelisted extension.
- `File.GetFiles`, `File.Exists`, and `File.CreateDirectory` are **not** blocked by the whitelist.

### `File(path, ...)` constructor raises when the parent directory does not exist
[verified 2026-08-15 · Nanos 1.151.2]

- The `File` constructor **raises** (it does not return a bad handle) when the parent directory of `path` does not exist — even for a whitelisted extension and an append/write mode. `pcall(File, "nonexistent_dir/x.log", false)` returns `false` with `Could not create/read file '...'`.
- The `file:IsGood()` tolerance pattern is therefore defeated: the constructor raises before `IsGood` can be checked. Guard opens of possibly-missing paths with `pcall` (see `clogs-bridge` `Server/Storage.lua` `OpenAppend`). This is the real production bug behind the intermittent `StorageTests` failure when a connected client's live `SubmitLog` interleaves with a test that removed the session folder.

### `File.GetFiles` raises when the directory does not exist
[verified 2026-08-15 · Nanos 1.151.2]

- `File.GetFiles` raises a native filesystem error when the searched directory does not exist or the path is a file. Always guard with `File.Exists(search)` first (server side).

### Client `File.Exists` is a reliable guard for `File.GetFiles`
[verified 2026-08-15 · Nanos 1.151.2 — from the `collider` client context]

- On the client, `File.Exists("../<pkg>/<dir>")` returns `true` for a downloaded package directory and `false` for a missing package/directory **without raising** (verified with `../clogs-bridge/Shared` → `true` and `../nonexistent_pkg/Shared` → `false`). Use it to guard client-side `File.GetFiles("../<pkg>/<dir>", ...)` calls — no `pcall` fallback needed.

### Path formats returned by `GetFiles`
[verified 2026-08-15 · Nanos 1.151.2]

- `File.GetFiles` returns paths **relative to the server root** (the search path is included). Strip the search prefix before use.
- `Package.GetFiles` returns paths **relative to the package root** (the `dir` prefix is included).

---

## 3. Events & remote calls

### `Events.Subscribe` only listens for custom events; class events use `<Class>.Subscribe`
[verified 2026-08-15 · Nanos 1.151.2]

- `Events.Subscribe(name, cb)` listens for a local **custom** event triggered by `Events.Call(name)`.
- Engine events declared on a static class are subscribed via `<Class>.Subscribe(name, cb)`, e.g.:
  - `Console.Subscribe("LogEntry", cb)`
  - `Client.Subscribe("SpawnLocalPlayer", cb)`
  - `Player.Subscribe("Ready", cb)` / `Player.Subscribe("Destroy", cb)`
- Common bug: `Events.Subscribe("LogEntry", ...)` never fires — it must be `Console.Subscribe("LogEntry", ...)`.

### Remote events do not self-deliver
[verified 2026-08-15 · Nanos 1.151.2]

- A remote event sent with `Events.CallRemote` / `Events.BroadcastRemote` is **not** delivered back to the sender (no self-delivery). To also handle it locally, invoke the handler directly.

---

## 4. Client lifecycle

### `Client.GetLocalPlayer()` is nil on first join
[verified 2026-08-15 · Nanos 1.151.2]

- On a client's **first join**, `Client.GetLocalPlayer()` is `nil` while `Client/Index.lua` loads; it only becomes valid after `Client.Subscribe("SpawnLocalPlayer", ...)` fires.
- On **package reload** (`package reload all`), the local player is already spawned, so `Client.GetLocalPlayer()` is valid at script load time.
- Defer client→server remote calls until `SpawnLocalPlayer` fires (or until `Client.GetLocalPlayer()` is non-nil).

### `Player.Ready` fires once — it does NOT re-fire on package reload
[verified 2026-08-15 · Nanos 1.151.2]

- `Player.Subscribe("Ready", ...)` (server-side) fires when the client "fully joined, loaded the map and all entities and is ready to play". It is one-shot per join and does **not** fire again when packages are reloaded. Do not rely on it as a "client reloaded" signal.

### Lua files are NOT auto-updated on the client
[verified 2026-08-15 · Nanos 1.151.2]

- A connected client keeps a cached/stale copy of a package's Lua files. Editing `.lua` files on disk does **not** push changes to clients. Run `package reload all` (server console) to re-download and reload the changed packages on the client.

### `package reload all` syncs deletions to connected clients (re-scan + file-list push)
[verified 2026-08-15 · Nanos 1.151.2]

- `package reload all` re-downloads files that were **added or modified**, and a file **deleted (or renamed) on the server is dropped from connected clients** — the reload makes the server re-scan its `Packages/` folders and pushes the updated file list, so clients remove stale copies. Verified live 2026-08-15 (collider session): a deleted `Trivial.lua` fixture kept running on the connected client (suite totals stayed inflated) until `package reload all` was run AFTER the deletion; the reload removed the file from the client's cache and the suite totals returned to baseline. Note: the reload must run after the deletion — deleting a file without a subsequent reload leaves the server's served file list (and every client) stale.
- The client keeps **two cache roots** for a package: `Saved/Packages/<pkg>` and `Saved/Packages/_1/<pkg>` (they can look like duplicate package copies; only one is the active download target).
- A client that was **offline at reload time** keeps its stale copy: deletions do not reach it until the next `package reload all` after it reconnects, or until its cache is cleared (`nanos-middleware`: `runner.py client cache-clear --package <pkg>`) to force a clean re-download on the next join.

### Client Lua load errors appear only in the client log
[verified 2026-08-15 · Nanos 1.151.2]

- When a client-side package file fails to load (syntax error, missing file), the failure is logged **only in the client log** — the server console stays silent, the client keeps a stale copy of the package, the client-phase handler never runs, and a collider client-test run just times out with zero client logs. Server-side reload diagnostics do not surface client-side load errors.

---

## 5. Concurrency

### Coroutines can yield through `pcall` / `xpcall`
[verified 2026-08-15 · Nanos 1.151.2]

- Lua coroutines may `yield` across `pcall`/`xpcall` boundaries in the Nanos runtime (validated by the collider `Async.lua` session runner, including yield-through-`xpcall`).

---

## 6. API signatures & console gotchas

### `Timer.SetTimeout` / `Timer.SetInterval` take the callback FIRST
[verified 2026-08-15 · Nanos 1.151.2]

- Signature: `Timer.SetTimeout(callback, milliseconds, ...)` — the callback is the **1st** parameter, milliseconds the 2nd. Passing `(800, function() end)` raises `Expected 'function', got 'number' in the 1st parameter.` (official: `StaticClasses/Timer.json`).

### `Console` exposes only `Log` / `Warn` / `Error` — `Console.log` is nil
[verified 2026-08-15 · Nanos 1.151.2]

- The static functions are `Console.Log`, `Console.Warn`, `Console.Error` (plus `RegisterCommand`/`RunCommand`/`Debug`/`Subscribe`/`Unsubscribe`). `Console.log` (lowercase) does not exist — calling it raises `attempt to call a nil value`.
- `Console.RunCommand("package reload all")` cannot invoke the native package command. On the native server, it logs `Console Command 'package reload all' not found!` and returns nil without raising (a surrounding pcall returns true). Use the operator console for that reset; pcall success is not dispatch success. Verified 2026-10-07, Nanos 1.157.1 (Unreal 5.7.4), [probe capture](../Packages/collider/.agents/NAT/evidence/reviews/tasks/005-remediation-runtime.log).
- `Console.RegisterCommand(command, callback, ...)` returns `nil` (unlike `Events.Subscribe`, which returns the registered callback function). There is no native `Console.UnregisterCommand` method. Verified 2026-10-08, Nanos 1.157.1 (Unreal 5.7.4).

### `GetPairs()` returns a NON-indexable iterator table
[verified 2026-08-15 · Nanos 1.151.2]

- `Player.GetPairs()` (and other `GetPairs` results) returns a special table where `#t` reports the count and `pairs(t)` iterates, but **`t[1]` is `nil`** and `ipairs(t)` iterates nothing. Use `for _, v in pairs(t)` (or engine iteration) — never `t[i]` indexing.

### `lua_run` / `client_lua_run` chunks have a fake current-file path
[verified 2026-08-15 · Nanos 1.151.2]

- Snippets run via `lua_run` / `client_lua_run` are chunks named `"lua_run"` / `"client_lua"`. Path-relative APIs (`Package.GetFiles("Server", ".lua")`, etc.) then resolve against a fake `Packages/lua_run` path and raise `filesystem error: ... [/home/.../Packages/lua_run]`. Probe path-relative behavior by loading a **real package file** (`Package.LoadFile("pkg/Server/x.lua")` and calling it) instead of from the snippet itself.

### `Server.GetVersion()` returns the engine version programmatically
[verified 2026-08-15 · Nanos 1.151.2]

- `Server.GetVersion()` returns the same value as the `Server Version:` startup banner line (e.g. `1.151.2`).

---

## 7. Server & client file/sandbox facts

### `Config.toml` cannot be opened via the `File` class (server)
[verified 2026-08-15 · Nanos 1.151.2]

- `File("Config.toml", ...)` raises `Cannot access Server's Config.toml file due security reasons!` for both read and write.

### Asset packs must be listed in `Config.toml` `[game].assets`
[verified 2026-08-15 · Nanos 1.151.2]

- Spawning an entity with an unloaded pack raises `Asset Pack 'X' not found! Make sure it exists and/or is being correctly loaded!` (observed with `"DefaultAssetPack::SM_Cube"` on a server with `assets = []`). The official built-in pack namespace is lowercase `nanos-world::` (per official docs, e.g. `StaticMesh(..., "nanos-world::SM_Cube")`).

### Client `File.GetFiles` CAN enumerate downloaded package files
[verified 2026-08-15 · Nanos 1.151.2]

- On the client, `File.GetFiles("../<pkg>/<dir>", ...)` enumerates downloaded package files — **including `.lua` file names** (e.g. `audit-probe/Shared/Index.lua`). Reading those files is still impossible (encryption + extension whitelist). This corrects the older claim that client `File.GetFiles` only sees `.transient/`.
- Returned names include the package prefix and search path, e.g. `File.GetFiles("../clogs-bridge/Shared", ".lua", -1)` → `clogs-bridge/Shared/Config.lua`, `clogs-bridge/Shared/Collider.lua`, `clogs-bridge/Shared/Index.lua`, `clogs-bridge/Shared/LogType.lua`. Strip the `"<pkg>/"` prefix to get package-relative paths. [verified 2026-08-15 · Nanos 1.151.2 — from the `collider` client context]

### Client Lua files are stored encrypted on disk
[verified 2026-08-15 · Nanos 1.151.2]

- The client package cache (`AppData/Local/NanosWorld/Saved/Packages/<pkg>/...`) stores `.lua` files as encrypted binaries (not plaintext). Package downloads on the client match exactly: `Package.toml` + `Client/` and `Shared/` contents (`.lua` and subfolders, incl. WebUI resources like `.html`); `Server/` files and root-level files (README, docs, `.git`, licenses) are never downloaded.

### Client `.transient/` writes land in `<client cache>/Packages/.transient/`
[verified 2026-08-15 · Nanos 1.151.2]

- A client-side `File("name.txt", true, false)` writes to `<client-cache>/Saved/Packages/.transient/name.txt` (verified on disk after write+read round-trip).

### WebUI: `SetVisibility` is the documented visibility function
[verified 2026-08-15 · Nanos 1.151.2]

- `wui:SetVisibility(WidgetVisibility.Hidden)` is the documented function (`Classes/WebUI.json`) and is reflected in `wui:GetVisibility()`. Canonical HTML path for package UI files: `WebUI("Name", "file://UI/atm.html")` (relative to the package's `Client/` folder). The Lua↔JS bridge (`ui:CallEvent` → JS `Events.Subscribe`, JS `Events.Call` → `ui:Subscribe`) was verified end-to-end on a live client.

### `--enable_unsafe_libs` gates `io.*` / unsafe `os.*` (server-side only)
[verified 2026-08-15 · Nanos 1.151.2]

- Without the flag, `io.open`, `os.getenv`, `os.rename` raise: `Called a disabled unsafe function. To be able to run it (only on server side), start the server with '--enable_unsafe_libs' (at your own risk).` With the flag they work (verified: `io.open` write, `os.getenv`, `os.rename`).

### `Server.GetCustomSettings()` is read at server start only
[verified 2026-08-15 · Nanos 1.151.2]

- `Server.GetCustomSettings()` reflects the `[custom_settings]` table from `Config.toml` as it was at **server start**. Editing `Config.toml` after the server is running (and running `package reload all`) does **not** change the values returned — restart the server to pick up new custom settings. (This is why collider/clogs-bridge read it once at package load.)

---

## 8. Timers & timing

### Same-tick timer ordering is unspecified (not FIFO, not expiry-sorted)
[verified 2026-08-15 · Nanos 1.151.2]

- When two `Timer.SetTimeout` timers expire in the **same tick**, the engine fires them in an order that is **not** documented: not FIFO by registration and not sorted by expiry. In practice a 50 ms timer fired **before** a 40 ms timer when both elapsed in the same tick. Never write a deterministic test that assumes a shorter-delay timer fires first when both can expire in the same tick — separate them by a full tick (e.g. 1 ms vs 1000 ms).

### Timer delays quantize to the engine tick
[verified 2026-08-15 · Nanos 1.151.2]

- Timer delays are effectively quantized to the server tick interval (default 30 Hz ≈ 33 ms). A very short delay (e.g. 1 ms) and a same-tick delay are not reliably ordered; use a full tick's difference to guarantee ordering.

### `os.clock()` is CPU time, not wall-clock time
[verified 2026-08-15 · Nanos 1.151.2]

- `os.clock()` returns **CPU time**, not monotonic wall-clock time. For deadline/timeout math (e.g. collider's client aggregation deadline), `os.clock()` values are only valid for relative deltas within a single process; do not compare them against `Server.GetTime()` / `os.time()` wall-clock values across the network boundary.

### ResetSettings interval replacement passed one bounded native callback probe
[observed 2026-10-10 · Nanos 1.158.2 · client]

- In a 1.1-second client probe of `ClogsBridge.ResetSettings()`, five timer callbacks ran across two registrations. The original interval was invalid, its default-interval replacement was valid, and each queued marker was dispatched once. The capture supports this observed reset sequence; it does not establish every possible callback ordering or general `Timer.ClearInterval` race behavior. See the [probe script](../Packages/clogs-bridge/.agents/NAT/evidence/reviews/tasks/003-native-timer-probe.lua) and [captured output](../Packages/clogs-bridge/.agents/NAT/evidence/reviews/tasks/003-native-timer-probe.log).
- The earlier 2026-10-08 Nanos 1.157.1 probe called `SetInterval` and `ClearInterval` synchronously and observed no callback (`dispatched=0`). It did not test whether a running callback can trail interval replacement.

---

## 9. Entity iteration

### `GetPairs()` returns a live iterator table for `pairs()` (not a copy)
[verified 2026-08-15 · Nanos 1.151.3]

- `Player.GetPairs()` (and other `GetPairs()` results) must be consumed with `pairs()` — `ipairs()` iterates nothing because the proxy table has no array part; `#t` reports the count via the `__len` metamethod.
- `#` on a `GetPairs()` result **with holes** reports the true count (live spike: spawned 3 `StaticMesh`es, destroyed the middle one → `#StaticMesh.GetPairs() == 2`; `pairs()` iteration also yielded 2).
- `GetAll()` returns a real copied table — required when the table must outlive the iteration or when destroying entities inside the loop (official `BaseEntity.GetPairs` note: "Destroying Entities from inside a GetPairs() loop will cause the iterable to change size … use GetAll()"). Live spike confirmed: destroying entities inside a `GetPairs()` loop **skips** entities (2 of 3 destroyed in a single loop pass), while the same loop over `GetAll()` destroys all.

### `DefaultAssetPack` is loaded by default (even with `[game].assets = []`)
[verified 2026-08-15 · Nanos 1.151.3]

- `StaticMesh(..., "nanos-world::SM_Cube")` spawns successfully with `[game].assets = []` in `Config.toml` — the built-in `DefaultAssetPack` (`nanos-world::` namespace) is always loaded.

---

## 10. WebUI and host observation

### Light clients retain CEF execution, DevTools, and audio capability
[verified 2026-09-29 · Nanos 1.157.0]

- Tested with server 1.157.0 and Windows client 1.157.1 (CEF 151), using nanos-middleware's `--light` launch (`-nullrhi -log`). WebUI loaded, `IsReady()` returned true, the Lua/JavaScript event bridge worked, and an 80×80 canvas encoded a PNG. No Unreal game render window was available; the client exposed a console window.
- Auto-resized WebUIs settled at 1×1 or 2×2 in these light runs. Creating a WebUI with `auto_resize=false`, width 960, and height 640 produced a settled JavaScript viewport of 960×640 and matching `WebUI:GetSize()`. `Ready` initially reported a different viewport, so it does not prove final layout dimensions.
- `OpenDevTools()` opened a native Chromium inspector in light and full modes. Windows `PrintWindow` capture produced readable inspector PNGs; full-mode capture also produced a correct game/UI screenshot. Native mouse/keyboard input executed a diagnostic expression in the full client's DevTools Console, returning its result through the WebUI event bridge.
- A 440 Hz Web Audio oscillator played through `WebUI:SpawnSound` was captured by Windows WASAPI output loopback in both modes. The full recording had a clean 440 Hz signal; a light recording contained matching tone segments but lost focus during capture. `-nullrhi` alone does not make the browser or audio unavailable.
- With `Client.GetSettings().PlaySoundInDesktop=false`, initial unfocused captures were effectively silent despite the browser reporting `AudioContext.state="running"`. Focusing the client made its output capturable. Validate focus, mute state, and the actual recording rather than browser state alone.
- Probe and evidence: `Packages/spike-agent-observation/` in the devserver workspace, especially `.agents/NAT/research-report.md` and `Host/audio-analysis.json`.

### Tested launch flags did not expose a CEF CDP listener
[verified 2026-09-29 · Nanos 1.157.0]

- Server 1.157.0 / Windows client 1.157.1: light launch with `--remote-debugging-port=9222` and full launch with `--remote-debugging-port=9223 -cefdebug=9224` reached the shipping process command line but did not expose the requested host-local HTTP endpoints. `http://127.0.0.1:<port>/json/list` refused connections; host process inspection reported no game/CEF TCP listener.
- This verifies those launch attempts only. It does not establish that other flags, configurations, or future versions cannot expose CDP. Native `OpenDevTools()` continued to work.

---

## Native entity identity representations

[verified 2026-10-05 · Nanos 1.157.1 · Server and Client]

- Native engine instances are `userdata` whose `getmetatable(value)` is the engine class table (for example `StaticMesh Class` / `Player Class`). `rawget(value, "__entity")` raises on them and `value.__entity` is `nil`. `Class.Inherit()` instances are **tables** whose metatable is the inherited class table and whose `__entity` raw field is the backing `userdata`.
- `Server.GetEntityByID(id)` / `Client.GetEntityByID(id)` return the **same wrapper object** the script holds, for both native `userdata` and inherited-class tables (`rawequal` is true). This makes canonical lookup plus `rawequal` a positive identity test that rejects tables, proxies and copies of a real `__entity` backing field.
- [verified 2026-10-07 · Nanos 1.157.1 · Client] Native entities expose `IsA`, and its argument must be a native class table. A prior probe passed the string `"Entity"` and raised; that result did not show the method was unavailable. `Client.GetLocalPlayer():IsA(Character)` is callable and returns `false`: native Player is an Entity, but it is not a Character. `IsValid`, `GetID` and `GetClass` are also available. Destroyed instances report `IsValid() == false`, raise on `GetID`, and an old ID lookup may still return an entity, so validity must be checked before identity.
- Live evidence: `Packages/vnetworking/Shared/Tests/Probes/ResolverIdentityProbe.lua` on both realms (server `StaticMesh` and `Prop.Inherit` instance, client `Player`), retained in that package's `.agents/NAT/evidence/plans/013-native-*.log`.
- Current client class check: [VClass native group client result](../Packages/vclass/.agents/NAT/evidence/plans/015-native-group-client-green.json).
- [verified 2026-10-17 · Nanos 1.160.1 · server] A native entity handle can raise on ordinary indexing after it is destroyed, so the validity **field read** itself needs a guard, not only `GetID`: the conformance matrix's `destroyed_default` row kept `lua_type=userdata` but inspection raised `This entity has been destroyed and cannot be used.`, and a readiness regression that simulated an inaccessible player handle with an `__index` that raises failed with `destroyed entity` in the `index` metamethod. The assets-manager guard was changed to `pcall` the field read (`value.IsValid`) before deciding validity. Guard the whole probe with `pcall`; a nil check is not sufficient. Evidence: [011-native-server.log](../Packages/assets-manager/.agents/NAT/evidence/plans/011-native-server.log) (destroyed row), [011-red.log](../Packages/assets-manager/.agents/NAT/evidence/plans/011-red.log) (unguarded regression failure), [011-verification.md](../Packages/assets-manager/.agents/NAT/evidence/plans/011-verification.md) (correction note).

## Re-verification procedure

To re-verify any fact against the current engine:

1. `python nanos-middleware/scripts/runner.py server start`
2. Optionally spawn a client: `python nanos-middleware/scripts/runner.py client start` (wait for `signals wait --client-connected`).
3. Probe via server console: `python nanos-middleware/scripts/runner.py server exec "lua_run <code>"`, or client-side: `python nanos-middleware/scripts/runner.py server exec "client_lua_run <code>"`.
4. Read the result in the server log: `python nanos-middleware/scripts/runner.py logs --target server --since "<time>"`.
5. Update the relevant fact's `[verified ...]` marker with today's date and the `Server Version` from the startup line.

### Agent middleware integration and local-file origin restriction (2026-09-29)

Live client/server 1.157.1, Chromium 151, Windows client from WSL: the independent `middleware` package enumerates WebUI instances with `GetPairs()`, `GetID()`, `GetName()`, readiness and dimensions; local IDs include unsigned values such as 2147483648. Structured inspection, Promise evaluation, native DevTools open/close and readiness after reload work with `agent-tools` absent. A full client rendered a 960×640 WebUI and yielded a 976×679 native game screenshot; a light client yielded a 640×650 native DevTools screenshot and correctly had no game render window.

The local `file:` observation page displayed an access-denied unique-origin warning in DevTools for its own Index.html. The initial request's initiator was not established. Local classic script execution, stylesheet rendering (red computed color), DOM access and Lua/JS events worked. Explicit JavaScript fetches of the same HTML and Index.css failed with `TypeError: Failed to fetch`; ordinary resource tags working does not establish local fetch support. JSON null must stay serialized across Lua bridge hops because JSON.parse represents it as nil. Evidence: retained `Packages/spike-agent-observation/Host/middleware-*.png` and `Packages/middleware/.agents/NAT/validation.md`.

Canonical-path follow-up: a separate lowercase `Client/UI/index.html` fixture constructed with the documented `file://UI/index.html` form reproduced the same unique-file-origin warning only after native DevTools was opened (none captured before). CSS and classic JS worked; the resolved cache URL was correct. An about:blank/LoadHTML control showed no such warning, but the engine rejected ExecuteJavaScript on it as a non-local page. This disproves path capitalization as a fix in this fixture; the internal blocked request remains unidentified. Retained evidence: `Packages/spike-webui-origin/.agents/NAT/research-report.md` and Host screenshots/log.


## Native math table representation and precision

[verified 2026-10-02 · Nanos 1.157.1]

- Live Vector, Rotator, Color, and Quat constructor results are Lua tables with their corresponding engine class as metatable. Raw component keys are X/Y/Z, Pitch/Yaw/Roll, R/G/B/A, and X/Y/Z/W respectively.
- Constructor components retain doubles: a component of `1.0000000000001` remained exactly equal to that value in all four types, and a float32 pack/unpack changed it. Do not assume native constructor results are float32-safe when building a lossless codec.
- Rebuilding the component table with that class metatable preserved tested Vector arithmetic/Size, Rotator/Quat GetForwardVector, Color ToHex, and native-compatible real-client transfers in VNetworking task 012. This verifies those operations and representations on this engine version; re-probe before relying on it after an engine update.

Evidence: live server probes and `Packages/vnetworking/Server/Tests/CodecParityTests.lua` native precision/method cases; benchmark native/VNet fixture preflights and real-client suite on 2026-10-02.


## Class structure, safe inspection & deprecated class aliases

[verified 2026-10-04 · Nanos 1.157.1 / updated 1.159.0]

Detailed reference: [engine_class_discovery_and_deprecations.md](engine_class_discovery_and_deprecations.md) (and [historical_engine_behaviors.md](historical_engine_behaviors.md) for obsolete registry-based discovery).

- **Deprecated class aliases**: Deprecated classes (`Vehicle`, `TextRenderAlignCamera`, `TextRenderBevelType`, `WebUIVisibility`) are empty tables in `_G`. Their metatable has an `__index` function from `"Lua Global Shared Library"` which triggers `Warning: '[ClassName]' is deprecated and should not be used anymore.` whenever any field is accessed.
- **Safe raw access**: Checking table properties on unverified tables must use `rawget(tbl, key)` (e.g. `rawget(tbl, "_is_nanos_mock")`) to avoid triggering `__index`.
- **Safe class dumping**: Raw iteration via `next(tbl, key)` allows reading keys on native classes without triggering metamethods (`__index` or `__pairs`).
- **Dynamic discovery**: Native classes and runtime inherited classes are discovered via direct `_G` iteration (see [Native class discovery and inherited class lifecycle on 1.159.0](#native-class-discovery-and-inherited-class-lifecycle-on-11590)). Older discovery using `debug.getregistry().classes` and `debug.getregistry().inherited_classes` is obsolete due to registry restrictions in 1.159.0+ (see [`historical_engine_behaviors.md`](historical_engine_behaviors.md)).


## Local event argument delivery and inherited-class registration

[verified 2026-10-13 · Nanos 1.159.0 · Server and Client]

- **Metatable arguments are dropped**: `Events.Call(event, value, ...)` replaces any argument whose value carries a metatable with `nil` and shifts the remaining arguments left; the event name and argument count are otherwise preserved. Engine class tables (`Prop`), inherited class tables and plain API tables all carry a metatable and are dropped; a metatable-free plain table and a string pass through unchanged. Design local event payloads around primitives or metatable-free tables. Evidence: [`Packages/nclasses` task 005 argument probe](../Packages/nclasses/.agents/NAT/evidence/plans/005-event-argument-probe.log).
- **Observer errors do not abort dispatch**: an error raised inside one `Events.Subscribe` callback is logged by the engine (`Lua Error on User Defined Event`) and the remaining listeners still run; `Events.Call` returns `true`. A listener that returns `false` instead stops the dispatch immediately and makes `Events.Call` return `false`. Evidence: [`005-dispatch-probe-server.log`](../Packages/nclasses/.agents/NAT/evidence/plans/005-dispatch-probe-server.log).
- **ClassRegister delivery and re-subscription**: `Class.Subscribe("ClassRegister", handler)` delivers the new class table (a table argument, not a name) to listeners installed on any ancestor, including root providers, and it reports the same registration to every subscribed ancestor. `Class.Unsubscribe("ClassRegister", handler)` removes exactly that callback. The multi-package `nclasses` reload matrix recorded lost delivery after teardown/resubscription and further degradation across reloads ([`006-reload-matrix.md`](../Packages/nclasses/.agents/NAT/evidence/plans/006-reload-matrix.md)).
  On 2026-10-14, a fresh Nanos World 1.159.0 WSL2 server configured with only `middleware` and
  [`spike-br003-classregister`](../Packages/spike-br003-classregister/README.md)
  instead delivered both one-shot registrations (`first=1 second=1`; the engine
  also auto-loaded `default-blank-map`). The minimal sequence is not
  reproducibly failing in every setup; the triggering condition remains
  unresolved.
- **Inherited classes survive lifecycle boundaries**: `Server.UnloadPackage(name)` retains the classes created by that package with identical identity, globals and parent links; `package reload all` keeps the tables and parent links while the fresh code generation must scan again to classify them. Re-registering a retained name is rejected with `There is already an inherited class with the name '<name>'!`. Evidence: [`006-stale-class-probe.log`](../Packages/nclasses/.agents/NAT/evidence/plans/006-stale-class-probe.log).

## Package environment exposes native backing handles on 1.159.0

[verified 2026-10-13 · Nanos 1.159.0 · offline server]

- Iterating the exported `collider` package environment with `pairs` and checking values with `type` found `Package_I` and `Timer_I` as userdata fields. The public `Package` and `Timer` tables remain separate API facades. Per-file environment isolation must omit those engine-owned backing handles and install its tracked public facades; other live userdata values still require an explicit capability failure unless an owned adapter can isolate them.

Evidence: [Collider task 062 1.159.0 server runtime capture](../Packages/collider/.agents/NAT/evidence/plans/062-task062-runtime-followup.log).

## Sandbox module re-instantiation splits process-global module state

[verified 2026-10-06 · Nanos 1.157.1 · Server and Client]

- `Package.LoadFile(path)` returns a compiled chunk, and calling `chunk(env)` executes the module body with `env` as its environment. A module loaded this way is a fully independent instance: two loads of the same path produce different tables, upvalues and module-level registries, and neither is the copy the engine cached for the package.
- Consequence for loader/test tooling: re-loading a framework module that owns process-global state creates a second, disconnected copy of that state. Verified live with collider's `Shared/Async.lua` — a sandboxed test file that re-required it through a per-file loader received a second Async session stack, so the running session thread (owned by the original instance) was never resumed and the test session hung until the server restarted. Isolate only modules whose state is file-local; delegate framework and lifecycle modules to `Package.Require`.
- The verified positive case is the same mechanism used deliberately: a per-file isolated load gives the next file a pristine module while the engine-cached instance keeps the previous file's mutations, which is what makes `collider ptest --isolate` able to isolate module state between test files.

## Safe file existence probing and native `File.Exists` behaviors

[verified 2026-10-10 · Nanos 1.158.2 · Server and Client]

- **Native `File.Exists("")` returns `true`**: Passing an empty string `""` to native `File.Exists` evaluates to `true` on the engine runtime (as it resolves to the current working directory). Probing utilities must guard against empty/whitespace paths explicitly.
- **Native `File.Exists` raises an unhandled error on path traversal**: Calling `File.Exists("Packages/../../etc/passwd")` raises a native Lua error: `Error on calling method 'File.Exists()': Cannot load file '...'. On Server side you are only allowed to access files that are inside the 'Server/' folder!` rather than returning `false`. All native `File.Exists` invocations must be guarded by `pcall`, and callers should sanitize against `..` directory traversal before probing.
- **Filesystem prefix differences across sides**:
  - **Server**: Package-relative files on disk are prefixed with `Packages/<pkg>/...` (e.g. `Packages/collider/Shared/Sandbox.lua`).
  - **Client**: Downloaded package files are located outside the executing package sandbox and accessed via `../<pkg>/...` (e.g. `../collider/Shared/Sandbox.lua`).
- **Client encrypted scripts and non-executing fallback**:
  - The native `File` class cannot read `.lua` files (not on the whitelist).
  - On the client, native `File.Exists` works for non-whitelisted extensions, but if a candidate script is packaged in an encrypted container or unreadable via direct filesystem queries, `pcall(Package.LoadFile, "<pkg>/<path>.lua")` serves as a safe fallback probe (which compiles the chunk without executing it).



## Native dimension discovery and lifecycle

### Dimension setters coerce values beyond the documented ID domain
[verified 2026-10-11 · Nanos 1.158.2 · offline server]

- `Server.SetDefaultPlayerDimension`, `Server.SetDefaultEntityDimension`, and `Prop:SetDimension` round-tripped 1, 2, 37, and 65535. They rejected 0, NaN, positive infinity, strings, booleans, and missing values.
- The same setters accepted 65536, -1, and 1.5. Getter values were 65536, 4294967295, and 1 respectively. This describes setter/readback behavior only; it does not expand the documented supported dimension domain. Library code should remain within the official 1..65535 range and apply its own integer validation.
- Probe evidence: [`001-native-bounds.log`](../Packages/vdimension/.agents/NAT/evidence/plans/001-native-bounds.log), [`001-restoration.log`](../Packages/vdimension/.agents/NAT/evidence/plans/001-restoration.log).

### Prop event subscriptions include instances of a later inherited class
[verified 2026-10-11 · Nanos 1.158.2 · offline server]

- A listener subscribed to `Prop` before `Prop.Inherit("VDimNativeDiscoveryChild")` received the child instance's `Spawn`, `DimensionChange`, and `Destroy` events once each. The callback's `GetClass()` returned the child class.
- A preexisting Prop remained visible to a later `Prop.GetPairs()` scan. The parent scan contained three Props while the child scan contained one; code that unions these enumerations must deduplicate instance identity.
- This directly verifies only Prop and a runtime-created Prop child. It is not a per-class guarantee for every native entity type.
- Probe evidence: [`001-membership-events.log`](../Packages/vdimension/.agents/NAT/evidence/plans/001-membership-events.log), [`001-native-discovery-runtime.log`](../Packages/vdimension/.agents/NAT/evidence/plans/001-native-discovery-runtime.log).
- [verified 2026-10-14 · Nanos 1.159.0 · offline server] A repeated Prop/child sample after NClasses initialization produced three unique instances and one duplicate across parent and child `GetPairs()` results; exact object identity is required when merging these results. The probe also observed Spawn, DimensionChange and Destroy on the inherited Prop child. This remains a Prop hierarchy sample, not a guarantee for every native class. Evidence: [`014-green-server.log`](../Packages/vdimension/.agents/NAT/evidence/plans/014-green-server.log).

### Player disconnect ordering preserves a readable Player during Destroy
[verified 2026-10-11 · Nanos 1.158.2 · offline server with one managed client]

- On a real client disconnect, `Player.Destroy` fired before `Server.PlayerDisconnect`. In the `Player.Destroy` callback, `IsValid()` was true, `GetID()` was callable, and `Player.GetPairs()` still contained one entry. `Server.PlayerDisconnect` then ran with five string arguments.
- A membership observer should remove the Player from its index in `Player.Destroy`; `Server.PlayerDisconnect` is a later identity-free notification, not a replacement carrying a Player reference.
- Probe evidence: [`001-late-load-disconnect.log`](../Packages/vdimension/.agents/NAT/evidence/plans/001-late-load-disconnect.log).

### Dimension-capable native class discovery is broader than documented support
[verified 2026-10-11 · Nanos 1.158.2 · server realm]

- Raw inspection of native class tables in `_G` found 34 class tables matching server globals. Eighteen exposed both `GetDimension` and `SetDimension`; all eighteen also exposed callable `GetPairs` and completed an enumeration. (Historically discovered via `debug.getregistry().classes` on 1.158.2; see [`historical_engine_behaviors.md`](historical_engine_behaviors.md)).
- Seventeen of those classes have an official entity/actor API contract and are retained as supported candidates. `CharacterGASP` exposed the methods at runtime but lacked an official class API contract, so it was excluded. `Vehicle` was not an instantiable native class root; `VehicleWheeled` and `VehicleWater` were.
- These are discovery and enumeration observations. Only Prop event delivery and real Player lifecycle events were directly exercised in this spike; other classes still need event/cascade acceptance coverage.
- Probe evidence: [`001-class-coverage.csv`](../Packages/vdimension/.agents/NAT/evidence/plans/001-class-coverage.csv), [`001-native-discovery-runtime.log`](../Packages/vdimension/.agents/NAT/evidence/plans/001-native-discovery-runtime.log).

### Routing an occupied Character via Player exits its wheeled vehicle
[verified 2026-10-11 · Nanos 1.158.2 · offline server with two managed clients]

In a managed offline server with two real Windows clients (Player IDs 11 and 12), a Player possessed Character holding a Melee and carrying a nested pair of attached Props entered seat 0 of a probe-created `VehicleWheeled` with a configured `SetDoor` seat. Calling only `Player:SetDimension(2)` moved the Melee, child Prop, root Prop, controlled Character, then Player (the observed `DimensionChange` callback order). `Character:GetVehicle()` then returned nil and `GetVehicleSeat()` returned -1; the vehicle remained valid in the source dimension. The destination client saw the Player, Character, held object and attached actors, while the source client saw the vehicle but not the moved graph. This is native engine propagation; the library must not synthesize it.

The result is scoped to Nanos 1.158.2 and the recorded fixture. The transfer case was a successful native route. The separately tested invalid dimension 0 was rejected and left the Player, Character, picked Melee and attachment graph unchanged. Process-to-player attribution for the downloaded package marker remained unavailable.

Probe evidence: [`002-possessed-route-seat-response.json`](../Packages/vdimension/.agents/NAT/evidence/plans/002-possessed-route-seat-response.json), [`002-client-possessed-primary-11.json`](../Packages/vdimension/.agents/NAT/evidence/plans/002-client-possessed-primary-11.json), [`002-client-possessed-graph-11.json`](../Packages/vdimension/.agents/NAT/evidence/plans/002-client-possessed-graph-11.json), [`002-client-possessed-primary-12.json`](../Packages/vdimension/.agents/NAT/evidence/plans/002-client-possessed-primary-12.json), [`002-client-possessed-graph-12.json`](../Packages/vdimension/.agents/NAT/evidence/plans/002-client-possessed-graph-12.json), [`002-failure-actor-cleanup-response.json`](../Packages/vdimension/.agents/NAT/evidence/plans/002-failure-actor-cleanup-response.json). Task002 commit `7485c1d` retains the full matrix and run context.

---

## Native JSON serialization and deserialization behaviors

### Native `JSON.parse` Deserializes String Representations Only for `native-lua-library` Classes
[verified 2026-10-11 · Nanos 1.158.2 · Server]

- **Automatic Constructor Deserialization**: When `JSON.parse` processes a string literal matching a constructor format such as `"Vector(1, 2, 3)"`, `"Rotator(0, 90, 0)"`, or `"Color(1, 0, 0, 1)"`, the engine automatically instantiates the corresponding Lua table populated with its native class metatable.
- **Strictly Restricted to `native-lua-library` Classes**: Automatic class instantiation is strictly limited to the math and utility classes defined in the engine's built-in `native-lua-library` (`official/native-lua-library/Classes/`):
  - `Vector` (`Vector.lua`)
  - `Rotator` (`Rotator.lua`)
  - `Color` (`Color.lua`)
  - `Quat` (`Quat.lua`)
  - `Vector2D` (`Vector2D.lua`)
  - `Matrix` (`Matrix.lua`)
- **No Arbitrary Code Execution or Custom Class Construction**: `JSON.parse` does not evaluate arbitrary Lua code, invoke unexposed functions, or instantiate custom user-defined classes or entity classes (such as `Prop`, `Character`, `Database`). Strings matching other patterns remain plain Lua strings.
- **Null & Collection Semantics**:
  - `JSON.parse("null")` evaluates to `nil`.
  - In JSON arrays containing `null` elements (e.g. `[1, null, 3]`), the null entries decode as `nil` holes in the resulting sequential table.
  - `JSON.parse("{}")` and `JSON.parse("[]")` both decode to empty tables `{}`. Conversely, `JSON.stringify({})` serializes an empty table as `"[]"`.
- Probe evidence: [`005-native-probe.log`](../Packages/vconfig/.agents/NAT/evidence/tasks/005-native-probe.log), [`NativeJSONProbe.lua`](../Packages/vconfig/Server/Tests/Probes/NativeJSONProbe.lua).


---

## Native class discovery and inherited class lifecycle on 1.159.0

[verified 2026-10-13 · Nanos 1.159.0 · offline server and one real native client]

Detailed classifier decision and raw captures: [nclasses Task 001](../Packages/nclasses/.agents/NAT/evidence/plans/001-classifier-decision.md) and [Task 002](../Packages/nclasses/.agents/NAT/evidence/plans/002-inheritance-decision.md).

- **Registry access is gone, `_G` scan works**: `debug.getregistry()` still exists but is rejected by the default restrictions; the realm's `_G` holds every native class object. Raw `next`/`rawget` iteration invokes no candidate metamethod (a sentinel `__index`/`__newindex`/`__pairs`/`__call` counter stayed at zero on both realms).
- **Engine class object shape**: a table with a non-empty string `rawget(t,"__name")`, a table `__entities`, a table `__custom_function`, a table `__inherited_classes`, a numeric `__id` and a metatable holding C functions. Entity/instantiable classes additionally expose `GetPairs`, `GetAll`, `GetCount` and `GetByIndex`; static classes do not. Structs (`Vector`, `Rotator`, `Color`, `Quat`, `Vector2D`, `Matrix`) are Lua tables whose metatable holds only a Lua `__call`; enums are number-only tables; deprecated placeholders (`Vehicle`, `TextRenderAlignCamera`, `TextRenderBevelType`, `WebUIVisibility`) are empty tables whose metatable `__index` is a Lua function with `debug.getinfo` source `Lua Global Shared Library`.
- **Utility classes are structurally identical to static classes**: `JSON` and `TOML` carry the same scaffold and the same shared `__index` C function as `Server`/`Events` (identical `__function` table size); structural discovery cannot exclude them without a maintained catalog.
- **Side separation is structural**: `_G.Server` exists only on the server (24 entity and 10 static classes found) and `_G.Client` only on the client (32 entity and 21 static classes found); `World` is a 1.159.0 static class absent from the local API snapshot.
- **Inherited classes are globals with the native scaffold**: `Class.Inherit(name)` registers the class in the engine *and* writes `_G[name]`, even when the declaring package keeps it in a private `_ENV` local. `GetParentClass()` returns `nil` on native roots and the parent table by identity on subclasses, which separates the inherited category. There is no global inherited-class registry (`_G.__inherited_classes` is `nil`).
- **`GetInheritedClasses(true)` is recursive** and returns descendants deepest-first; `(false)` returns direct children only. Both are dot-call statics bound to the class (`Prop.GetInheritedClasses(true)`); `Prop.Inherit(name, custom_values)` is also a dot-call static taking no explicit `self` (`Prop.Inherit("Child")`). (A pre-1.160.0 bug where passing explicit `self` falsely reported an error in the 2nd parameter was fixed in Nanos 1.160.0; see [historical_engine_behaviors.md](historical_engine_behaviors.md)).
- **Ancestor `ClassRegister` delivery covers two-level chains**: a listener on the root received both the child and the immediately created grandchild with no `_G` rescan. A listener installed on both the root and the intermediate class receives the same registration twice, so consumers must deduplicate by class-table identity. `Unsubscribe("ClassRegister", callback)` removes exactly the callback returned by `Subscribe`.
- **Package unload retains inherited classes**: `Server.UnloadPackage(name)` (deferred, emits `PackageUnload`) leaves the class table, its `__id` and its `_G` global alive, and `GetInheritedClasses(true)` still lists it. `Class.Inherit` with a name owned by another environment raises `There is already an inherited class with the name '<name>'!`, while the owning environment receives the existing table again. `package reload all` restarts the Lua VM, clears the class globals and lets the same name be registered again.
- **No `Server.Log`**: on 1.159.0 logging goes through `Console.Log`/`Warn`/`Error`/`Debug`; `Server.Log` does not exist.


---

## Client Steam authentication on 1.160.1 (managed light clients)

[verified 2026-10-16 · Nanos 1.160.1 · offline server + managed Windows light clients]

- **Each client instance needs a Steam Web API auth ticket.** After many client
  launches in one session (and several force-stopped clients) the client starts,
  stays alive and never joins; its own log
  (`%LOCALAPPDATA%\NanosWorld\Saved\Logs\NanosWorldCore.log`) records
  `FATAL  Failed to get Steam Auth Ticket for Web API! Too many Steam auth tickets
  may be pending`, while the server side shows no connection attempt at all
  (`connections_total: 0`) and remains ready and listening.
- **Recovery is operator-side**: restarting the Steam client clears the pending
  ticket pool; no server/client setting changes the outcome. Reduce the number of
  launches (reuse one client per session) and avoid force-stopping clients, which
  leaks their tickets.
- **Both sides must run the same Steam app context.** The server warns
  `Running as nanos world Playtest (Playtest App ID). Only players who launch the
  Playtest can join.` when launched without `--steam_app "game"`, so a base-game
  client cannot join a Playtest server even when Steam authentication succeeds.
- **Offline client mode fails with Steam peer-certificate `4003`.** [verified 2026-10-17 · Nanos 1.160.1]
  Managed light clients launched with `offline: true` (the manager option, or the
  equivalently measured `-offline` argument) did not complete the connection:
  `start_clients` timed out waiting for `client_ready` and the server log recorded
  `has disconnected (before completely connected). Reason: 4003 (Closed by Peer -
  Bad cert: CA key 13151444190962006299 is not known to us)`. Retries reproduced
  the same disconnect (two attempts in each of the alpha and beta seats, three
  fresh launches in the BR-006 control). An otherwise identical online light client
  connected and answered an authenticated `client_lua_run` (`CLIENT_REPAIR_OK` in
  the controlled repair session; the beta seat's later online client also passed
  its readiness round trip). Offline-launch client logs were empty (0 bytes), so
  the failure is observable from the server/session log, not the client log.
  Launch online and retry once on a transient instead of using offline mode for
  Steam Web API auth-ticket avoidance. Evidence:
  [BR-006](../feedback/bugs/BR-006-offline-light-client-fails-to-connect-with-steam-4003.md),
  alpha [001-native-client.log](../Packages/vclass-fixture-alpha/.agents/NAT/evidence/plans/001-native-client.log),
  beta [001-client-offline-4003.log](../Packages/vclass-fixture-beta/.agents/NAT/evidence/plans/001-client-offline-4003.log)
  and [001-client-offline-attempt-1.json](../Packages/vclass-fixture-beta/.agents/NAT/evidence/plans/001-client-offline-attempt-1.json);
  online control [signals.json](../nanos-agents-output/parallel-fifth-run/receipts/client-repair/signals.json)
  and [roundtrip.json](../nanos-agents-output/parallel-fifth-run/receipts/client-repair/roundtrip.json).

---

## VConfig client hydration on join and reload on 1.160.1

[verified 2026-10-16 · Nanos 1.160.1 · offline server + one real native client]

- **Join-synchronized values arrive without a `Client.ValueChange` event.** Values
  that were synchronized globally before a client joins are present in that
  client's store (`Client.GetValue` returns them, keys and revision observed as 26
  keys / rev 4) but no `Client.ValueChange` fires for the joining client, so a
  hydration pipeline built only on `ValueChange` reports the state as missing.
  Enumerate `Client.GetAllValuesKeys()` after load (bounded window) and on
  `SpawnLocalPlayer` instead.
- **Reload re-hydration**: after a package reload the same enumeration over a
  bounded post-load window restores the client snapshot without a `ValueChange`
  delivery.

---

## Probe and file-API limits on 1.160.1

[verified 2026-10-16 · Nanos 1.160.1 · managed sessions, server and client realms]

- **`lua_run` probes cannot see package exports.** A nil
  `_G["_<package>_ENV"]` read from a console `lua_run` chunk is not evidence that a
  package failed to export an environment: the console evaluation scope does not
  reach package environments (observed for `events-fixture-alpha` and the collider
  reload fixtures while `collider`/`collider-external` read back correctly). Verify
  exports from inside Collider tests or package code instead.
- **The `File` API is read-only in 1.160.1.** There is no `File.Write`/`File.Read`
  for sandboxed package code; fixture data must ship as package files
  (`LoadFile`/`Package.LoadFile`) rather than be written at runtime.
- **Client reload readiness is a stability timer.** After a package reload the
  client's ready acknowledgement requires a stable state entry for one 100 ms
  window; if the state table entry is replaced within that window the ack is
  withheld and a `--reload` test run fails in phase `ready` even though the package
  reloaded (server generation advanced and the package loaded). Treat a missing ack
  as an ack-path defect, not as a failed reload.

---

## Server clock and unload-surviving native values on 1.160.1

[verified 2026-10-16 · Nanos 1.160.1 · managed sessions with a live client]

- **`Server.GetTime()` is an epoch clock in milliseconds.** Code that treated it as
  seconds produced durations 1000× too large (`Result.Timing.DurationMs` in VConfig
  was measured against it and corrected).
- **Server-only native values survive a package unload/load cycle.** After
  `Server.UnloadPackage(name)` / `Server.LoadPackage(name)` the unloaded package's
  server-side native values were still present for a client (observed as an unload
  tombstone at revision 2→3, then generation 2 with the durable override), which is
  why VConfig persists a server-only watermark to fence stale owners after reload.

---

## Package file API details on 1.160.1

[verified 2026-10-16 · Nanos 1.160.1 · Collider sandbox and managed sessions]

- **`Package.LoadFile` raises for an absent path** — it never returns `nil`, so a
  caller that only checks the return value never sees the failure; wrap it.
- **`Package.GetFiles` reflects the loaded package copy, not the disk copy.** After
  a client-side file is added on disk, the listing still omits it until the package
  is reloaded, which is what makes a "stale client copy" detectable from inside the
  runtime.
- **The mock-aware `type()` wrapper can execute a candidate `__eq`.** Capturing the
  engine `type` at load time (rather than calling `type()` during diagnostics)
  avoids running user metamethods from inside failure reporting.

---

## Asset metadata, precache and constructor authority on 1.160.1

[verified 2026-10-17 · Nanos 1.160.1 · offline dedicated server and online light clients]

- **`Assets.GetAssetPath` returns `""` for missing, wrong-category and
  unknown-pack references.** A valid reference
  (`nanos-world::SM_Cube` with `AssetType.StaticMesh`) resolved to
  `/Game/NanosWorld/Props/BasicShapes/SM_Cube`; a missing key
  (`nanos-world::W5MissingAssetProbe`), the same key with the wrong category
  (`AssetType.Sound`) and an unknown pack (`w5-absent-pack::X`) all returned `""`
  (type `string`), not `nil`, and none raised. The empty string is therefore the
  measured unavailability sentinel: treat only a nonempty string as available and
  do not infer the failure kind from the return value. Evidence:
  [002-native-server.log](../Packages/assets-manager/.agents/NAT/evidence/plans/002-native-server.log),
  [002-verification.md](../Packages/assets-manager/.agents/NAT/evidence/plans/002-verification.md),
  and the repeated matrix in [011-native-server.log](../Packages/assets-manager/.agents/NAT/evidence/plans/011-native-server.log).

- **`Assets.Precache` is server-authority only and does not validate its input.**
  On a client the call raises
  `Error on calling method 'Assets.Precache()': This method is server-side only!`;
  `AssetManager.GetPrecacheStatus()` then reports `supported=false`,
  `server_managed=true`, `submissions=0` and `side=client`. On the server,
  `pcall(Assets.Precache, ...)` returned `ok=true, err=nil` for a valid reference,
  a missing reference and a wrong-category reference. The engine logged
  `ERROR Asset '...' of type '...' not found in ... Asset Pack!` for the latter two,
  but the Lua call still succeeded, so its return is not a validation result.
  Validate with `Assets.GetAssetPath` (and a loaded-pack check) before submitting;
  do not expect a synchronous confirmation, a completion event or client
  readiness. Evidence:
  [010-native-server.log](../Packages/assets-manager/.agents/NAT/evidence/plans/010-native-server.log),
  [010-native-client.log](../Packages/assets-manager/.agents/NAT/evidence/plans/010-native-client.log),
  [010-verification.md](../Packages/assets-manager/.agents/NAT/evidence/plans/010-verification.md).

- **Constructor authority is side-specific.** The server realm has no `Sound`
  global (the server matrix's `sound_on_server` entry failed with `attempt to call
  a nil value`), while both online clients had a `Sound` class table and
  successfully constructed and played `nanos-world::A_12Gauge_Shot`
  (`IsPlaying()=true`). Conversely, the client has a `Character` class table but
  cannot instantiate it: `Character(...)` raised `You cannot instantiate this
  Entity!` on both clients, while the same constructor succeeded on the server.
  Branch constructor use by realm rather than assuming a shared class surface.
  Evidence: [011-native-server.log](../Packages/assets-manager/.agents/NAT/evidence/plans/011-native-server.log),
  [011-native-client.log](../Packages/assets-manager/.agents/NAT/evidence/plans/011-native-client.log),
  [011-verification.md](../Packages/assets-manager/.agents/NAT/evidence/plans/011-verification.md).

---

## Package reload scope and package-owned globals on 1.160.1

[verified 2026-10-17 · Nanos 1.160.1 · managed sessions, server and client]

- **A package's own `_G` writes do not survive that package's reload.** A `_G`
  generation counter written by `vclass-fixture-factory` while the package loaded
  read back as `nil` after `package reload vclass-fixture-factory`; the package
  environment is restored to its pre-load snapshot. Probe state that had to outlive
  a single-package reload was written from a `lua_run` console chunk
  (middleware-owned) and read back after two `package reload
  vclass-fixture-alpha` boundaries and after `package reload vclass` plus
  `package reload vclass-fixture-factory`; it stayed readable because it lived
  outside the reloaded package, not because package globals persist. Put surviving
  capture state in the console coordinator or in a package that is not reloaded.
  Evidence:
  [factory friction #2](../nanos-agents-output/parallel-fifth-run/vclass-fixture-factory-2026-10-17-tooling-friction.md),
  [001-native-server.log](../Packages/vclass-fixture-factory/.agents/NAT/evidence/plans/001-native-server.log),
  [001-native-server-probe.log](../Packages/vclass-fixture-factory/.agents/NAT/evidence/plans/001-native-server-probe.log),
  [001-native-consumer-setup.lua](../Packages/vclass-fixture-factory/.agents/NAT/evidence/plans/001-native-consumer-setup.lua).

- **Manager `reload_packages` is a full reload, not a changed-packages reload.**
  Two captures show it. In the 033 session only `vclass` was editable, the reload
  receipt's `file_changes.vclass` is empty, yet the server log shows
  `package reload all` unloading and reloading every loaded package: `api-lib`,
  `clogs-bridge`, `middleware`, `collider`, `collider-external`, `nclasses`,
  `events`, the three events fixtures, `vnetworking`, `vnetworking-benchmark`,
  `vclass`, the three vclass fixtures, `vperms`, `vconfig`, `table-benchmark` and
  `default-blank-map`. In the factory seat, a `reload_packages` called for a
  factory-only edit also reloaded `vclass`, `events`, every fixture and the world
  packages. The manager receipt defines `reload_scope` as `package reload all`
  restoring the configured startup set, and the beta verification states the
  dispatch equivalence. Treat every `reload_packages` as a full process-state
  restart when planning generations, readiness and registration. Evidence:
  [w5vc033-reload-packages.json](../nanos-agents-output/parallel-fifth-run/receipts/w5vc033-reload-packages.json),
  [033-server-consumer-unload.log](../Packages/vclass/.agents/NAT/evidence/plans/033-server-consumer-unload.log),
  [beta 001-verification.md](../Packages/vclass-fixture-beta/.agents/NAT/evidence/plans/001-verification.md),
  [factory friction #3](../nanos-agents-output/parallel-fifth-run/vclass-fixture-factory-2026-10-17-tooling-friction.md).

- **A manager full reload resets framework generations and VClass class-ID
  spaces.** The full `reload_packages` path was measured to reset framework
  generations and VClass class-ID spaces, invalidating an identity design based on
  class definition IDs; the workaround was to treat
  `reload_packages` as a full reload and never key durable identity on
  framework-level counters. This was measured for the manager's full reload
  (`reload_packages`); a single-package `package reload <pkg>` was not separately
  probed for class-ID stability here. Evidence:
  [factory friction #3](../nanos-agents-output/parallel-fifth-run/vclass-fixture-factory-2026-10-17-tooling-friction.md).

## Native pickable interaction and automatic drops on 1.160.1

- **Real player input raises `Character.Interact` then `BasePickable.Interact`,
  and a `false` return gates the engine pickup before any ownership change.**
  [verified 2026-10-18 · Nanos 1.160.1] With a full Windows client, a possessed
  `Character`, a real `Melee` under the crosshair and one synthesized `E`
  keypress, the server saw `Character.Interact` followed by
  `Pickable.Interact`. When the `Pickable.Interact` handler returned `false`,
  no `PickUp` event fired, `Character:GetPicked()` and `Pickable:GetHandler()`
  stayed `nil`, and the actor stayed in place. With the handler returning
  `true`, `Pickable.PickUp` and `Character.PickUp` fired and the engine attached
  the actor. The engine interaction is a camera-ray test: a pickable at the
  character's feet with a horizontal view raised neither `Character.Highlight`
  nor `Interact`, while `ViewMode.TopDown` on the same actor raised both.
  Evidence: Pickable Inventory task 009,
  [transcript](../Packages/pickable-inventory-2/.agents/NAT/evidence/tasks/009-live-full-client-transcript.log),
  [full-client verification](../Packages/pickable-inventory-2/.agents/NAT/evidence/tasks/009-full-client-verification.md).

- **`Character.Drop` does not deliver `triggered_by_player`, and held pickables
  cannot change network authority.** [verified 2026-10-18 · Nanos 1.160.1] On
  the same build, `Character.Drop(self, object, triggered_by_player)` received
  `nil` for player input, script drops and death drops, while
  `Pickable.Drop(self, character, triggered_by_player)` reported `false` in the
  same transitions. Calling `pickable:SetNetworkAuthority(player)` while the
  pickable is attached or picked up is refused with `You can't override the
  Network Authority for this entity as it isn't being Network Distributed (i.e.
  if it's Attached, Grabbed, Picked Up, Possessed or Driven)`, so a held item
  cannot produce an authority-change automatic drop through the API. A
  possessed `Character` and its `Player` both survive `Character:SetHealth(0)`,
  and the Player re-possessed a freshly spawned `Character` afterwards.
  Evidence: Pickable Inventory task 009,
  [transcript](../Packages/pickable-inventory-2/.agents/NAT/evidence/tasks/009-live-full-client-transcript.log).

- **OS-synthesized input reaches a full Unreal client window.** [verified
  2026-10-18 · Nanos 1.160.1] `SetForegroundWindow` on the tracked
  `UnrealWindow` handle followed by `keybd_event` (and `mouse_event` for camera
  aim) from the Windows host produced real `Interact`/`Drop` gameplay input and
  camera movement in the game; the engine exposes no input-simulation API, so
  this is the reproducible path for agent-driven client-input verification.
  Evidence: Pickable Inventory task 009,
  [full-client verification](../Packages/pickable-inventory-2/.agents/NAT/evidence/tasks/009-full-client-verification.md),
  [game screenshot](../Packages/pickable-inventory-2/.agents/NAT/evidence/tasks/009-live-full-client-game.png).
