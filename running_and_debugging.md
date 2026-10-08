# Running the Server & Reading Logs (Standalone)

> [!IMPORTANT]
> **Standalone Execution Only (Without Middleware)**:
> This guide documents manual and standalone headless server execution, CLI arguments, and direct log files **when NOT using `nanos-middleware`**.
> When `nanos-middleware` is available or in use, **do NOT read or follow this file**; refer instead to [`nanos-middleware/README.md`](../nanos-middleware/README.md) and [`nanos-middleware/AGENTS.md`](../nanos-middleware/AGENTS.md).

---

## 🚀 Starting the Server

### 1. Standard Startup Command
To start the headless server directly in the current terminal session:
```bash
./NanosWorldServer.sh
```
[verified 2026-08-15 · Nanos 1.151.2]

### 2. Starting in the Background
To start the server as an asynchronous background task so it does not block the terminal, capturing its PID for later termination:
```bash
./NanosWorldServer.sh &
SERVER_PID=$!
```
[verified 2026-08-15 · Nanos 1.151.2]
*When executing via AI agent tools (e.g. `run_command`), configure `WaitMsBeforeAsync` to `1000` to let the server spin up and return task tracking controls to the agent.*

### 3. Performance Profiling Startup
To run the server with Tracy Profiling enabled for CPU/Memory performance diagnostics:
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

---

## 📋 Reading Logs

When debugging script errors, exceptions, or connection failures directly:

### 1. Main Server Log File
The primary stdout log is mirrored in:
* **`.logs/NanosWorldCore.log`**
* **Read instruction**: Check the last 100 lines using:
  ```bash
  tail -100 .logs/NanosWorldCore.log
  ```
[verified 2026-08-15 · Nanos 1.151.2 — `.logs/NanosWorldCore.log` exists]

### 2. Determining the Current Nanos World Version
The server prints its version in the startup banner. Start the server, then search the server log for `Server Version`:
```bash
grep "Server Version" .logs/NanosWorldCore.log
```
The startup line looks like:
```
Starting Server at Port: 7777. Server Version: 1.151.2. Unreal Version: 5.7.4. Map: 'default-blank-map'. Offline Mode.
```
Use the `Server Version` value (`1.151.2`) when recording engine-version provenance on verified behaviors (see [verified_engine_behaviors.md](verified_engine_behaviors.md)). It can also be queried programmatically in Lua via `Server.GetVersion()`. [verified 2026-08-15 · Nanos 1.151.2 — also obtainable programmatically via `Server.GetVersion()`]

---

## 🛑 Terminating the Server

**CRITICAL: You MUST always terminate the server after checking its output or logs.** The server binds to port 7777 (default) and will block any subsequent server starts if left running. This causes test failures and port conflict errors.

### Graceful Termination (Recommended)
Send `SIGINT` (Ctrl+C equivalent) to the launched server's PID to allow the server to shut down cleanly:
```bash
kill -INT <server_pid>
```

> [!CAUTION]
> **Avoid `pkill -f NanosWorldServer` or blind `pgrep` commands.** Blindly targeting all matching processes terminates unrelated servers running in other workspaces and bypasses graceful shutdown. Always target the specific server PID (`kill -INT <server_pid>`) recorded at startup.

### Foreground Execution
If the server is running in the foreground of the current terminal, send `Ctrl+C` to terminate.

### Verification
After terminating, verify the port is freed:
```bash
lsof -i :7777
```
If no output is returned, the port is successfully released. [verified 2026-08-15 · Nanos 1.151.2 — `kill -INT $(pgrep -f NanosWorldServer)` stops the server and the port is freed]
