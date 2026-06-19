# Running the Server & Reading Logs

This guide documents the execution commands, command-line arguments, and log files available to developers and AI coding agents when running and debugging the Nanos World server.

---

## 🚀 Starting the Server

### 1. Standard Startup Command
To start the headless server in the current terminal session, run:
```powershell
.\NanosWorldServer.exe
```

### 2. Starting in the Background (Recommended for AI Agents)
To start the server as an asynchronous background task so it doesn't block the terminal:
```powershell
Start-Process -FilePath ".\NanosWorldServer.exe" -NoNewWindow
```
*When executing via AI agent tools (e.g. `run_command`), configure `WaitMsBeforeAsync` to `1000` to let the server spin up and return task tracking controls to the agent.*

### 3. Performance Profiling Startup
To run the server with Tracy Profiling enabled for CPU/Memory performance diagnostics, execute:
```powershell
.\NanosWorldServerTracy.exe
```

---

## ⚙️ Command-Line Arguments

The server executable accepts parameters to override settings defined in `Config.toml`:

| Parameter | Example | Description |
| :--- | :--- | :--- |
| `--map` | `.\NanosWorldServer.exe --map "my-map-package"` | Overrides the default startup map package. |
| `--game_mode` | `.\NanosWorldServer.exe --game_mode "core"` | Overrides the gamemode package to load. |
| `--port` | `.\NanosWorldServer.exe --port 7779` | Overrides default communication ports. |
| `--custom_settings` | `.\NanosWorldServer.exe --custom_settings "dev_mode=true"` | Passes custom variable settings query. |

---

## 📋 Reading Logs

When debugging script errors, exceptions, or connection failures, refer to these local files:

### 1. Main Server Log File
The primary stdout log is mirrored in:
* **[NanosWorldCore.log](../../.logs/NanosWorldCore.log)**
* **Read instruction**: Check the last 100 lines using:
  ```powershell
  Get-Content -Path ".logs/NanosWorldCore.log" -Tail 100
  ```

### 2. Steam & Client Connection logs
To debug player networking connection issues, check:
* **[connection_log_7777.txt](../../logs/connection_log_7777.txt)**
