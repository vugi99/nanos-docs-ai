# Project Context & Execution Model

Understanding the execution boundaries in Nanos World is critical. The architecture separates the headless server logic from the graphical clients running Unreal Engine.

---

## 🖥️ Headless Server Context
The server runs as a dedicated CLI process (`NanosWorldServer.exe` on Windows or `NanosWorldServer.sh` on Linux) in a headless environment:
- **No graphical engine**: The server does not load Unreal Engine assets, maps, 3D meshes, textures, or skeletal structures.
- **Pure logic execution**: The server runs a standard Lua virtual machine. Its main responsibilities are:
  - Database persistence (ORM interaction).
  - State management (e.g. coordinates, inventory databases, accounts).
  - Role, permission, and economy validations.
  - Spawning entities (Actors, Pawns, Vehicles) and assigning network ownership.
  - Dictating game rules and coordinates.
- **Resource constraints**: Network tick rate is configured in `Config.toml` (default `30Hz`). CPU utilization is minimized by keeping it free of spatial query overload or visual calculations. [verified 2026-08-15 · Nanos 1.151.2 — `Server.GetTickRate()` returns 30 with the default config]

---

## 🎮 Client Context
Clients execute inside the full Unreal Engine 5 game client:
- **Graphical rendering**: Load and render 3D meshes, assets, textures, animations, particles, sound cues, and materials.
- **User Interface**: Render HUD elements, menus, canvas overlays, and embedded HTML/CSS/JS via **WebUI** panels (using Chromium Embedded Framework).
- **Physical interactions**: Perform local physics predictions, capture player keystrokes/inputs, and trigger client-side scripting logic.
- **VOIP playback**: Render spatialized voice chat (3D VOIP).

### Local Player Lifecycle (first join vs. package reload)
[verified 2026-08-15 · Nanos 1.151.2]

- On a client's **first join**, `Client.GetLocalPlayer()` is `nil` while `Client/Index.lua` loads. It only becomes valid after `Client.Subscribe("SpawnLocalPlayer", ...)` fires.
- On **package reload** (`package reload all`), the local player is already spawned, so `Client.GetLocalPlayer()` is valid at script load time.

```lua title="my-package/Client/Index.lua" showLineNumbers
-- Safe on both first join and package reload:
local function on_player_ready(player)
    -- Only now is Client.GetLocalPlayer() guaranteed valid on a first join.
end

if Client.GetLocalPlayer() then
    on_player_ready(Client.GetLocalPlayer())  -- package reload: already valid
else
    Client.Subscribe("SpawnLocalPlayer", on_player_ready)  -- first join: wait for spawn
end
```

### Client Packages Are Not Auto-Updated
[verified 2026-08-15 · Nanos 1.151.2]

A connected client keeps a cached copy of each package's Lua files. Editing `.lua` files on disk does **not** push changes to clients. Run `package reload all` (via server console or `runner.py exec "package reload all"`) to re-download and reload changed packages on connected clients.

---

## ⚡ Client-Server Boundary (Remote Events)

Because the server is headless, state synchronization, interface control, and client validation occur via **Nanos Remote Events**.

For in-depth remote event signatures, payload handling, and WebUI bridge patterns, see [architecture/client_server_communication.md](architecture/client_server_communication.md).

```mermaid
sequenceDiagram
    participant Client as UE Client (Client.lua)
    participant WebUI as WebUI (HTML/JS)
    participant Server as Headless Server (Server.lua)
    participant DB as SQLite / MySQL Database

    Client->>WebUI: 1. Trigger UI Opening
    WebUI->>Client: 2. Input Submitted (JS callback)
    Client->>Server: 3. Events.CallRemote("DepositCash", Reliability.Reliable, 500)
    Note over Server: 4. Server receives Player + Event Args
    Server->>DB: 5. Verify and update character account balance
    DB-->>Server: 6. Success
    Server->>Client: 7. Events.CallRemote("UpdateUIBalance", player, Reliability.Reliable, 1000)
    Client->>WebUI: 8. Update HTML display
```

### Remote Event Guidelines
1. **Never trust the client**: The client sends input requests (e.g. `"I want to buy item X"`). The server must validate authority, proximity, and requirements before executing state changes.
2. **Authority-first execution**: The server controls authoritative state. The client only displays representations of that state.
3. **Use reliability rules**: Important actions (e.g. purchasing items, updating characters) must use `Reliability.Reliable` network events. Trivial visual effects (e.g. particles, temporary sync values) can use `Reliability.Unreliable`. [verified 2026-08-15 · Nanos 1.151.2 — both enum values accepted; `Reliable` is the default]
4. **Defer Client Remote Calls**: Never call `Events.CallRemote(...)` directly at package load time (`Package.Subscribe("Load", ...)`). Always defer until `SpawnLocalPlayer` fires or `Client.GetLocalPlayer():IsValid()` is true to avoid `Player not found for Remote Event` server errors. [verified 2026-08-15 · Nanos 1.151.2 — a `CallRemote` at client-script load reproduced the exact server error `Player not found for Remote Event '<EventName>'. Maybe it was called too early by the Client?`; the call itself does not raise client-side, it is dropped]

---

## 📦 Package Execution & Loading Order

When a package is loaded, the Lua files loading order is:
`Shared/Index.lua` --> `[Side]/Index.lua` (`Server/Index.lua` on the server or `Client/Index.lua` on the client). [verified 2026-08-15 · Nanos 1.151.2 — probe package logging load order on both sides]

These `Index.lua` files are loaded automatically by the engine upon package initialization. There is **no need** to call `Package.Require` to load one `Index.lua` from another. [verified 2026-08-15 · Nanos 1.151.2]
