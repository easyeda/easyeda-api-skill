---
name: easyeda-api
description: >-
  EasyEDA (嘉立创EDA专业版) extension-development skill for AI coding agents, aimed at
  extension developers. Use when writing, reviewing or debugging an EasyEDA extension, or
  when looking up EasyEDA APIs and types: PCB design and primitives, schematic and symbols,
  footprints, panels, libraries, project/document operations. Provides the complete API
  reference (182 classes, 121 enums, 326 interfaces, 42 type aliases), extension-development
  documentation, type information and usage examples, plus a pointer to the online API docs
  site. Live operation of the editor is provided by the separate run-api-gateway extension
  and its own MCP/SKILL — this skill is the API knowledge used to write extension code.
  Trigger on: "EasyEDA extension", "EasyEDA API", "嘉立创EDA 扩展", "嘉立创EDA 插件",
  "嘉立创EDA API", "EDA 扩展开发", "查 EasyEDA 接口", "look up EasyEDA API",
  plus domain terms: "EasyEDA", "嘉立创EDA", "PCB", "schematic", "原理图", "footprint", "封装".
  **IMPORTANT**: 嘉立创EDA's English name is **EasyEDA**; the two names refer to the SAME product. Use "EasyEDA" for English references and "嘉立创EDA" for Chinese references.
license: MIT
compatibility: EasyEDA desktop client with extension support
metadata:
  author: JLCEDA
  version: "2.0.1"
---

# EasyEDA API Skill

API reference and extension-development knowledge for EasyEDA (嘉立创EDA专业版), aimed at extension developers. Use this skill when:

- **Writing or reviewing an EasyEDA extension** — manifest, menus, commands, i18n, packaging
- **Looking up an API** — method signatures, enum values, interface shapes, type aliases
- **Checking generated code** — `await` on promises, enums instead of raw numbers, coordinate units, document prerequisites
- **Debugging extension behavior** — runtime constraints, iframe isolation, failure handling

## What this skill provides

1. **Complete API reference** — 182 classes, 121 enums, 326 interfaces, 42 type aliases
2. **Extension-development documentation** — guides for extension structure, runtime constraints, i18n, packaging
3. **Code patterns** — common operations for PCB, schematic, library, and project management
4. **Document source format pointer** — the source format specifications are published as release archives in a separate repository (https://github.com/easyeda/easyeda-format-skill/releases/latest/download/easyeda-format-skill.zip); this skill only ships a pointer to them

> **Live operation is handled by the Run API Gateway extension.** The latest `run-api-gateway` extension ships its own MCP/HTTP server, startup script and SKILL. This package contains no bridge server and does not need to start one — to operate EasyEDA from an AI tool, install the latest version of the extension from the extension marketplace. Use this skill for the API knowledge that goes into the code.

## API Documentation

The full API reference is in the [references/](references/) directory:

- [references/_index.md](references/_index.md) — Master index of all classes, enums, interfaces, and types
- [references/_quick-reference.md](references/_quick-reference.md) — All method signatures for rapid lookup
- `references/classes/` — 182 class docs (DMT_*, PCB_*, SCH_*, LIB_*, SYS_*, IPCB_*, ISCH_*, IPNL_*, PNL_*)
- `references/enums/` — 121 enum docs
- `references/interfaces/` — 326 interface docs
- `references/types/` — 42 type alias docs

### How to look up API

1. **Start with `_index.md`** to find the right class/module for the task
2. **Read the class doc** (e.g., `references/classes/DMT_Board.md`) for all methods and signatures
3. **Use `_quick-reference.md`** for fast method signature lookup across all classes
4. **Check enums/interfaces** for parameter types and return types

### Document Source Format Documentation

The document source format specifications are **not bundled with this skill**. They are published as release archives in a separate repository.

**Latest release — this link always points to the newest version:**
https://github.com/easyeda/easyeda-format-skill/releases/latest/download/easyeda-format-skill.zip

[format/README.md](format/README.md) is only a pointer to that archive — do not look for format details in this package.

When the task is about understanding source layout, generating compatible document source, or editing source data that will later be imported back into EasyEDA, download the zip from the link above and unzip it into a temporary directory — never into this skill's own directory. If the download is not possible, tell the user to get the latest release from https://github.com/easyeda/easyeda-format-skill/releases/latest.

### API Module Overview

| Prefix | Domain | Key Classes |
|--------|--------|-------------|
| `DMT_` | Document management | Board, EditorControl, Folder, Panel, Pcb, Project, Schematic, SelectControl, Team, Workspace |
| `PCB_` | PCB & Footprint | Document, Drc, Event, Layer, Net, Primitive, PrimitiveComponent, PrimitiveLine, PrimitivePad, PrimitivePour, PrimitiveVia, SelectControl |
| `SCH_` | Schematic | Document, Event, Primitive, PrimitiveComponent, PrimitiveWire, SelectControl |
| `PNL_` | Panel | Document, EditControl, Event, Layer, Primitive, SelectControl |
| `LIB_` | Library | 3DModel, Cbb, Classification, Device, Footprint, LibrariesList, PanelLibrary, SelectControl, Symbol |
| `SYS_` | System | Dialog, Environment, FileManager, FileSystem, FontManager, HeaderMenu, I18n, IFrame, LoadingAndProgressBar, Log, Message, MessageBox, MessageBus, PanelControl, Setting, ShortcutKey, Storage, Timer, ToastMessage, WebSocket, Window |
| `IPCB_` / `ISCH_` / `IPNL_` | Canvas primitive objects (classes, not interfaces) | PrimitiveArc, PrimitiveComponent, PrimitivePad, PrimitiveWire, ... |
| `EPCB_` / `ESCH_` / `EDMT_` / `ESYS_` | Enums | PrimitiveType, LayerId, PadType, EditorDocumentType, ... |

## Using the API

### The `eda` object

`eda` is an instance of the `EDA` class (`eda: EDA`). Every class is instantiated on it, so calls take the form `eda.<instance name>.<method or property>`:

```javascript
const line = await eda.pcb_PrimitiveLine.create('', EPCB_LayerId.TOP, 0, 0, 600, 0, 10, false);
```

- **Instance name** = the class name with its module prefix (everything before the first underscore) lowercased: `SYS_ToastMessage` → `eda.sys_ToastMessage`, `DMT_Board` → `eda.dmt_Board`, `PCB_PrimitiveLine` → `eda.pcb_PrimitiveLine`.
- **Enums, interfaces and type aliases are not called through `eda`**: enums use their global name (`ESYS_ToastMessageType.INFO`); interfaces and type aliases only appear in method signatures.
- **`I` prefix does not mean interface**: `IPCB_*`, `ISCH_*`, `IPNL_*` are classes — canvas primitive objects. They are not on `eda`; obtain them from the operation class without the `I` (`eda.pcb_PrimitiveLine.create(...)` returns an `IPCB_PrimitiveLine`).

### Async

Almost all API methods return `Promise<T>`. Check the return type in the signature: if it says `Promise<...>`, you MUST `await` it.

### Enums

Never pass raw numbers for enum-typed parameters. Look the value up in `references/enums/` and use the enum member, e.g. `EPCB_LayerId.TOP` instead of `1`.

### Coordinate units (CRITICAL)

| Domain | Unit | Conversion |
|--------|------|------------|
| **PCB** | 1mil | 1mm ≈ 39.37 units |
| **Schematic** | 0.01inch (10mil) | 1mm ≈ 3.937 units |
| **Panel** | canvas px, Y axis up | — |

Mixing up the units is the #1 mistake AI agents make. Schematic coordinates use `0.01inch` units: placing at `x=500` means `5000mil` (5 inch), not `500mil`.

`TPCB_PolygonSourceArray` is the exception — it uses the SVG coordinate system (Y axis down), so negate Y before mixing it with coordinates from other APIs.

### Document state (CRITICAL)

Before operating on documents, verify:

1. **Project is opened** — `eda.dmt_Project.getCurrentProjectInfo()` returns a value
2. **Correct document is active** — `eda.dmt_SelectControl.getCurrentDocumentInfo()`
3. **Document type matches API domain** — PCB APIs require an active PCB document (`EDMT_EditorDocumentType.PCB`), schematic APIs require a schematic page

```javascript
const project = await eda.dmt_Project.getCurrentProjectInfo();
if (!project) {
  return "Error: No project is currently opened. If you just created a project, call dmt_Project.openProject() first.";
}

const doc = await eda.dmt_SelectControl.getCurrentDocumentInfo();
if (doc?.documentType !== EDMT_EditorDocumentType.PCB) {
  return "Error: No PCB document is currently active. Please open a PCB document first.";
}
```

## Common Patterns

### Project & Board Operations

```javascript
// Get current project info
return await eda.dmt_Project.getCurrentProjectInfo();

// List all boards in project
return await eda.dmt_Board.getAllBoardsInfo();

// Create a new board (optionally link to schematic/PCB)
return await eda.dmt_Board.createBoard();

// Switch to a document tab
await eda.dmt_EditorControl.activateDocument(tabId);
```

### Example: Open a project by name and open its first schematic page

```javascript
const targetProjectName = 'NE555 Circuit';

// 1. Enumerate projects by team/folder and find the target by name
const teams = await eda.dmt_Team.getAllTeamsInfo();
const seenProjectUuid = new Set();
let targetProjectUuid = null;

for (const team of teams || []) {
  const teamProjects = await eda.dmt_Project.getAllProjectsUuid(team.uuid);
  for (const projectUuid of teamProjects || []) {
    if (seenProjectUuid.has(projectUuid)) continue;
    seenProjectUuid.add(projectUuid);

    const info = await eda.dmt_Project.getProjectInfo(projectUuid);
    const name = info?.friendlyName || info?.name || '';
    if (name === targetProjectName) {
      targetProjectUuid = projectUuid;
      break;
    }
  }
  if (targetProjectUuid) break;

  const folderUuids = await eda.dmt_Folder.getAllFoldersUuid(team.uuid);
  for (const folderUuid of folderUuids || []) {
    const folderProjects = await eda.dmt_Project.getAllProjectsUuid(team.uuid, folderUuid);
    for (const projectUuid of folderProjects || []) {
      if (seenProjectUuid.has(projectUuid)) continue;
      seenProjectUuid.add(projectUuid);

      const info = await eda.dmt_Project.getProjectInfo(projectUuid);
      const name = info?.friendlyName || info?.name || '';
      if (name === targetProjectName) {
        targetProjectUuid = projectUuid;
        break;
      }
    }
    if (targetProjectUuid) break;
  }
  if (targetProjectUuid) break;
}

if (!targetProjectUuid) {
  throw new Error(`Project not found: ${targetProjectName}`);
}

// 2. Open the project
const opened = await eda.dmt_Project.openProject(targetProjectUuid);
if (!opened) {
  throw new Error(`Failed to open project: ${targetProjectName}`);
}

// 3. Get the first schematic page and open it
const schematics = await eda.dmt_Schematic.getAllSchematicsInfo();
if (!Array.isArray(schematics) || schematics.length === 0) {
  throw new Error(`No schematics found in project: ${targetProjectName}`);
}

const firstSchematic = schematics[0];
const pages = await eda.dmt_Schematic.getAllSchematicPagesInfo();
const firstPage = (pages || []).find((page) => page.parentSchematicUuid === firstSchematic.uuid)
  || firstSchematic.page?.[0];

if (!firstPage) {
  throw new Error(`No schematic page found in: ${firstSchematic.name}`);
}

const tabId = await eda.dmt_EditorControl.openDocument(firstPage.uuid);

return {
  projectUuid: targetProjectUuid,
  schematicUuid: firstSchematic.uuid,
  pageUuid: firstPage.uuid,
  tabId,
};
```

**Notes:**
- `dmt_Project.getAllProjectsUuid()` is **not** a global no-arg enumerator in practice. To reliably find a project by name, iterate teams first, then folders.
- `openProject(projectUuid)` may discard unsaved changes in the currently opened project. Be careful before calling it.

### PCB Primitive Operations

```javascript
// Get selected primitives
const selected = eda.pcb_SelectControl.getAllSelectedPrimitives_PrimitiveId();

// Create a line on copper layer
// Layer parameter uses EPCB_LayerId enum — see references/enums/EPCB_LayerId.md
await eda.pcb_PrimitiveLine.create(
  "GND",                       // net (string)
  EPCB_LayerId.TOP,            // layer — use enum, NOT raw number
  0,                           // startX (unit: 1mil)
  0,                           // startY (unit: 1mil)
  1000,                        // endX (unit: 1mil)
  0,                           // endY (unit: 1mil)
  10,                          // lineWidth
  false                        // primitiveLock
);

// Modify an existing primitive (async pattern)
const prim = await eda.pcb_PrimitiveComponent.get([id]);
const asyncPrim = prim.toAsync();
asyncPrim.setState_X(newX);
asyncPrim.setState_Y(newY);
asyncPrim.done();
```

### PCB Async Primitive Pattern (IMPORTANT)

For **modifying** PCB/SCH primitives, you must use the async pattern:

```javascript
// 1. Get the primitive
const prim = await eda.pcb_PrimitiveVia.get([viaId]);
// 2. Convert to async mode
const asyncPrim = prim.toAsync();
// 3. Set new values
asyncPrim.setState_X(newX);
asyncPrim.setState_Y(newY);
asyncPrim.setState_Diameter(diameter);
// 4. Apply changes
asyncPrim.done();
```

### Schematic Operations

```javascript
// Get all pages
return await eda.dmt_Schematic.getAllSchematicDocumentsInfo();

// Create a schematic component
// component parameter requires {libraryUuid, uuid} object — NOT a plain string
await eda.sch_PrimitiveComponent.create(
  { libraryUuid: "...", uuid: "device-uuid-from-library" },  // component object
  5000,                        // x (unit: 0.01inch = 10mil)
  5000,                        // y (unit: 0.01inch = 10mil)
  "",                          // subPartName
  0,                           // rotation (degrees, plain number)
  false,                       // mirror
  true,                        // addIntoBom
  true                         // addIntoPcb
);

// Get selected schematic primitives
const ids = eda.sch_SelectControl.getAllSelectedPrimitives_PrimitiveId();
```

### Library Operations

```javascript
// List all libraries in workspace
return await eda.lib_LibrariesList.getAllLibrariesList();

// Search devices
return await eda.lib_Device.search("STM32");

// Get symbol info
return await eda.lib_Symbol.get(symbolUuid);
```

### System Functions

```javascript
// Show toast message
eda.sys_Message.showToastMessage("Operation complete!");

// Show confirm dialog
const confirmed = await eda.sys_Dialog.showConfirmationMessage("Proceed?");

// File system (limited to extension sandbox)
const content = await eda.sys_FileSystem.readFileFromFileSystem(path);
await eda.sys_FileSystem.saveFileToFileSystem(path, content);
```

### DRC (Design Rule Check)

```javascript
// Run DRC check
const passed = await eda.pcb_Drc.check(true, true, false);
// passed is boolean: true if DRC passed, false if errors found
```

## Extension Runtime Constraints

When writing EasyEDA extensions, standard browser APIs are **forbidden** in the main process. Use EDA-provided alternatives:

| Purpose | ❌ Forbidden | ✅ Use Instead |
|---------|-------------|----------------|
| Get user input | — | `eda.sys_Dialog.showInputDialog()` |
| User selection | — | `eda.sys_Dialog.showSelectDialog()` |
| Show message | `alert()` | `eda.sys_Dialog.showInformationMessage()` |
| Confirm action | `confirm()` | `eda.sys_Dialog.showConfirmationMessage()` |
| Toast notification | DOM manipulation | `eda.sys_Message.showToastMessage()` |
| Store data | `localStorage` (main process) | `eda.sys_Storage.setExtensionUserConfig(key, value)` |
| Custom UI | Manipulate host DOM | `eda.sys_IFrame.openIFrame()` |
| Show HTML | `showInformationMessage(html)` | Must use iframe |
| Open link | `window.open()` | `eda.sys_Window.open()` |
| Browser hardware API | Use in main process | Available in iframe (`navigator.serial`, etc.) |

**Note:** `localStorage`, `window`, `document` etc. are available **inside `sys_IFrame`** but NOT in the main extension process.

### Extension ↔ IFrame Data Passing

The main extension process and `sys_IFrame` iframe are **isolated contexts**. To pass data between them:

**Option A (Recommended):** Use `eda.sys_Storage` as a bridge
```javascript
// In main extension process:
await eda.sys_Storage.setExtensionUserConfig('myKey', JSON.stringify(data));

// In iframe:
const data = JSON.parse(await eda.sys_Storage.getExtensionUserConfig('myKey'));
```

**Option B:** Both contexts can access `eda` directly — call the same API from either side
```javascript
// In iframe HTML (NOT window.parent.eda):
const info = await eda.dmt_Project.getCurrentProjectInfo();
```

## Debugging

### Entering debug mode

Add `cll=debug` to the editor URL and press <kbd>F12</kbd> three times in quick succession to open the developer tools:

```diff
- https://pro.easyeda.com/editor
+ https://pro.easyeda.com/editor?cll=debug
```

In the desktop client, press <kbd>F12</kbd> three times, then run `window.location.href = 'https://client/editor?cll=debug';` in the console.

### Standalone scripts

To try out logic without rebuilding and uploading an extension, use the standalone script entry (**Settings → Extensions → Standalone Script** in V2, **Advanced → Run Script** in V3). Each run gets a fresh `eda` object; APIs backed by extension packages (e.g. `SYS_IFrame`) are not available there. See `guide/invoke-apis.md` for details.

## Common Mistakes

### Read API Signatures Carefully (CRITICAL)

**Before calling ANY API method, you MUST read the full signature from `references/` — including parameter types, return type, and remarks.**

AI agents frequently make these errors due to skimming documentation:

**Error 1: Not `await`ing Promise-returning methods**

```javascript
// WRONG: Missing await — result is a Promise, not the project info
const project = eda.dmt_Project.getCurrentProjectInfo();

// CORRECT: Always await async methods
const project = await eda.dmt_Project.getCurrentProjectInfo();
```

Check the return type in the signature. If it says `Promise<...>`, you MUST `await` it.

**Error 2: Using raw numbers instead of enum values**

```javascript
// WRONG: What does layer "1" mean?
await eda.pcb_PrimitiveLine.create("GND", 1, 0, 0, 1000, 0, 10, false);

// CORRECT: Use the enum
await eda.pcb_PrimitiveLine.create("GND", EPCB_LayerId.TOP, 0, 0, 1000, 0, 10, false);
```

**Always look up enums in `references/enums/` before using numeric constants.**

**Error 3: Assuming parameter types without checking**

Different APIs use different units, different ID formats, and different optional parameter conventions. Never assume that `create()` and `modify()` share parameter order or types — read the exact signature for the method you are calling.

**Summary — Before every API call:**
1. **Read the signature** — parameter types, return type, all in `references/classes/`
2. **`await` if `Promise`** — check return type for `Promise<...>`
3. **Use enums** — look up in `references/enums/` instead of guessing numbers/strings
4. **Check remarks** — the "备注" section often has critical usage notes

### IFrame Context — Always Use `eda` Directly (CRITICAL)

When writing extension code that creates an iframe via `sys_IFrame.openIFrame()`, the JavaScript code inside the iframe's HTML can access the `eda` global **directly**. Do NOT use `window.parent.eda`.

```javascript
// WRONG: Using window.parent to reach parent frame's eda object
const project = await window.parent.eda.dmt_Project.getCurrentProjectInfo();

// CORRECT: eda is available directly in the iframe context
const project = await eda.dmt_Project.getCurrentProjectInfo();
```

**Rule:** In EasyEDA extensions, whether code runs in the main context or inside an iframe created by `sys_IFrame`, always access the API through `eda.xxx` — never through `window.parent.eda` or any other parent frame accessor.

## Failure Handling Rules

When developing extensions, follow these rules:

| Situation | Action |
|-----------|--------|
| API method does not exist in docs | **Stop immediately** — inform the user the API doesn't exist |
| Signature uncertain after reading docs | **Stop generation** — return to query step and re-read |
| Forbidden browser API detected | **Auto-replace** with `eda.sys_*` alternative |
| Menu ID conflict | Add prefix to differentiate (e.g., `my-plugin-home`, `my-plugin-sch`) |
| Permission blocked | Inform user — may require different EDA edition or license |

**Critical:** Never guess an API signature. If `references/classes/` doesn't document it, it doesn't exist for your use case.

## Workflow for AI Agent

When the user asks you to write or fix EasyEDA extension code:

1. **Understand the task** — What domain? (PCB/SCH/LIB/Panel/Project)
2. **Look up API** — Read relevant class docs from `references/`
3. **Check types** — Read enum/interface docs for parameter types
4. **Verify document state** — Check project/document prerequisites in the code
5. **Write code** — Follow the usage rules above
6. **Validate** — Compare every call against the signature and remarks

When unsure about an API:
- Search `_quick-reference.md` for method names
- Read the specific class doc for detailed signatures and remarks
- Check interface docs for complex parameter types
