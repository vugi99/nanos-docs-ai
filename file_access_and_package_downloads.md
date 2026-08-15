# File Access & Package Downloads (Nanos World)

Reference for AI agents and developers: what the game downloads to clients, what the `File` class can read/write, how to enumerate and load package Lua files, and when `--enable_unsafe_libs` may be used.

> Applies to the **server and clients** of Nanos World. Read this document before designing any feature that reads, writes, lists, or transfers files between server and client.

---

## 1. Key Rules for Agents (TL;DR)

1. **Clients only receive** a package's `Package.toml`, its `Map.toml` (map packages only), the `.lua` files under its `Client/` and `Shared/` folders (including subfolders), and its **WebUI resources** (`.html`, `.css`, `.js` and some image formats, typically under `Client/Ui/`). **Nothing else** from a package reaches the client — no `Server/` files, no root-level files (e.g. `Collider.toml`, README, `.json` configs), no other extensions.
2. **Lua files are encrypted.** They cannot be read, listed, or written with `File` methods on the client (`.lua` is also outside the `File` extension whitelist — see §3).
3. **`Package.GetFiles` enumerates only the CURRENT package's files** (it resolves against the calling package, not any target environment). On the **server**, use `File.GetFiles("Packages/<pkg>/...", ".lua", -1)` to enumerate ANY package's Lua files; on the **client**, cross-package enumeration works via `File.GetFiles("../<pkg>/<dir>", ".lua", -1)` (file NAMES only — reading is blocked) and each path can then be loaded with `Package.LoadFile` — no server-sent file list required (§4). [verified 2026-08-15 · Nanos 1.151.2]
4. **To load another package's Lua file, use `Package.LoadFile` / `Package.Require`** with the `<package-name>/...` searcher (relative to `Packages/`).
5. **`File` access is sandboxed and whitelisted** (§3). The extension whitelist applies identically to reads and writes.
6. **`--enable_unsafe_libs` (server-side flag)** unlocks `io.*` and unsafe `os.*` functions — use **only** when the user explicitly asks or when it is impossible otherwise; inform the user and exhaust all better solutions first (§5).

---

## 2. What the Game Downloads to Clients

When a client connects, the game downloads the following for **each loaded package**:

| Item | All package types | Map packages |
|------|:---:|:---:|
| `Package.toml` (package configuration) | ✅ | ✅ |
| `Map.toml` (map configuration) | ❌ | ✅ (see note below) |
| `.lua` files under `Client/` (all subfolders) | ✅ | ✅ (if present) |
| `.lua` files under `Shared/` (all subfolders) | ✅ | ✅ (if present) |
| WebUI resources (`.html`, `.css`, `.js`, and image formats such as `.png`/`.jpg`/`.webp`, typically under `Client/Ui/`) | ✅ | ✅ (if present) |

> [!NOTE]
> `Map.toml` row: no map package in the audit server ships a `Map.toml` (the built-in `default-blank-map` downloads only `Package.toml`), so this row could not be confirmed at disk level this session; it is a restatement of the official package guide. [inferred]

**Nothing else** from the package is downloaded to clients:

- ❌ `Server/` folder contents (server-only code never leaves the server).
- ❌ Root-level files: `Collider.toml`, `README`, `.json`/`.toml` configs at the package root, license files, etc.
- ❌ Any other file type under `Client/`/`Shared/` outside the two categories above.

> **Engine note** (official docs, `core-concepts/packages/packages-guide.mdx`): "Only **Client** and **Shared** folders will be sent and loaded by the clients when they connect." Within those folders, the engine downloads the Lua scripts and the WebUI resources; everything else is not available on the client.

> [!IMPORTANT]
> **Clients cache downloaded packages and are not auto-updated.** After a client has connected, editing a package's `.lua` files on the server disk does **not** push changes to that client. Run `package reload all` (server console) to re-download and reload the changed packages on the client — and run it again AFTER deleting/renaming package files, so the server re-scans its `Packages/` folders and connected clients drop the stale copies (verified live 2026-08-15: a deleted fixture kept running on a connected client until a reload after the deletion). [verified 2026-08-15 · Nanos 1.151.2]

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

[verified 2026-08-15 · Nanos 1.151.2] — source: `official/docs/docs/scripting-reference/classes/file.mdx`.

- `.lua` is **not** in the whitelist → `File` cannot read or write Lua files on either side.
- Use the `File` class for everything (never `io.*` unless §5 applies). All files are opened in binary mode. Always call `file:Close()` explicitly.

### 3.2 Access scope per side

[verified 2026-08-15 · Nanos 1.151.2] — all rows probed on a live server/client this session.

| Side | Read | Write | Default directory |
|------|------|-------|-------------------|
| **Server** | Any file inside the server folder (where the executable lives), including `Packages/` | Same as read | Server executable folder |
| **Client** | Any file inside the client's cached `Packages/` folder (e.g. `../my-package/Client/MyFile.json` — read-only) | **Only** inside `Packages/.transient/` | Client's cached `Packages/.transient/` folder |

- **Server exception**: `Config.toml` (the server configuration file) **cannot** be read or written via the `File` class. [verified 2026-08-15 · Nanos 1.151.2 — `File("Config.toml", ...)` raises `Cannot access Server's Config.toml file due security reasons!`]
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

## 4. Enumerating & Loading Lua Files

### 4.1 What works on each side

| Need | Server | Client |
|------|--------|--------|
| Enumerate the **current** package's `.lua` files | `Package.GetFiles(dir, ".lua")` (recursive) | `Package.GetFiles(dir, ".lua")` (recursive) |
| Enumerate **another** package's `.lua` files | `File.GetFiles("Packages/<pkg>/<dir>", ".lua", -1)` (full disk access) | `File.GetFiles("../<pkg>/<dir>", ".lua", -1)` (file names only; combine with `Package.LoadFile` to load them — §4.2) |
| Load a `.lua` file of **any** downloaded package | `Package.LoadFile("<pkg>/<path>.lua")` | `Package.LoadFile("<pkg>/<path>.lua")` |

- Lua files are **encrypted**; they are not plain text on disk (client cache files verified to be encrypted binaries) and cannot be read through `File` methods on the client. [verified 2026-08-15 · Nanos 1.151.2]
- `.lua` is outside the `File` extension whitelist (§3.1) → the `File` **constructor** throws on a `.lua` path. `File.GetFiles` / `File.Exists` / `File.CreateDirectory` are **not** blocked by the whitelist and work for enumeration on the server. [verified 2026-08-15 · Nanos 1.151.2]
- **Correction (2026-08-15):** on the client, `File.GetFiles("../<pkg>/<dir>", ...)` DOES enumerate downloaded package files — including `.lua` file names (e.g. `../audit-probe/Shared`, `.lua` → `audit-probe/Shared/Index.lua`). The older claim that client `File.GetFiles` "only sees the `.transient/` folder and never the encrypted package files" is wrong for enumeration. Reading those files remains impossible (encryption + whitelist), and `File.GetFiles(".")` only surfaces `.transient/` content. [verified 2026-08-15 · Nanos 1.151.2]
- `File.GetFiles` **raises** a native filesystem error when the searched directory does not exist or the path is a file → always guard with `File.Exists(search)` first (server side). [verified 2026-08-15 · Nanos 1.151.2]
- `Package.GetFiles` returns paths **relative to the package root** (the `dir` prefix is included in each entry). `File.GetFiles` returns paths **relative to the server root** (the search path is included) — strip the search prefix before use.

### 4.2 `Package.GetFiles` resolves the CALLING package, not the target environment

Each package has its own Lua environment, but calling `Package.GetFiles` through another package's environment table (`pkg_env.Package.GetFiles(...)`) does **NOT** enumerate that package's files — the engine resolves the package of the chunk that calls `GetFiles` (the caller's package). [verified 2026-08-15 · Nanos 1.151.2]

- `pkg_env.Package.GetFiles(...)` called from package A's code returns package **A**'s files, regardless of which environment table is used to reach the `Package` class.
- Even running a chunk with the target environment as its `_ENV` (e.g. `Package.LoadFile(...)` returned function invoked with the target env, or a helper function defined inside the target package's `Collider.lua` manifest) does NOT change the resolution — the chunk is tagged with the package that called `LoadFile`.

Consequences:

- On the **client**, `Package.GetFiles` only enumerates the **current** package's files, but cross-package **file-name enumeration works via `File.GetFiles("../<pkg>/<dir>", ".lua", -1)`** (returns names like `clogs-bridge/Shared/Collider.lua`; opening those files is still blocked by the whitelist/encryption). [verified 2026-08-15 · Nanos 1.151.2]
- To run tests or scripts from another package's files on the client, combine the two: enumerate with `File.GetFiles`, then load each path with `Package.LoadFile("<pkg>/<path>.lua")` (loading works for any downloaded package — see §4.3), optionally passing the target package's environment to the returned function. **No server-sent file list is required.** [verified 2026-08-15 · Nanos 1.151.2 — full enumerate → load → run round trip executed client-side from `agent-tools` against `clogs-bridge`]
- On the **server**, `File.GetFiles` enumerates any package (full disk access), so server-side resolution of another package's files works.

### 4.3 Loading a package's Lua file (server or client)

Use `Package.LoadFile` / `Package.Require` — they support the same searchers, the last one being **relative to `Packages/`**:

```lua
-- Load a file from ANY loaded/downloaded package (client or server)
local ok, func = pcall(Package.LoadFile, "my-package/Shared/Collider.lua")  -- probe!
if ok and func then
    local run_ok, data = pcall(func)   -- run it (external code)
end
```

- Clients can only load files that were downloaded to them (§2): `Client/` and `Shared/` `.lua` files of each package.
- **`Package.LoadFile` RAISES a runtime error when the file does not exist** (`File '...' not found!` plus the searcher list) — it does NOT return `nil, error`. Use it as an existence probe only inside `pcall`. [verified 2026-08-15 · Nanos 1.151.2]
- **Syntax errors are swallowed**: when the file fails to compile, the engine logs `Lua Error on loading file ...: syntax error` and `Package.LoadFile` still returns a (stub) function — syntax errors cannot be detected from the return value. [verified 2026-08-15 · Nanos 1.151.2]

---

## 5. `--enable_unsafe_libs` (server-side only)

The server command-line flag `--enable_unsafe_libs` unlocks the following **on the server side only**:

```
os.execute  os.rename  os.remove  os.exit  os.getenv  os.tmpname  os.setlocale
dofile  loadfile
all io.* functions (io.open, io.read, io.write, io.popen, ...)
```

> Official reference: `core-concepts/server-manual/server-configuration.mdx` (flag row). Blog changelog: `official/docs/blog/2023-09-06-august.mdx`.

[verified 2026-08-15 · Nanos 1.151.2] — without the flag, `io.open`/`os.getenv`/`os.rename` raise `Called a disabled unsafe function. To be able to run it (only on server side), start the server with '--enable_unsafe_libs' (at your own risk).`; with the flag, `io.open`, `os.getenv` and `os.rename` succeed (probed server-side).

### Agent policy for using it

1. **Prefer everything else first.** Before considering `io.*`, exhaust in order:
   - the `File` class (whitelisted extensions, §3);
   - `Package.LoadFile` / `Package.Require` searchers and `Package.GetFiles` (current package only; server: `File.GetFiles` for any package — §4);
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
| Enumerate a package's Lua files (server) | `File.GetFiles("Packages/<pkg>/<dir>", ".lua", -1)` (guard with `File.Exists`) | Any package; paths are server-root-relative — strip the search prefix |
| Enumerate the current package's Lua files (client) | `Package.GetFiles(dir, ".lua")` | Current package only; for OTHER packages use `File.GetFiles("../<pkg>/<dir>", ".lua", -1)` (names only) + `Package.LoadFile` — no server-sent list needed |
| Load a package's Lua file (either side) | `Package.LoadFile("<pkg>/<path>.lua")` inside `pcall` (raises when missing) | File must be downloaded on the client (`Client/`/`Shared/`) |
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
