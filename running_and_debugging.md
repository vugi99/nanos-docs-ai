# Running the Server & Reading Logs

This guide documents the execution commands, command-line arguments, and log files available to developers and AI coding agents when running and debugging the Nanos World server.

---

## 🚀 Starting the Server

### 1. Standard Startup Command
To start the headless server in the current terminal session, run:
```bash
./NanosWorldServer.sh
```

### 2. Starting in the Background (Recommended for AI Agents)
To start the server as an asynchronous background task so it doesn't block the terminal:
```bash
./NanosWorldServer.sh &
```
*When executing via AI agent tools (e.g. `run_command`), configure `WaitMsBeforeAsync` to `1000` to let the server spin up and return task tracking controls to the agent.*

### 3. Performance Profiling Startup
To run the server with Tracy Profiling enabled for CPU/Memory performance diagnostics, execute:
```bash
./NanosWorldServerTracy
```

---

## ⚙️ Command-Line Arguments

The server executable accepts parameters to override settings defined in `Config.toml`:

| Parameter | Example | Description |
| :--- | :--- | :--- |
| `--map` | `./NanosWorldServer.sh --map "my-map-package"` | Overrides the default startup map package. |
| `--game_mode` | `./NanosWorldServer.sh --game_mode "core"` | Overrides the gamemode package to load. |
| `--port` | `./NanosWorldServer.sh --port 7779` | Overrides default communication ports. |
| `--custom_settings` | `./NanosWorldServer.sh --custom_settings "dev_mode=true"` | Passes custom variable settings query. |

---

## 📋 Reading Logs

When debugging script errors, exceptions, or connection failures, refer to these local files:

### 1. Main Server Log File
The primary stdout log is mirrored in:
* **[NanosWorldCore.log](../../.logs/NanosWorldCore.log)**
* **Read instruction**: Check the last 100 lines using:
  ```bash
  tail -100 .logs/NanosWorldCore.log
  ```

### 2. Steam & Client Connection logs
To debug player networking connection issues, check:
* **[connection_log_7777.txt](../../logs/connection_log_7777.txt)**

### 3. Determining the current Nanos World version
The server prints its version in the startup banner. Start the server, then search the server log for `Server Version`:
```bash
./NanosWorldServer.sh &
# …or via the middleware:
python nanos-middleware/scripts/runner.py logs --target server --grep "Server Version"
```
The startup line looks like:
```
Starting Server at Port: 7777. Server Version: 1.151.2. Unreal Version: 5.7.4. Map: 'default-blank-map'. Offline Mode.
```
Use the `Server Version` value (`1.151.2`) when recording engine-version provenance on verified behaviors (see `[verified_engine_behaviors.md](verified_engine_behaviors.md)`).

---

## 🛑 Terminating the Server (MANDATORY for AI Agents)

**CRITICAL: You MUST always terminate the server after checking its output or logs.** The server binds to port 7777 (default) and will block any subsequent server starts if left running. This causes test failures and port conflict errors.

### When to terminate:
- Immediately after reading logs and confirming the server state
- After any test or verification is complete
- Before starting a new server instance

### Option A: Using pkill (Recommended)
```bash
pkill -f NanosWorldServer
```

### Option B: Send Ctrl-C to foreground process
```bash
kill -INT $(pgrep -f NanosWorldServer)
```

### Option C: Using task management system
1. Run `manage_task` with action `list` to identify the server task ID.
2. Call `manage_task` with action `kill` and the target `TaskId`.

### Verification
After terminating, verify the port is freed:
```bash
lsof -i :7777
```
If no output is returned, the port is successfully released.
