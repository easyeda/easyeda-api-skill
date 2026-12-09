# What is Extension API?

EasyEDA Professional Extension API (hereinafter referred to as "Extension API") is a set of JS API interfaces built on the front-end, which is used to develop various custom functions of EasyEDA Professional Editor. In short, the Extension API uses the basic syntax of JavaScript to write source code that highly encapsulates many EasyEDA Pro features and algorithms, together with a comprehensive [SDK](./ancillary-projects/easyeda-api-sdk), [type constraints](./ancillary-projects/pro-api-types), the development of custom extensions can be completed with very little effort, effectively reducing the mental burden on developers and designers.

## Four Categories and Naming Prefixes

The entries in the [Reference](../reference/pro-api) documentation fall into four categories, each with a fixed naming prefix:

| Category | What it is | Naming prefix |
| --- | --- | --- |
| Classes | Callable objects with methods and properties; only classes are mounted on `eda` | Module prefixes: [`DMT_`](../reference/pro-api.dmt_project) document tree / project, [`SCH_`](../reference/pro-api.sch_document) schematic & symbol, [`PCB_`](../reference/pro-api.pcb_document) PCB & footprint, [`PNL_`](../reference/pro-api.pnl_document) panel, [`LIB_`](../reference/pro-api.lib_device) library, [`SYS_`](../reference/pro-api.sys_environment) system |
| Enums | Constant values | Mostly start with `E`, e.g. [`EPCB_LayerId`](../reference/pro-api.epcb_layerid) |
| Interfaces | Describe data structures (properties) only; some properties are themselves function types | Mostly start with `I`, e.g. [`IPCB_NetInfo`](../reference/pro-api.ipcb_netinfo) |
| Type Aliases | Shorthand for complex types | Mostly start with `T`, e.g. [`TPCB_PolygonSourceArray`](../reference/pro-api.tpcb_polygonsourcearray) |

All classes are already instantiated and mounted on the global variable `eda`, so calls take the form `eda.<instance name>.<method or property>`:

```typescript
const line = await eda.pcb_PrimitiveLine.create('', 1, 0, 0, 600, 0, 10, false);
```

- **Where the instance name comes from**: lowercase the module prefix before the first underscore of the class name and keep the rest as is — `SYS_ToastMessage` → `eda.sys_ToastMessage`, `DMT_Board` → `eda.dmt_Board`, `PCB_PrimitiveLine` → `eda.pcb_PrimitiveLine`. When you see a class name in the navigation but cannot find `eda.xxx`, convert it with this rule first.
- **Enums, interfaces and type aliases are not called through `eda`**: enums use their global name directly (`ESYS_ToastMessageType.INFO`); interfaces and type aliases only appear in method signatures (parameters, return values, property types).
- The entry class is [`EDA`](../reference/pro-api.eda); see [Invoking the Extension API](./invoke-apis) for more about calling and debugging.

### A Leading `I` Does Not Mean an Interface

A group of `IPCB_*`, `ISCH_*` and `IPNL_*` entries are **classes**, not interfaces: they are **primitive objects** on the canvas (a wire, a component, a pad…). They are not mounted on `eda`; you get them from the corresponding **operation class** (the name without the leading `I`):

```typescript
// eda.pcb_PrimitiveLine is the operation class; the returned line is the primitive object IPCB_PrimitiveLine
const line = await eda.pcb_PrimitiveLine.create('', 1, 0, 0, 600, 0, 10, false);
console.log(line?.getState_PrimitiveId());
```

- **Operation class** [`PCB_PrimitiveLine`](../reference/pro-api.pcb_primitiveline) (`eda.pcb_PrimitiveLine`): creates / queries / deletes.
- **Primitive object** [`IPCB_PrimitiveLine`](../reference/pro-api.ipcb_primitiveline): reads and writes its own properties (`getState_*` / `setState_*`), usually obtained through an operation class or a query API.
- Likewise: [`SCH_PrimitiveComponent`](../reference/pro-api.sch_primitivecomponent) (operation class) ↔ [`ISCH_PrimitiveComponent`](../reference/pro-api.isch_primitivecomponent) (primitive object), [`PNL_PrimitiveArc`](../reference/pro-api.pnl_primitivearc) ↔ [`IPNL_PrimitiveArc`](../reference/pro-api.ipnl_primitivearc).
- Other classes not mounted on `eda`: the entry class [`EDA`](../reference/pro-api.eda) itself, and the error type [`SYS_ApiError`](../reference/pro-api.sys_apierror) that is thrown.

## Other Things to Know When Reading the Reference

- **Async**: methods whose signature returns `Promise<...>` must be `await`ed; almost all examples in the documentation use `await eda.xxx.yyy()`.
- **Units and coordinates**: schematic data uses 10 mil and PCB uses mil (see [`SYS_Unit`](../reference/pro-api.sys_unit)); panels use canvas pixels (px) with the Y axis pointing up; [`TPCB_PolygonSourceArray`](../reference/pro-api.tpcb_polygonsourcearray) is the exception — it uses the SVG coordinate system (Y axis pointing down), so negate Y when mixing its coordinates with those of other APIs.
- **Errors**: APIs that are not implemented, not supported or that fail throw [`SYS_ApiError`](../reference/pro-api.sys_apierror); check it precisely with `error instanceof SYS_ApiError && error.code === ESYS_ApiErrorCode.XXX`. Source-data APIs do not throw; they use `ok` / `error` of [`TSCH_SourceResult`](../reference/pro-api.tsch_sourceresult) instead. See [Error Handling](./error-handling) when the extension itself goes wrong.
- **Versions and stability**: entries whose description is marked **_(ALPHA)_** are experimental; entries marked `ADD since EDA vX` require at least that version; some classes are only available in **online mode** (e.g. [`DMT_Team`](../reference/pro-api.dmt_team), [`DMT_Workspace`](../reference/pro-api.dmt_workspace), [`DMT_Folder`](../reference/pro-api.dmt_folder)). See [Interface Stabilization](./stability) for the versioning policy.
- **Source-data APIs** (`*_Source*`): they address data by name / data identifier and do not depend on whether the document is open in the front end; writes are flushed to disk asynchronously, so reading right after a write may return stale data; some of them are still placeholder implementations that return `NOT_IMPLEMENTED`.

Next, you can go to the [How to Get Started](./how-to-start) section to learn how to install the environment from scratch and build your own EasyEDA Pro Edition extension.

If you are an extension user, see the [Getting and Using Extensions](../user-guide/using-extension) section.
