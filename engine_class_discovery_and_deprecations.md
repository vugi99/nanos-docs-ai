# Dynamic Engine Class Discovery & Deprecated Aliases (Nanos World)

[verified 2026-10-04 · Nanos 1.157.1]

This document details empirically verified mechanisms for dynamically discovering Nanos World engine classes at runtime via the Lua registry, safely inspecting class tables without triggering metamethods, and detecting deprecated class aliases without provoking runtime warnings.

> [!IMPORTANT]
> Do not add assumptions or speculate on engine internals that have not been experimentally verified against the running engine.

---

## 1. Dynamic Class Discovery via Lua Registry (Historical)

> [!WARNING]
> **Historical Mechanism**: In Nanos World 1.159.0+, `debug.getregistry()` is restricted by default and raises an error under default security restrictions. This registry-based discovery mechanism is archived in **[`historical_engine_behaviors.md`](historical_engine_behaviors.md)**.
> For modern Nanos World versions, discover classes dynamically by scanning `_G` with `next`/`rawget` iteration as documented in **[`verified_engine_behaviors.md`](verified_engine_behaviors.md#native-class-discovery-and-inherited-class-lifecycle-on-11590)**.

Rather than hardcoding lists of Nanos World native classes, older packages and tooling inspected the Lua debug registry at runtime.


### Registry Tables
The Lua registry (`debug.getregistry()`) exposes two primary tables for class discovery:

1. **`debug.getregistry().classes`**:
   - Contains all active native C++ engine classes registered with Lua.
   - Keys in this table use internal engine identifiers with type suffixes:
     - `_S` indicates a **Singleton** / static interface (e.g., `Package_S`, `Timer_S`, `Server_S`, `Client_S`).
     - `_I` indicates an **Instantiable** class or class interface (e.g., `Character_I`, `Player_I`, `Weapon_I`, `Console_I`).
   - Normalizing to canonical public names:
     Stripping the trailing `_[SI]$` suffix yields the public global name present in `_G`:
     ```lua
     local canonical_name = internal_name:gsub("_[SI]$", "")
     ```

2. **`debug.getregistry().inherited_classes`**:
   - Contains runtime user/package classes created via `Class.Inherit()`.
   - Keys correspond to the custom class names defined at runtime.

---

## 2. Deprecated Class Aliases

Several classes from earlier Nanos World engine versions are deprecated and should not be used in modern packages.

### Characteristics of Deprecated Aliases
- Examples: `Vehicle`, `TextRenderAlignCamera`, `TextRenderBevelType`, `WebUIVisibility`.
- They remain registered in the global table `_G` as empty tables for backward compatibility.
- They **do NOT** exist in `debug.getregistry().classes`.
- `rawget(tbl, "__name")` returns `nil`.

### The `__index` Warning Trigger
Deprecated class tables have a metatable with an `__index` function whose source is `"Lua Global Shared Library"`:
- Performing any standard table index operation (e.g. `Vehicle.SomeProp` or `if val._is_nanos_mock then`) invokes this metamethod.
- When invoked, it immediately logs an engine warning to the console/log:
  ```text
  Warning: '[ClassName]' is deprecated and should not be used anymore.
  ```

### Safe Detection & Avoidance
To inspect tables or check for properties without triggering the deprecation warning:

1. **Avoid regular indexing (`tbl.field`) on unverified globals**:
   Always use `rawget(tbl, field)` when checking for custom markers or properties on arbitrary tables:
   ```lua
   -- BAD: Invokes __index metamethod on deprecated aliases
   if tbl._is_nanos_mock then ... end

   -- GOOD: Safe inspection without invoking metamethods
   if rawget(tbl, "_is_nanos_mock") then ... end
   ```

2. **Detecting Deprecation without Triggering Warnings**:
   Check the metatable without indexing the table directly:
   ```lua
   local function IsDeprecatedClass(name, tbl)
       if name == "Vehicle" then return true end
       if type(tbl) ~= "table" then return false end
       local mt = getmetatable(tbl)
       if not mt then return false end
       local idx = rawget(mt, "__index")
       if type(idx) == "function" then
           local info = debug.getinfo(idx, "S")
           if info and info.source == "Lua Global Shared Library" then
               return true
           end
       end
       return false
   end
   ```

---

## 3. Safe Class Table Inspection via Raw Iteration

Iterating directly over native class tables using standard `pairs(cls)` can invoke metamethods or omit native fields.

To safely shallow-clone or enumerate keys without metamethod side effects:
- Use raw iteration via `next(tbl, key)`:
```lua
local function ForceDump(tbl)
    local copy = {}
    local k, v = next(tbl, nil)
    while k ~= nil do
        copy[k] = v
        k, v = next(tbl, k)
    end
    return copy
end
```
This safely inspects raw keys present on native class definitions without triggering `__index` or custom `__pairs` handlers.
