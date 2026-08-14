# File Access & Package Downloads (Nanos World)

Reference for AI agents and developers: what the game downloads to clients, what the `File` class can read/write, how to enumerate and load package Lua files, and when `--enable_unsafe_libs` may be used.

> Applies to the **server and clients** of Nanos World. Read this document before designing any feature that reads, writes, lists, or transfers files between server and client.

---

## 1. Key Rules for Agents (TL;DR)

1. **Clients only receive** a package's `Package.toml`, its `Map.toml` (map packages only), the `.lua` files under its `Client/` and `Shared/` folders (including subfolders), and its **WebUI resources** (`.html`, `.css`, `.js` and some image formats, typically under `Client/Ui/`). **Nothing else** from a package reaches the client — no `Server/` files, no root-level files (e.g. `Collider.toml`, README, `.json` configs), no other extensions.
2. **Lua files are encrypted.** They cannot be read, listed, or written with `File` methods on the client (`.lua` is also outside the `File` extension whitelist — see §3).
3. **To enumerate another package's Lua files, use the per-environment `Package.GetFiles`** — never `File.GetFiles` (see §4).
4. **To load another package's Lua file, use `Package.LoadFile` / `Package.Require`** with the `<package-name>/...` searcher (relative to `Packages/`).
5. **`File` access is sandboxed and whitelisted** (§3). The extension whitelist applies identically to reads and writes.
6. **`--enable_unsafe_libs` (server-side flag)** unlocks `io.*` and unsafe `os.*` functions — use **only** when the user explicitly asks or when it is impossible otherwise; inform the user and exhaust all better solutions first (§5).

---

## 2. What the Game Downloads to Clients

When a client connects, the game downloads the following for **each loaded package**:

| Item | All package types | Map packages |
|------|:---:|:---:|
| `Package.toml` (package configuration) | ✅ | ✅ |
| `Map.toml` (map configuration) | ❌ | ✅ |
| `.lua` files under `Client/` (all subfolders) | ✅ | ✅ (if present) |
| `.lua` files under `Shared/` (all subfolders) | ✅ | ✅ (if present) |
| WebUI resources (`.html`, `.css`, `.js`, and image formats such as `.png`/`.jpg`/`.webp`, typically under `Client/Ui/`) | ✅ | ✅ (if present) |

**Nothing else** from the package is downloaded to clients:

- ❌ `Server/` folder contents (server-only code never leaves the server).
- ❌ Root-level files: `Collider.toml`, `README`, `.json`/`.toml` configs at the package root, license files, etc.
- ❌ Any other file type under `Client/`/`Shared/` outside the two categories above.

> **Engine note** (official docs, `core-concepts/packages/packages-guide.mdx`): "Only **Client** and **Shared** folders will be sent and loaded by the clients when they connect." Within those folders, the engine downloads the Lua scripts and the WebUI resources; everything else is not available on the client.

### Consequences for script design

- A **configuration file that must be readable on every side** (server and clients) must live inside `Client/` or `Shared/` — and in practice should be a `.lua` file returning a table (e.g. a `Shared/Collider.lua` manifest), loadable via the package searchers.
- A file at the **package root** (e.g. `Collider.toml`) is only visible to the server's `File` class; clients never receive it.
- **WebUI files are served to the client's WebUI browser (CEF), not to Lua scripts.** `.html`, `.css` and `.js` are NOT in the `File` extension whitelist (§3.1), so Lua cannot read them even though they were downloaded. Whitelisted image formats (`.png`, `.jpg`, `.jpeg`, `.webp`) can additionally be read by Lua on the client via the `File` class (read-only, from the package cache).
- Asset packs (`Assets/`) are a **separate distribution mechanism** (asset packs, not package folders); see `official/docs/docs/assets-modding/` — they do not change the package download rules above.

---

## 3. The `File` Class: What Can Be Read / Written

Full API: `official/api/Classes/File.json` — scripting reference page: `official/docs/docs/scripting-reference/classes/file.mdx`.

### 3.1 Extension whitelist (applies to reads AND writes)

Only the following extensions can be accessed at all — trying to open any other extension throws an error:

```
.txt .dat .json .toml .xml .csv .log .png .jpg .jpeg .webp .webm .mp3 .wav .ogg .mp4
```

- `.lua` is **not** in the whitelist → `File` cannot read or write Lua files on either side.
- Use the `File` class for everything (never `io.*` unless §5 applies). All files are opened in binary mode. Always call `file:Close()` explicitly.

### 3.2 Access scope per side

| Side | Read | Write | Default directory |
|------|------|-------|-------------------|
| **Server** | Any file inside the server folder (where the executable lives), including `Packages/` | Same as read | Server executable folder |
| **Client** | Any file inside the client's cached `Packages/` folder (e.g. `../my-package/Client/MyFile.json` — read-only) | **Only** inside `Packages/.transient/` | Client's cached `Packages/.transient/` folder |

- **Server exception**: `Config.toml` (the server configuration file) **cannot** be read or written via the `File` class.
- Client paths in the `File` constructor are relative to `Packages/.transient/`; write access is permitted **only** inside `.transient/` itself.
- The extension whitelist is enforced on both sides and for both reads and writes.

### 3.3 Examples

```lua
-- Server: read a JSON file from a package (whitelisted extension)
local f = File("Packages/my-package/Server/data.json", false, false)
if f:IsGood() then
    local content = f:Read()
    f:Close()
end

-- Client: read a whitelisted file shipped inside a package (read-only)
local f = File("../my-package/Client/data.json", false, false)

-- Client: write a report (only inside .transient/)
local f = File("Collider/reports/report_1.json", true, false)
f:Write(JSON.stringify({ passes = 1 }))
f:Flush()
f:Close()
```

---

## 4. Enumerating & Loading Lua Files (per-environment `Package.GetFiles`)

### 4.1 Why `File.GetFiles` is unusable for Lua files

- Lua files are **encrypted**; they are not plain text on disk and cannot be listed or read through `File` methods on the client.
- `.lua` is outside the `File` extension whitelist (§3.1) → `File.GetFiles`/`File.Read` on a `.lua` path throws.
- `File.GetFiles` on the client only sees the `.transient/` folder anyway.

### 4.2 The per-environment technique (works on BOTH sides)

Each package has its own Lua environment, whose `Package` table refers to **that package**. Calling `Package.GetFiles` from the target package's environment therefore enumerates files **from that package's root** — for any loaded package, on the server and on the client.

```lua
-- Resolve the target package's environment (scan the registry environments)
local function GetPackageEnvironment(package_name)
    local reg = debug.getregistry()
    for env, _ in pairs(reg.environments) do
        if env.Package.GetName() == package_name then
            return env
        end
    end
end

-- Enumerate a loaded package's .lua files under a folder (recursive)
local function GetPackageLuaFiles(package_name, dir)
    local pkg_env = GetPackageEnvironment(package_name)
    if not pkg_env then return {} end          -- package not loaded
    return pkg_env.Package.GetFiles(dir, ".lua") or {}
end
```

Rules:

- `pkg_env.Package.GetFiles(path_filter, extension_filter)` resolves relative to the target package's root; returns names relative to `path_filter`; filter with `".lua"`.
- The target package **must be loaded** for its environment to exist in `debug.getregistry().environments`. A missing environment → return `{}`.
- Sort results for deterministic ordering; deduplicate when aggregating multiple patterns.
- This is the only reliable way to enumerate Lua test/source files on the client.

### 4.3 Loading a package's Lua file (server or client)

Use `Package.LoadFile` / `Package.Require` — they support the same searchers, the last one being **relative to `Packages/`**:

```lua
-- Load a file from ANY loaded/downloaded package (client or server)
local func = Package.LoadFile("my-package/Shared/Collider.lua")  -- nil + err if missing
local ok, data = pcall(func)                                     -- run it (external code)
```

- Clients can only load files that were downloaded to them (§2): `Client/` and `Shared/` `.lua` files of each package.
- `Package.LoadFile` returns `nil, error` when the file does not exist → use it as the existence probe.

---

## 5. `--enable_unsafe_libs` (server-side only)

The server command-line flag `--enable_unsafe_libs` unlocks the following **on the server side only**:

```
os.execute  os.rename  os.remove  os.exit  os.getenv  os.tmpname  os.setlocale
dofile  loadfile
all io.* functions (io.open, io.read, io.write, io.popen, ...)
```

> Official reference: `core-concepts/server-manual/server-configuration.mdx` (flag row). Blog changelog: `official/docs/blog/2023-09-06-august.mdx`.

### Agent policy for using it

1. **Prefer everything else first.** Before considering `io.*`, exhaust in order:
   - the `File` class (whitelisted extensions, §3);
   - `Package.LoadFile` / `Package.Require` searchers and the per-environment `Package.GetFiles` (§4);
   - engine APIs (`JSON`, `TOML`, `Database`, remote events, `HTTP`, ...).
2. **Ask the user / inform the user.** Only use `--enable_unsafe_libs` when:
   - the user **explicitly** asks for it, **or**
   - it is genuinely impossible without it (e.g. reading a file extension outside the whitelist, or a non-package path on the server), and you **inform the user** that you are relying on it and why.
3. **Exception**: if the package being modified **already relies on unsafe libs** (e.g. its own code already uses `io.open`), you may continue using them within that package.
4. `--enable_unsafe_libs` is **server-side only** — it does not unlock anything on clients. Client-side file work must always go through `File` (`.transient/` writes) or package APIs.

---

## 6. Decision Reference for Agents

| Need | Use | Constraints |
|------|-----|-------------|
| Read/write a file (server) | `File` class | Whitelisted extension; inside server folder; not `Config.toml` |
| Write a file (client) | `File` class | Whitelisted extension; inside `Packages/.transient/` |
| Read a shipped package file (client) | `File` class | Whitelisted extension; read-only; `../<pkg>/Client|Shared/...` |
| Serve a UI to the client | WebUI (`Client/Ui/`) | `.html`/`.css`/`.js` downloaded but NOT `File`-readable; images readable if whitelisted |
| Enumerate a package's Lua files (either side) | `pkg_env.Package.GetFiles(dir, ".lua")` | Target package must be loaded |
| Load a package's Lua file (either side) | `Package.LoadFile("<pkg>/<path>.lua")` | File must be downloaded on the client (`Client/`/`Shared/`) |
| Access non-whitelisted extensions / raw filesystem (server) | `--enable_unsafe_libs` (`io.*`) | §5 policy; server only; user informed |

---

## 7. Source References (in this repo)

- File class API: `official/api/Classes/File.json`
- File scripting page (whitelist + sandboxing): `official/docs/docs/scripting-reference/classes/file.mdx`
- Package API (searchers, `GetFiles`, `LoadFile`): `official/api/StaticClasses/Package.json`
- Packages guide (what clients receive): `official/docs/docs/core-concepts/packages/packages-guide.mdx`
- `--enable_unsafe_libs`: `official/docs/docs/core-concepts/server-manual/server-configuration.mdx`
- Client read expansion / transient write rule: `official/docs/blog/2023-12-20-november.mdx`
- File extension whitelist introduction: `official/docs/blog/2026-07-08-june.mdx`
- WebUI/CEF bridge (how `Client/Ui/` resources reach the browser): `architecture/client_server_communication.md`
