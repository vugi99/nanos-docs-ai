# Nanos World Configuration Files Guide

This guide documents the configuration files utilized by the Nanos World server, package systems, and custom asset packs. The template source files reside under the **[config-files/](official/config-files/)** directory.

---

## 🖥️ Server Configuration (`Config.toml`)

The server's root **[Config.toml](../../Config.toml)** controls networking, player constraints, server listing visibility, tickrates, and active packages. [verified 2026-08-15 · Nanos 1.151.2 — the live server loads exactly these sections]

### Key Sections:
* **`[discover]`**: Configures the server's public listing profile (name, port descriptions, TCP/UDP ports, query ports).
* **`[general]`**: Dictates server password credentials, auth tokens, player count ceilings, and banned account IDs.
* **`[game]`**: Loads active gamemodes, scripts, loading screens, and asset packs:
  - `game_mode = "core"`: Loads the primary gamemode package (only one active at a time). [inferred — not probeable here (no gamemode package installed); restatement of the official package guide]
  - `packages = [ "spawn", "hud", "inventory" ]`: Array list of active script packages. [verified 2026-08-15 · Nanos 1.151.2]
  - `assets = [ "DefaultAssetPack" ]`: Array list of active asset packs loaded into memory. [verified 2026-08-15 · Nanos 1.151.2 — an asset reference to a non-listed pack raises `Asset Pack 'X' not found!`]
* **`[optimization]`**: Controls network payload rates (`max_send_rate`) and logic ticks (`max_tick_rate = 30` Hz). [verified 2026-08-15 · Nanos 1.151.2 — `Server.GetTickRate()` returns 30]

---

## 📦 Package Configuration (`Package.toml`)

Every package (gamemodes, script modules, maps) requires a **`Package.toml`** file in its root directory to define its metadata, type parameters, and requirements.

### 1. The Global Meta Section (`[meta]`)
Every package config share this header metadata block:
```toml
[meta]
title = "Hellow World Package"
author = "Development Team"
version = "0.1.0"
```

### 2. Package Type Subsections
Depending on the type of package, specific settings apply:

#### A. Script Packages (`[script]`)
Normal modular script package configurations: [verified 2026-08-15 · Nanos 1.151.2 — schema matches live `Package.toml` files]
* `auto_cleanup = true`: Automatically destroys all entities (props, triggers) spawned by the package when it unloads. [verified 2026-08-15 · Nanos 1.151.2 — `package reload <pkg>` destroyed the package's spawned Trigger and a fresh one was created, count stayed 1]
* `packages_requirements = [ "hello-world" ]`: Lists other packages that must load before this one.
* `assets_requirements = [ "DefaultAssetPack" ]`: Lists asset packs required by this package's visuals.

#### B. Gamemode Packages (`[game_mode]`)
Special single-instance packages defining global loop parameters:
* `compatible_maps = [ "default-blank-map" ]`: Suggests compatible maps for the server panel.
* **`[custom_settings]`**: Mounts custom settings accessible via `Server.GetCustomSettings()`: [verified 2026-08-15 · Nanos 1.151.2 — values set via the `--custom_settings` CLI flag land in `GetCustomSettings()` (`"true"` parses to boolean)]
  ```toml
  [custom_settings]
  dev_mode = { label = "Developer Mode", type = "boolean", default = false }
  ```

#### C. Map Packages (`[map]`)
Specific setups linking map assets and custom spawn tables:
* `map_asset = "DefaultAssetPack::MyAwesomeMap"`: Direct path mapping the Unreal level mesh.
* **`[custom_data]`**: Static properties loaded on map startup:
  ```toml
  [custom_data]
  safe_zone_radius = 5000
  ```

---

## 🎨 Asset Pack Configuration (`Assets.toml`)

To load custom Unreal Engine content (textures, meshes, sounds, and animations), asset packs require an **`Assets.toml`** file in their root folder under the server's `Assets/` directory. [inferred — no asset pack is installed on the audit server (`Assets/` is empty); schema is a restatement of the official `config-files/` templates]

### Key Sections:
* **`[unreal]`**: Mounts folders matching compiles compiled in Unreal:
  ```toml
  [unreal]
  unreal_folders = [ "MyAssetPack" ]
  unreal_version = "5.7.0"
  ```
* **`[assets]`**: Binds compiled Unreal asset path paths to local namespaced keys:
  - **`[assets.maps]`**: maps list.
  - **`[assets.static_meshes]`**: 3D props list (e.g. `SM_Rock = "MyAssetPack/Props/SM_Rock"`).
  - **`[assets.sounds]`**: Audio cues list (e.g. `A_Rifle_Fire = "MyAssetPack/Sounds/A_Rifle_Fire"`).
  - **`[assets.skeletal_meshes]`**: Skeletal meshes list (used for characters/clothing modifications).

### Programmatic Access (Lua)
Once mounted, asset pack elements are accessed in scripts using double-colons:
```lua
-- Spawning a prop using custom asset
local rock = Prop(Vector(0, 0, 0), Rotator(0, 0, 0), "MyAssetPack::SM_Rock")
```

---

## 📦 Nanos Default Asset Pack (`DefaultAssetPack.toml`)

Nanos World comes pre-bundled with a comprehensive library of built-in assets. The configuration file **[DefaultAssetPack.toml](official/config-files/DefaultAssetPack.toml)** registers these pre-installed resources. [inferred — the pack is not installed/loaded on the audit server; referenced in the official `config-files/` templates and by the official docs' lowercase `nanos-world::` asset namespace]

### 🌟 Key Benefit: Zero Client Downloads
Because these assets are already part of the base Nanos client:
* **Instant Join**: Players do not have to wait to download gigabytes of meshes or audio files when joining your server.
* **Server Optimization**: Significantly reduces network bandwidth, RAM consumption, and server storage requirements.

### ⚙️ Registry Categories
* **`[assets.maps]`**: Built-in testing maps (e.g. `BlankMap`, `OceanMap`).
* **`[assets.static_meshes]`**: Hundreds of prop models (e.g. basic shapes like `SM_Cube`, domestic furniture, food items, weapon accessories, tools, and signs).
* **`[assets.sounds]`**: Audio feedback cues, weapon gunshots, logic triggers, and warnings.
* **`[assets.particles]`**: Built-in FX particles like explosions, sparks, and water bubbles.

