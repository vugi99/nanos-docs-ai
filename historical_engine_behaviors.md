# Historical Engine Behaviors (Nanos World)

A curated archive of **historical Nanos World engine behaviors**, obsolete internal mechanisms, and resolved engine defects that are no longer true, useful, or applicable in current Nanos World versions (>= 1.160.0).

These records are preserved for historical context, debugging backwards-compatibility issues with older codebases, understanding why certain architectural patterns were adopted, and preventing regression into obsolete assumptions.

For currently active engine behaviors, consult **[`verified_engine_behaviors.md`](verified_engine_behaviors.md)**.

---

## 1. Lua Debug Registry Access (`debug.getregistry()`)

### Registry access restriction
[historical · superseded in Nanos 1.159.0]

- **Status**: Obsolete / Restricted.
- **Previous behavior**: In Nanos World versions up to 1.158.2, `debug.getregistry()` was directly accessible and commonly used to inspect engine internals, active classes, and package environments.
- **Current behavior (1.159.0+)**: `debug.getregistry()` still exists in Lua's `debug` library but is rejected by the default security and sandboxing restrictions. Calling `debug.getregistry()` under default restrictions raises an error.
- **Modern replacement**: Native classes and runtime inherited classes are discovered by scanning `_G` directly using `next`/`rawget` iteration. Package environments are managed via explicit exports and standard lifecycle events rather than registry scraping.

### Dynamic native and inherited class discovery via registry
[historical · verified 2026-10-04 · Nanos 1.157.1 / 1.158.2]

- **Previous behavior**:
  - `debug.getregistry().classes` exposed active native engine classes (with internal `_S` singleton / `_I` instantiable suffixes; stripping `_[SI]$` mapped to canonical `_G` names).
  - `debug.getregistry().inherited_classes` exposed runtime inherited classes created via `Class.Inherit()`.
  - On 1.158.2, the server registry table had numeric keys with class-table values whose raw `__name` matched server globals.
  - Deprecated class aliases (`Vehicle`, `TextRenderAlignCamera`, `TextRenderBevelType`, `WebUIVisibility`) did not appear in `debug.getregistry().classes`, making the registry a filter to distinguish valid classes from deprecated aliases.
  - Raw inspection of `debug.getregistry().classes` on 1.158.2 server found 34 class tables matching server globals, 18 of which exposed `GetDimension`/`SetDimension` and `GetPairs`.
- **Why no longer useful**: With `debug.getregistry()` blocked by default restrictions in 1.159.0+, dynamic class discovery using registry keys is obsolete.
- **Modern replacement**: See `verified_engine_behaviors.md` (`Native class discovery and inherited class lifecycle on 1.159.0`):
  - Iterate `_G` directly with `next(tbl, key)` and `rawget` (which triggers no metamethods).
  - Native classes have raw string `__name`, tables `__entities`, `__custom_function`, `__inherited_classes`, numeric `__id`, and metatable holding C functions.
  - `Class.Inherit(name)` registers classes in the engine and writes `_G[name]`. `GetParentClass()` returns `nil` for native roots and the parent class table for subclasses. There is no `_G.__inherited_classes` registry.
- **Evidence**: [`001-native-discovery-runtime.log`](../Packages/vdimension/.agents/NAT/evidence/plans/001-native-discovery-runtime.log) and [`engine_class_discovery_and_deprecations.md`](engine_class_discovery_and_deprecations.md).

### Consumer unload boundaries and native instance lookup via registry
[historical · verified 2026-10-05 · Nanos 1.157.1 · Server and Client]

- **Status**: Obsolete / Superseded.
- **Previous behavior**:
  - `debug.getregistry().environments` exposed loaded package environments with bound `Package` APIs and `Package_I` userdata instances.
  - Calling a consumer environment's `Package.Subscribe("Unload", handler)` from an observing package (e.g. `events`) allowed observing that consumer's independent reload while the observer remained loaded. `Package_I:GetName()` identified the package without requiring a legacy compatibility wrapper.
  - Native Trigger instances are userdata with an opaque metatable; Trigger's raw `__custom_function` table accepted owned Lua overrides of instance `Subscribe`, `Unsubscribe`, and `CallEvent` (restoring prior raw fields restored native lookup). Original Trigger `ValueChange` controls (`SetValue`) notified static then instance listeners on both sides. Original static `Destroy` subscription received real destruction notifications and released VEvents proxy instance hosts, while synthetic `CallEvent("Destroy")` did not destroy entities.
- **Why no longer useful**:
  - `debug.getregistry()` is restricted by default in 1.159.0+. Accessing the consumer package would require the package to supply it directly or access the target package's `_ENV`.
  - The cross-package unload/reload observation use case was replaced by the official native `Server.Subscribe("PackageUnload", ...)` / `Server.Subscribe("PackageLoad", ...)` (and corresponding `Client` events) lifecycle events.
- **Evidence**: `Packages/events/Shared/Tests/Integration/NativeAdapters/LiveNativeReplacementTests.lua`, `Shared/Tests/Probes/Review017LifecycleProbe.lua`, and review 017 resolution (2026-10-05).


---

## 2. Dynamic Package Loading & Distribution

### `Server.LoadPackage` does not load on connected clients (BR-004)
[historical · verified 2026-10-14 · Nanos 1.159.0 · Fixed in Nanos 1.160.0]

- **Status**: Fixed in Nanos 1.160.0.
- **Bug behavior (1.159.0)**:
  - Calling `Server.LoadPackage(target)` at runtime (e.g. after unloading via `Server.UnloadPackage()`) succeeded on the server and returned `true`. The server executed shared/server entry points and fired the server `PackageLoad` event.
  - However, already-connected clients never received, loaded, or executed the package:
    - No client or shared files were executed on connected clients.
    - No client `PackageLoad` event fired.
    - `Client.IsPackageLoaded(target)` on connected clients continued returning `false`.
    - Server-to-client remote ping delivery and middleware client Lua diagnostics stalled.
  - Workaround in 1.159.0: Calling `Server.ReloadPackage(target)` restored client distribution and execution, but `Server.LoadPackage` alone was broken for connected clients.
- **Resolution**: Fixed in Nanos 1.160.0. `Server.LoadPackage(target)` now correctly distributes files and triggers loading on all connected clients.
- **References & Evidence**:
  - Bug Report: [BR-004 — Server.LoadPackage Does Not Load Package on Connected Clients](../../feedback/bugs/BR-004-server-loadpackage-does-not-load-package-on-connected-clients.md) (Feedback Portal: https://nanos-world.com/feedback/p/server-loadpackage-does-not-load-package-on-connected-clients).
  - Isolation research: `Packages/spike-br004-lifecycle/.agents/NAT/research/2026-10-14-br004-isolation.md`.

---

## 3. Class Inheritance API Signatures & Error Reporting

### `Class.Inherit` reports wrong argument when called with colon syntax (BR-002)
[historical · verified 2026-10-13 · Nanos 1.159.0 · Fixed in Nanos 1.160.0]

- **Status**: Fixed in Nanos 1.160.0.
- **Bug behavior (pre-1.160.0)**:
  - `Class.Inherit` is a static function with signature `Class.Inherit(name, custom_values)` (called with a dot, e.g. `Prop.Inherit("Child")`).
  - When callers accidentally used colon syntax (`Prop:Inherit("Child")`) or passed the class table as an explicit first parameter (`Prop.Inherit(Prop, "Child")`), Lua passed `self` (the table `Prop`) as parameter 1 and `"Child"` (the string) as parameter 2.
  - The engine's parameter validation failed, but reported:
    ```text
    Invalid params when creating Inherited Class. Expected 'table' in the 2nd parameter.
    ```
    This was misleading: parameter 1 was invalid (received `table`, expected `string`), but the error message pointed callers at parameter 2.
- **Resolution**: Fixed in Nanos 1.160.0 to correctly validate arguments and report the proper parameter index and error description. `Class.Inherit` remains a dot-call static function.
- **References & Evidence**:
  - Bug Report: [BR-002 — Class.Inherit Reports the Wrong Argument](../../feedback/bugs/BR-002-class-inherit-reports-wrong-argument.md) (Feedback Portal: https://nanos-world.com/feedback/p/class-inherit-reports-the-wrong-argument).
