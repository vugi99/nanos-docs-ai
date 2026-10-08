# Running the Server & Reading Logs

This guide documents the execution commands, command-line arguments, and log files available to developers and AI coding agents when running and debugging the Nanos World server.

---

## 🚀 Starting the Server

### 1. Recommended: Using `nanos-middleware` (Primary for Agents & Tooling)
Always prefer starting and managing the server through the middleware runner. It provides deterministic lifecycle tracking, IPC daemon sessions, signal detection, and automatic watchdog timeouts:

```bash
# Start server in background with automatic tracking (offline mode recommended for local development):
python3 nanos-middleware/scripts/runner.py server start --offline

# Wait deterministically until the server is fully ready (replaces arbitrary sleeps):
python3 nanos-middleware/scripts/runner.py signals wait --server-ready --timeout 120
```

### 2. Standalone Server Execution (Without Middleware)
For manual headless server execution directly in a terminal:
```bash
./NanosWorldServer.sh
```
To run as a background process:
```bash
./NanosWorldServer.sh &
```
[verified 2026-08-15 · Nanos 1.151.2]

### 3. Performance Profiling Startup
To run the server with Tracy Profiling enabled for CPU/Memory performance diagnostics, execute:
```bash
./NanosWorldServerTracy
```
[verified 2026-08-15 · Nanos 1.151.2 — the `NanosWorldServerTracy` binary ships with the server root]

---

## ⚙️ Command-Line Arguments

The server executable accepts parameters to override settings defined in `Config.toml`:

| Parameter | Example | Description |
| :--- | :--- | :--- |
| `--map` | `./NanosWorldServer.sh --map "my-map-package"` | Overrides the default startup map package. [verified 2026-08-15 · Nanos 1.151.2 — startup line shows `Map: '<override>'`] |
| `--game_mode` | `./NanosWorldServer.sh --game_mode "core"` | Overrides the gamemode package to load. [inferred — not probeable here (no gamemode package installed); same CLI-override mechanism as `--map`/`--port`] |
| `--port` | `./NanosWorldServer.sh --port 7779` | Overrides default communication ports. [verified 2026-08-15 · Nanos 1.151.2 — startup line shows `Starting Server at Port: 7779`] |
| `--custom_settings` | `./NanosWorldServer.sh --custom_settings "dev_mode=true"` | Passes custom variable settings query (retrieved via `Server.GetCustomSettings()`). [verified 2026-08-15 · Nanos 1.151.2 — value lands in `Server.GetCustomSettings()`; `"true"` parses as a boolean] |

When using the middleware runner, pass extra CLI flags via `--extra-args` or dedicated flags:
```bash
python3 nanos-middleware/scripts/runner.py server start --port 7779 --custom-settings "dev_mode=true"
```

---

## 📋 Reading Logs

When debugging script errors, exceptions, or connection failures, refer to these sources:

### 1. Using Middleware (Recommended)
```bash
# Read recent server log output:
python3 nanos-middleware/scripts/runner.py logs --target server --lines 100

# Grep for specific patterns:
python3 nanos-middleware/scripts/runner.py logs --target server --grep "Error"
```

### 2. Direct Log Files
The server stdout is captured in:
* **`.logs/server_stdout.log`** (when managed by middleware)
* **`.logs/NanosWorldCore.log`** / **`NanosWorldCore.log`** (engine log)

Inspect directly via:
```bash
tail -n 100 .logs/NanosWorldCore.log
```
[verified 2026-08-15 · Nanos 1.151.2 — `.logs/NanosWorldCore.log` exists]

### 3. Determining the Current Nanos World Version
The server prints its version in the startup banner. You can inspect it via middleware:
```bash
python3 nanos-middleware/scripts/runner.py logs --target server --grep "Server Version"
```
The startup banner appears as:
```
Starting Server at Port: 7777. Server Version: 1.151.2. Unreal Version: 5.7.4. Map: 'default-blank-map'. Offline Mode.
```
Use the `Server Version` value (`1.151.2`) when recording engine-version provenance on verified behaviors (see [verified_engine_behaviors.md](verified_engine_behaviors.md)). It can also be queried programmatically in Lua via `Server.GetVersion()`. [verified 2026-08-15 · Nanos 1.151.2 — also obtainable programmatically via `Server.GetVersion()`]

---

## 🛑 Terminating the Server

**CRITICAL: You MUST always terminate the server when testing or verification is complete.** The server binds to port 7777 (default) and will block subsequent server starts if left running, causing port conflict errors.

### Option A: Using Middleware (Recommended)
Always use the middleware runner to stop the server gracefully, ensuring IPC locks and state are cleanly updated:
```bash
python3 nanos-middleware/scripts/runner.py server stop
```
If an untracked or stale process is occupying the port:
```bash
python3 nanos-middleware/scripts/runner.py server stop --force
```

> [!CAUTION]
> **Avoid `pkill -f NanosWorldServer` as a routine action.** Blindly killing processes bypasses graceful shutdown, leaves stale session tokens in `.logs/`, and risks terminating unrelated processes. Use `runner.py server stop` or graceful `SIGINT` instead.

### Option B: Graceful Signal (Standalone Execution)
For servers started outside the middleware, send `SIGINT` (Ctrl+C) to allow graceful shutdown:
```bash
kill -INT <server_pid>
```

### Verification
After terminating, verify the port is freed:
```bash
lsof -i :7777
```
If no output is returned, the port is successfully released. [verified 2026-08-15 · Nanos 1.151.2 — `kill -INT $(pgrep -f NanosWorldServer)` stops the server and the port is freed]
