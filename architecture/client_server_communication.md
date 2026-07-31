# Client-Server Communication Specification

This document details the network boundary separating the headless server from the UE clients, utilizing Nanos World Remote Events and WebUI frameworks.

---

## 🛰️ Nanos Remote Events API

Nanos World provides a built-in remote event bus for executing Lua scripts across the network boundary.

### 1. Client to Server (Client ➔ Server)
Clients send requests to the server. 

```lua
-- Client-side invocation:
Events.CallRemote("RequestVehicleSpawn", Reliability.Reliable, "sedan_01")
```

When receiving this event, the server **implicitly** receives the sending `Player` object as the first parameter:

```lua
-- Server-side subscription:
Events.SubscribeRemote("RequestVehicleSpawn", function(player, vehicle_model)
    -- 'player' is the Player object of the sender
    -- Validate proximity to spawn point and player licensing here
    SpawnVehicleForPlayer(player, vehicle_model)
end)
```

### 2. Server to Client (Server ➔ Client)
The server can target specific players or broadcast to multiple players.

```lua
-- Server sending to a single client:
Events.CallRemote("NotifyPlayer", player, Reliability.Reliable, "Your transaction was successful!", "success")

-- Server sending to all clients:
Events.BroadcastRemote("GlobalAnnouncement", Reliability.Unreliable, "The server will restart in 5 minutes.")

-- Server sending to a specific dimension:
Events.BroadcastRemoteDimension("DimensionNotification", dimension_id, Reliability.Reliable, "Entering safe zone.")
```

---

## 🌐 WebUI (Chromium HTML/JS Bridge)

Unreal Engine clients display custom menus (inventories, bank UIs, garages, character creator) using embedded CEF (Chromium) panels.

### Client-UI Interface Pipeline

```text
+-----------------------+                    +--------------------+
|  Unreal Game Client   |                    | WebUI Browser (CEF)|
|      Client.lua       |                    |  index.html / .js  |
|                       |                    |                    |
|  Calls JS event:      | -- my_ui:CallEvent |  Listens via:      |
|  "UpdateCash"         |    ("UpdateCash")  |  Events.Subscribe  |
|                       |                    |                    |
|  Subscribes to JS:    | <--- Events.Call - |  Triggers Lua:     |
|  "RequestATMDeposit"  |      ("ReqDeposit")|  Events.Call       |
+-----------------------+                    +--------------------+
```

### 1. Spawning a UI
WebUI is spawned locally on the client and is completely hidden from the server.
```lua
-- Client/Index.lua
local atm_ui = WebUI("ATM Menu", "file:///Client/ui/atm.html")
atm_ui:SetVisible(false) -- Keep hidden until player interacts with ATM
```

### 2. Passing Data to WebUI (Lua ➔ JS)
```lua
-- Client/Index.lua
atm_ui:CallEvent("RenderAccounts", {
    { AccountNum = "12345", Balance = 500 },
    { AccountNum = "67890", Balance = 12500 }
})
```

```javascript
// Client/ui/atm.js
Events.Subscribe("RenderAccounts", function(accounts) {
    accounts.forEach(acc => {
        createAccountRow(acc.AccountNum, acc.Balance);
    });
});
```

### 3. Sending Data back to Lua (JS ➔ Lua)
```javascript
// Client/ui/atm.js
function onDepositSubmit(amount) {
    // Send event back to client Lua script
    Events.Call("ATMDepositRequest", amount);
}
```

```lua
-- Client/Index.lua
atm_ui:Subscribe("ATMDepositRequest", function(amount)
    -- Forward the request across the network to the headless server
    Events.CallRemote("ATMServerDeposit", Reliability.Reliable, amount)
end)
```

---

## ⏱️ Client Initialization Lifecycle & Avoiding Premature Remote Events

### The Premature Remote Event Pitfall
During package load (`Package.Subscribe("Load", ...)` or top-level `Client/Index.lua` execution), the client package script executes while the client is still connecting to the server. At this stage:
1. The Lua environment on the client is loaded.
2. The local player entity (`Client.GetLocalPlayer()`) has **NOT** spawned or synced with the server yet.
3. The server does not yet recognize the connecting client's socket as a valid `Player` entity.

Calling `Events.CallRemote(...)` at package load time will fail on the server with:
> `ERROR: Player not found for Remote Event '<EventName>'. Maybe it was called too early by the Client?`

### Standard Solution: Defer Remote Calls Until Player Spawn
Always delay initial remote calls until `SpawnLocalPlayer` has fired. To handle mid-game package reloads (where `Client.GetLocalPlayer()` is already valid), use the following pattern:

```lua
---Initializes client logic that requires remote server communication
local function StartClientLogic()
    -- Safe to trigger remote calls now
    Events.CallRemote("RequestInitialData", Reliability.Reliable)
end

-- Defer execution until local player entity is fully spawned and synchronized
if Client.GetLocalPlayer() and Client.GetLocalPlayer():IsValid() then
    -- Hot-reload scenario: Local player is already valid
    StartClientLogic()
else
    -- Connection scenario: Wait for player entity to spawn
    Client.Subscribe("SpawnLocalPlayer", function(local_player)
        StartClientLogic()
    end)
end
```

### 🚪 Recommended Architecture: Server-Driven Initialization Gate

For complex gamemodes and packages, a cleaner architectural solution is to implement a **Server-Driven Initialization Gate**. This avoids needing `SpawnLocalPlayer` checks scattered throughout client code and ensures all entities and server configuration values are fully initialized before client Lua scripts load.

1. **Server-Side (`Server/Index.lua`)**:
   Listen to `Player.Subscribe("Spawn", ...)` and dispatch a reliable remote event (`"PackageName:ClientReady"`) containing server configuration data (e.g. map settings, team assignments, inventory state).

2. **Client-Side (`Client/Index.lua`)**:
   Keep client entry point minimal. Wait for `"PackageName:ClientReady"` remote event before loading client sub-modules (`Package.Require`), initializing WebUI, or firing remote events.

```lua
-- Server/Index.lua
Player.Subscribe("Spawn", function(player)
    -- Server confirms player entity is spawned and network state is ready
    local initial_config = { map_name = "Desert", max_players = 32 }
    Events.CallRemote("MyGamemode:ClientReady", player, Reliability.Reliable, initial_config)
end)
```

```lua
-- Client/Index.lua
Events.SubscribeRemote("MyGamemode:ClientReady", function(config)
    -- Initialization gate unlocked: safe to load all client sub-modules & remote callers
    Package.Require("Client/HUD.lua")
    Package.Require("Client/Controllers.lua")
end)
```
