# EasyEDA API Quick Reference

> This file lists every class with its method/property signatures for fast AI lookup.
> See `docs/classes/<ClassName>.md` for parameters and return values.

## Global entry

```typescript
declare const eda: EDA;
```

Properties of the EDA class are the entry points of each module, e.g. `eda.dmt_Board`, `eda.pcb_PrimitiveLine`.

---

## DMT_Board

Document tree / Board management class

> Operations related to board management in the currently open project 工程树异步刷新；写操作或读取列表后得到旧数据时，先调用 [waitForReady](classes/DMT_Project.md) 等待后重试

```typescript
class DMT_Board
```

- **copyboard**: `function copyBoard(sourceBoardName: string): Promise<string | undefined>;`
- **createboard**: `function createBoard(schematicUuid?: string, pcbUuid?: string): Promise<string | undefined>;`
- **deleteboard**: `function deleteBoard(boardName: string): Promise<boolean>;`
- **getallboardsinfo**: `function getAllBoardsInfo(): Promise<Array<IDMT_BoardItem>>;`
- **getboardinfo**: `function getBoardInfo(boardName: string): Promise<IDMT_BoardItem | undefined>;`
- **getcurrentboardinfo**: `function getCurrentBoardInfo(): Promise<IDMT_BoardItem | undefined>;`
- **modifyboardname**: `function modifyBoardName(originalBoardName: string, boardName: string): Promise<boolean>;`

---

## DMT_EditorControl

Document tree / Editor control class

> Here the editor control is based on the sheets under the currently open engineering design. Any other `documentUuid` will be considered a non-existent document page

```typescript
class DMT_EditorControl
```

- **activatedocument**: `function activateDocument(tabId: string): Promise<boolean>;`
- **activatesplitscreen**: `function activateSplitScreen(splitScreenId: string): Promise<boolean>;`
- **closedocument**: `function closeDocument(tabId: string): Promise<boolean>;`
- **createsplitscreen**: `function createSplitScreen( 	splitScreenType: EDMT_EditorSplitScreenDirection, 	tabId: string, ): Promise<IDMT_CreateSplitScreenResult | undefined>;`
- **generateindicatormarkers**: `function generateIndicatorMarkers( 	markers: Array<IDMT_IndicatorMarkerShape>, 	color?: IDMT_IndicatorMarkerColor, 	lineWidth?: number, 	zoom?: boolean, 	tabId?: string, ): Promise<boolean>;`
- **getcurrentrenderedareaimage**: `function getCurrentRenderedAreaImage(tabId?: string): Promise<Blob | undefined>;`
- **getdocumentreadystate**: `function getDocumentReadyState(documentUuidOrTabId: string): Promise<EDMT_ProjectReadyState>;`
- **getsplitscreenidbytabid**: `function getSplitScreenIdByTabId(tabId: string): Promise<string | undefined>;`
- **getsplitscreentree**: `function getSplitScreenTree(): Promise<IDMT_EditorSplitScreenItem | undefined>;`
- **gettabsbysplitscreenid**: `function getTabsBySplitScreenId(splitScreenId: string): Promise<Array<IDMT_EditorTabItem>>;`
- **mergealldocumentfromsplitscreen**: `function mergeAllDocumentFromSplitScreen(): Promise<boolean>;`
- **movedocumenttosplitscreen**: `function moveDocumentToSplitScreen(tabId: string, splitScreenId: string): Promise<boolean>;`
- **opendocument**: `function openDocument(documentUuid: string, splitScreenId?: string): Promise<string | undefined>;`
- **openlibrarydocument**: `function openLibraryDocument( 	libraryUuid: string, 	libraryType: ELIB_LibraryType.SYMBOL | ELIB_LibraryType.FOOTPRINT, 	uuid: string, 	splitScreenId?: string, ): Promise<string | undefined>;`
- **openpcb2dpreview**: `function openPcb2DPreview(tabId?: string, splitScreenId?: string): Promise<string | undefined>;`
- **openpcb3dpreview**: `function openPcb3DPreview(tabId?: string, splitScreenId?: string): Promise<string | undefined>;`
- **removeindicatormarkers**: `function removeIndicatorMarkers(tabId?: string): Promise<boolean>;`
- **tilealldocumenttosplitscreen**: `function tileAllDocumentToSplitScreen(): Promise<boolean>;`
- **waitfordocumentready**: `function waitForDocumentReady(documentUuidOrTabId: string, timeoutMs?: number): Promise<boolean>;`
- **zoomto**: `function zoomTo( 	x?: number, 	y?: number, 	scaleRatio?: number, 	tabId?: string, ): Promise<IDMT_ViewportBounds | false>;`
- **zoomtoallprimitives**: `function zoomToAllPrimitives(tabId?: string): Promise<IDMT_ViewportBounds | false>;`
- **zoomtoregion**: `function zoomToRegion( 	left: number, 	right: number, 	top: number, 	bottom: number, 	tabId?: string, ): Promise<boolean>;`
- **zoomtoselectedprimitives**: `function zoomToSelectedPrimitives(tabId?: string): Promise<IDMT_ViewportBounds | false>;`

---

## DMT_Event

Document tree / event class

> Register an event callback

```typescript
class DMT_Event
```

- **addeditortabeventlistener**: `function addEditorTabEventListener( 	id: string, 	eventType: 'all' | EDMT_EditorTabEventType, 	callFn: ( 		eventType: EDMT_EditorTabEventType, 		props: { documentType: EDMT_EditorDocumentType; title: string; tabId: string }, 	) => void | Promise<void>, 	onlyOnce?: boolean, ): void;`
- **iseventlisteneralreadyexist**: `function isEventListenerAlreadyExist(id: string): boolean;`
- **removeeventlistener**: `function removeEventListener(id: string): boolean;`

---

## DMT_Folder

Document tree / Folder class

> 本类接口仅在 \*\*在线模式\*\* 下可用，客户端半离线 / 全离线环境下调用将失败 工程树异步刷新；写操作或读取列表后得到旧数据时，先调用 [waitForReady](classes/DMT_Project.md) 等待后重试

```typescript
class DMT_Folder
```

- **createfolder**: `function createFolder( 	folderName: string, 	teamUuid: string, 	parentFolderUuid?: string, 	description?: string, ): Promise<string | undefined>;`
- **deletefolder**: `function deleteFolder(teamUuid: string, folderUuid: string): Promise<boolean>;`
- **getallfoldersuuid**: `function getAllFoldersUuid(teamUuid: string): Promise<Array<string>>;`
- **getfolderinfo**: `function getFolderInfo(teamUuid: string, folderUuid: string): Promise<IDMT_FolderItem | undefined>;`
- **modifyfolderdescription**: `function modifyFolderDescription( 	teamUuid: string, 	folderUuid: string, 	description?: string, ): Promise<boolean>;`
- **modifyfoldername**: `function modifyFolderName( 	teamUuid: string, 	folderUuid: string, 	folderName: string, ): Promise<boolean>;`
- **movefoldertofolder**: `function moveFolderToFolder( 	teamUuid: string, 	folderUuid: string, 	parentFolderUuid?: string, ): Promise<boolean>;`

---

## DMT_Panel

Document tree / Panel management class

> Operations related to panel management in the currently open project 工程树异步刷新；写操作或读取列表后得到旧数据时，先调用 [waitForReady](classes/DMT_Project.md) 等待后重试

```typescript
class DMT_Panel
```

- **copypanel**: `function copyPanel(panelUuid: string): Promise<string | undefined>;`
- **createpanel**: `function createPanel(): Promise<string | undefined>;`
- **deletepanel**: `function deletePanel(panelUuid: string): Promise<boolean>;`
- **getallpanelsinfo**: `function getAllPanelsInfo(): Promise<Array<IDMT_PanelItem>>;`
- **getcurrentpanelinfo**: `function getCurrentPanelInfo(): Promise<IDMT_PanelItem | undefined>;`
- **getpanelinfo**: `function getPanelInfo(panelUuid: string): Promise<IDMT_PanelItem | undefined>;`
- **modifypanelname**: `function modifyPanelName(panelUuid: string, panelName: string): Promise<boolean>;`

---

## DMT_Pcb

Document tree / PCB management class

> Operations related to PCB management in the currently open project 工程树异步刷新；写操作或读取列表后得到旧数据时，先调用 [waitForReady](classes/DMT_Project.md) 等待后重试

```typescript
class DMT_Pcb
```

- **copypcb**: `function copyPcb(pcbUuid: string, boardName?: string): Promise<string | undefined>;`
- **createpcb**: `function createPcb(boardName?: string): Promise<string | undefined>;`
- **deletepcb**: `function deletePcb(pcbUuid: string): Promise<boolean>;`
- **getallpcbsinfo**: `function getAllPcbsInfo(): Promise<Array<IDMT_PcbItem>>;`
- **getcurrentpcbinfo**: `function getCurrentPcbInfo(): Promise<IDMT_PcbItem | undefined>;`
- **getpcbinfo**: `function getPcbInfo(pcbUuid: string): Promise<IDMT_PcbItem | undefined>;`
- **modifypcbname**: `function modifyPcbName(pcbUuid: string, pcbName: string): Promise<boolean>;`

---

## DMT_Project

Document tree / Project management class

```typescript
class DMT_Project
```

- **createproject**: `function createProject( 	projectFriendlyName: string, 	projectName?: string, 	teamUuid?: string, 	folderUuid?: string, 	description?: string, 	collaborationMode?: EDMT_ProjectCollaborationMode, 	fileFormat?: EDMT_ProjectFileFormat, ): Promise<string | undefined>;`
- **getallprojectsuuid**: `function getAllProjectsUuid( 	teamUuid?: string, 	folderUuid?: string, 	workspaceUuid?: string, ): Promise<Array<string>>;`
- **getcurrentprojectinfo**: `function getCurrentProjectInfo(): Promise<IDMT_ProjectItem | undefined>;`
- **getprojectinfo**: `function getProjectInfo(projectUuid: string): Promise<IDMT_BriefProjectItem | undefined>;`
- **getreadystate**: `function getReadyState(projectUuid?: string): Promise<EDMT_ProjectReadyState>;`
- **moveprojecttofolder**: `function moveProjectToFolder(projectUuid: string, folderUuid?: string): Promise<boolean>;`
- **openproject**: `function openProject(projectUuid: string): Promise<boolean>;`
- **waitforready**: `function waitForReady(projectUuid?: string, timeoutMs?: number): Promise<boolean>;`

---

## DMT_Schematic

Document tree / Schematic management class

> Operations related to schematic management in the currently open project

```typescript
class DMT_Schematic
```

- **copyschematic**: `function copySchematic(schematicUuid: string, boardName?: string): Promise<string | undefined>;`
- **copyschematicpage**: `function copySchematicPage( 	schematicPageUuid: string, 	schematicUuid?: string, ): Promise<string | undefined>;`
- **createschematic**: `function createSchematic(boardName?: string): Promise<string | undefined>;`
- **createschematicpage**: `function createSchematicPage(schematicUuid: string): Promise<string | undefined>;`
- **deleteschematic**: `function deleteSchematic(schematicUuid: string): Promise<boolean>;`
- **deleteschematicpage**: `function deleteSchematicPage(schematicPageUuid: string): Promise<boolean>;`
- **getallschematicpagesinfo**: `function getAllSchematicPagesInfo(): Promise<Array<IDMT_SchematicPageItem>>;`
- **getallschematicsinfo**: `function getAllSchematicsInfo(): Promise<Array<IDMT_SchematicItem>>;`
- **getcurrentschematicallschematicpagesinfo**: `function getCurrentSchematicAllSchematicPagesInfo(): Promise<Array<IDMT_SchematicPageItem>>;`
- **getcurrentschematicinfo**: `function getCurrentSchematicInfo(): Promise<IDMT_SchematicItem | undefined>;`
- **getcurrentschematicpageinfo**: `function getCurrentSchematicPageInfo(): Promise<IDMT_SchematicPageItem | undefined>;`
- **getschematicinfo**: `function getSchematicInfo(schematicUuid: string): Promise<IDMT_SchematicItem | undefined>;`
- **getschematicpageinfo**: `function getSchematicPageInfo( 	schematicPageUuid: string, ): Promise<IDMT_SchematicPageItem | undefined>;`
- **modifyschematicname**: `function modifySchematicName(schematicUuid: string, schematicName: string): Promise<boolean>;`
- **modifyschematicpagename**: `function modifySchematicPageName( 	schematicPageUuid: string, 	schematicPageName: string, ): Promise<boolean>;`
- **modifyschematicpagetitleblock**: `function modifySchematicPageTitleBlock( 	showTitleBlock?: boolean, 	titleBlockData?: Record<string, IDMT_SchematicPageTitleBlockItem>, ): Promise<boolean>;`
- **reorderschematicpages**: `function reorderSchematicPages( 	schematicUuid: string, 	schematicPageItemsArray: Array<IDMT_SchematicPageItem>, ): Promise<boolean>;`

---

## DMT_SelectControl

Document tree / selection control class

> Query and control of the selection focus in the document tree

```typescript
class DMT_SelectControl
```

- **getcurrentdocumentinfo**: `function getCurrentDocumentInfo(): Promise<IDMT_EditorDocumentItem | undefined>;`

---

## DMT_SourceBoard

文档树 / 源数据板子类

> 按名称寻址操作工程源数据的板子，不依赖前端已打开对应工程； 板子是一对「原理图 + PCB」文档的组合，创建原理图时可通过 `boardName` 指定归属板 \*\*当前为占位实现\*\*：所有方法均返回 [NOT\_IMPLEMENTED](enums/ESCH_SourceErrorCode.md)； 方法 JSDoc 中列出的业务错误码是未来实现目标，当前不会返回 本类接口是强制异步落盘的：调用返回并不表示数据已落盘生效， 紧接着调用其它接口（尤其是读取类）可能拿到尚未更新的数据

```typescript
class DMT_SourceBoard
```


---

## DMT_SourcePcb

文档树 / 源数据 PCB 类

> 按名称寻址操作工程源数据的 PCB，不依赖前端已打开的 PCB \*\*当前为占位实现\*\*：所有方法均返回 [NOT\_IMPLEMENTED](enums/ESCH_SourceErrorCode.md)； 方法 JSDoc 中列出的业务错误码是未来实现目标，当前不会返回 本类接口是强制异步落盘的：调用返回并不表示数据已落盘生效， 紧接着调用其它接口（尤其是读取类）可能拿到尚未更新的数据

```typescript
class DMT_SourcePcb
```


---

## DMT_SourceProject

文档树 / 源数据工程类

> 按数据标识直接操作工程源数据，虚拟打开工程后即可针对其下具体文档进行操作，不依赖前端是否已打开该工程 \*\*当前为占位实现\*\*：所有方法均返回 [NOT\_IMPLEMENTED](enums/ESCH_SourceErrorCode.md)； 方法 JSDoc 中列出的业务错误码是未来实现目标，当前不会返回 本类接口是强制异步落盘的：调用返回并不表示数据已落盘生效， 紧接着调用其它接口（尤其是读取类）可能拿到尚未更新的数据

```typescript
class DMT_SourceProject
```


---

## DMT_SourceSchematic

文档树 / 源数据原理图类

> 按名称寻址操作工程源数据的原理图与图页属性，不依赖当前打开的图页 \*\*当前为占位实现\*\*：所有方法均返回 [NOT\_IMPLEMENTED](enums/ESCH_SourceErrorCode.md)； 方法 JSDoc 中列出的业务错误码是未来实现目标，当前不会返回 本类接口是强制异步落盘的：调用返回并不表示数据已落盘生效， 紧接着调用其它接口（尤其是读取类）可能拿到尚未更新的数据

```typescript
class DMT_SourceSchematic
```


---

## DMT_Team

Document tree / Team class

> 本类接口仅在 \*\*在线模式\*\* 下可用，客户端半离线 / 全离线环境下调用将失败

```typescript
class DMT_Team
```

- **getallinvolvedteaminfo**: `function getAllInvolvedTeamInfo(): Promise<Array<IDMT_TeamItem>>;`
- **getallteamsinfo**: `function getAllTeamsInfo(): Promise<Array<IDMT_TeamItem>>;`
- **getcurrentteaminfo**: `function getCurrentTeamInfo(): Promise<IDMT_TeamItem | undefined>;`

---

## DMT_Workspace

Document tree / Workspace class

> 本类接口仅在 \*\*在线模式\*\* 下可用，客户端半离线 / 全离线环境下调用将失败

```typescript
class DMT_Workspace
```

- **getallworkspacesinfo**: `function getAllWorkspacesInfo(): Promise<Array<IDMT_WorkspaceItem>>;`
- **getcurrentworkspaceinfo**: `function getCurrentWorkspaceInfo(): Promise<IDMT_WorkspaceItem | undefined>;`
- **getworkspacetree**: `function getWorkspaceTree(workspaceUuid?: string): Promise<IDMT_WorkspaceTreeItem | undefined>;`
- **toggletoworkspace**: `function toggleToWorkspace(workspaceUuid?: string): Promise<boolean>;`

---

## EDA

EasyEDA Pro user API interface

```typescript
eda: EDA;
```

- **dmt_board**: `function dmt_Board: DMT_Board;`
- **dmt_editorcontrol**: `function dmt_EditorControl: DMT_EditorControl;`
- **dmt_event**: `function dmt_Event: DMT_Event;`
- **dmt_folder**: `function dmt_Folder: DMT_Folder;`
- **dmt_panel**: `function dmt_Panel: DMT_Panel;`
- **dmt_pcb**: `function dmt_Pcb: DMT_Pcb;`
- **dmt_project**: `function dmt_Project: DMT_Project;`
- **dmt_schematic**: `function dmt_Schematic: DMT_Schematic;`
- **dmt_selectcontrol**: `function dmt_SelectControl: DMT_SelectControl;`
- **dmt_sourceboard**: `function dmt_SourceBoard: DMT_SourceBoard;`
- **dmt_sourcepcb**: `function dmt_SourcePcb: DMT_SourcePcb;`
- **dmt_sourceproject**: `function dmt_SourceProject: DMT_SourceProject;`
- **dmt_sourceschematic**: `function dmt_SourceSchematic: DMT_SourceSchematic;`
- **dmt_team**: `function dmt_Team: DMT_Team;`
- **dmt_workspace**: `function dmt_Workspace: DMT_Workspace;`
- **lib_3dmodel**: `function lib_3DModel: LIB_3DModel;`
- **lib_cbb**: `function lib_Cbb: LIB_Cbb;`
- **lib_classification**: `function lib_Classification: LIB_Classification;`
- **lib_device**: `function lib_Device: LIB_Device;`
- **lib_footprint**: `function lib_Footprint: LIB_Footprint;`
- **lib_librarieslist**: `function lib_LibrariesList: LIB_LibrariesList;`
- **lib_panellibrary**: `function lib_PanelLibrary: LIB_PanelLibrary;`
- **lib_selectcontrol**: `function lib_SelectControl: LIB_SelectControl;`
- **lib_simulationmodel**: `function lib_SimulationModel: LIB_SimulationModel;`
- **lib_symbol**: `function lib_Symbol: LIB_Symbol;`
- **pcb_3dpreview**: `function pcb_3DPreview: PCB_3DPreview;`
- **pcb_document**: `function pcb_Document: PCB_Document;`
- **pcb_drc**: `function pcb_Drc: PCB_Drc;`
- **pcb_event**: `function pcb_Event: PCB_Event;`
- **pcb_imagetool**: `function pcb_ImageTool: PCB_ImageTool;`
- **pcb_layer**: `function pcb_Layer: PCB_Layer;`
- **pcb_manufacturedata**: `function pcb_ManufactureData: PCB_ManufactureData;`
- **pcb_mathpolygon**: `function pcb_MathPolygon: PCB_MathPolygon;`
- **pcb_net**: `function pcb_Net: PCB_Net;`
- **pcb_primitive**: `function pcb_Primitive: PCB_Primitive;`
- **pcb_primitivearc**: `function pcb_PrimitiveArc: PCB_PrimitiveArc;`
- **pcb_primitiveattribute**: `function pcb_PrimitiveAttribute: PCB_PrimitiveAttribute;`
- **pcb_primitivecomponent**: `function pcb_PrimitiveComponent: PCB_PrimitiveComponent;`
- **pcb_primitivedimension**: `function pcb_PrimitiveDimension: PCB_PrimitiveDimension;`
- **pcb_primitivefill**: `function pcb_PrimitiveFill: PCB_PrimitiveFill;`
- **pcb_primitiveimage**: `function pcb_PrimitiveImage: PCB_PrimitiveImage;`
- **pcb_primitiveline**: `function pcb_PrimitiveLine: PCB_PrimitiveLine;`
- **pcb_primitiveobject**: `function pcb_PrimitiveObject: PCB_PrimitiveObject;`
- **pcb_primitivepad**: `function pcb_PrimitivePad: PCB_PrimitivePad;`
- **pcb_primitivepolyline**: `function pcb_PrimitivePolyline: PCB_PrimitivePolyline;`
- **pcb_primitivepour**: `function pcb_PrimitivePour: PCB_PrimitivePour;`
- **pcb_primitivepoured**: `function pcb_PrimitivePoured: PCB_PrimitivePoured;`
- **pcb_primitiveregion**: `function pcb_PrimitiveRegion: PCB_PrimitiveRegion;`
- **pcb_primitivestring**: `function pcb_PrimitiveString: PCB_PrimitiveString;`
- **pcb_primitivevia**: `function pcb_PrimitiveVia: PCB_PrimitiveVia;`
- **pcb_raytracerengine**: `function pcb_RayTracerEngine: PCB_RayTracerEngine;`
- **pcb_rightclickmenu**: `function pcb_RightClickMenu: PCB_RightClickMenu;`
- **pcb_selectcontrol**: `function pcb_SelectControl: PCB_SelectControl;`
- **pcb_sourceprimitivecomponent**: `function pcb_SourcePrimitiveComponent: PCB_SourcePrimitiveComponent;`
- **pcb_tool**: `function pcb_Tool: PCB_Tool;`
- **pnl_combination**: `function pnl_Combination: PNL_Combination;`
- **pnl_document**: `function pnl_Document: PNL_Document;`
- **pnl_drc**: `function pnl_Drc: PNL_Drc;`
- **pnl_editcontrol**: `function pnl_EditControl: PNL_EditControl;`
- **pnl_event**: `function pnl_Event: PNL_Event;`
- **pnl_import**: `function pnl_Import: PNL_Import;`
- **pnl_layer**: `function pnl_Layer: PNL_Layer;`
- **pnl_manufacturedata**: `function pnl_ManufactureData: PNL_ManufactureData;`
- **pnl_primitive**: `function pnl_Primitive: PNL_Primitive;`
- **pnl_primitivearc**: `function pnl_PrimitiveArc: PNL_PrimitiveArc;`
- **pnl_primitiveauxiliaryline**: `function pnl_PrimitiveAuxiliaryLine: PNL_PrimitiveAuxiliaryLine;`
- **pnl_primitiveauxiliarypoint**: `function pnl_PrimitiveAuxiliaryPoint: PNL_PrimitiveAuxiliaryPoint;`
- **pnl_primitivedimension**: `function pnl_PrimitiveDimension: PNL_PrimitiveDimension;`
- **pnl_primitiveellipse**: `function pnl_PrimitiveEllipse: PNL_PrimitiveEllipse;`
- **pnl_primitiveimage**: `function pnl_PrimitiveImage: PNL_PrimitiveImage;`
- **pnl_primitivepath**: `function pnl_PrimitivePath: PNL_PrimitivePath;`
- **pnl_primitiverectangle**: `function pnl_PrimitiveRectangle: PNL_PrimitiveRectangle;`
- **pnl_primitivetext**: `function pnl_PrimitiveText: PNL_PrimitiveText;`
- **pnl_selectcontrol**: `function pnl_SelectControl: PNL_SelectControl;`
- **sch_document**: `function sch_Document: SCH_Document;`
- **sch_drc**: `function sch_Drc: SCH_Drc;`
- **sch_event**: `function sch_Event: SCH_Event;`
- **sch_manufacturedata**: `function sch_ManufactureData: SCH_ManufactureData;`
- **sch_net**: `function sch_Net: SCH_Net;`
- **sch_netlist**: `function sch_Netlist: SCH_Netlist;`
- **sch_primitive**: `function sch_Primitive: SCH_Primitive;`
- **sch_primitivearc**: `function sch_PrimitiveArc: SCH_PrimitiveArc;`
- **sch_primitiveattribute**: `function sch_PrimitiveAttribute: SCH_PrimitiveAttribute;`
- **sch_primitivebus**: `function sch_PrimitiveBus: SCH_PrimitiveBus;`
- **sch_primitivecircle**: `function sch_PrimitiveCircle: SCH_PrimitiveCircle;`
- **sch_primitivecomponent**: `function sch_PrimitiveComponent: SCH_PrimitiveComponent;`
- **sch_primitivegenericport**: `function sch_PrimitiveGenericPort: SCH_PrimitiveGenericPort;`
- **sch_primitiveobject**: `function sch_PrimitiveObject: SCH_PrimitiveObject;`
- **sch_primitivepin**: `function sch_PrimitivePin: SCH_PrimitivePin;`
- **sch_primitivepolygon**: `function sch_PrimitivePolygon: SCH_PrimitivePolygon;`
- **sch_primitiverectangle**: `function sch_PrimitiveRectangle: SCH_PrimitiveRectangle;`
- **sch_primitivetext**: `function sch_PrimitiveText: SCH_PrimitiveText;`
- **sch_primitivewire**: `function sch_PrimitiveWire: SCH_PrimitiveWire;`
- **sch_rightclickmenu**: `function sch_RightClickMenu: SCH_RightClickMenu;`
- **sch_selectcontrol**: `function sch_SelectControl: SCH_SelectControl;`
- **sch_simulationengine**: `function sch_SimulationEngine: SCH_SimulationEngine;`
- **sch_sourcedocument**: `function sch_SourceDocument: SCH_SourceDocument;`
- **sch_sourcedrc**: `function sch_SourceDrc: SCH_SourceDrc;`
- **sch_sourcenet**: `function sch_SourceNet: SCH_SourceNet;`
- **sch_sourcenetlist**: `function sch_SourceNetlist: SCH_SourceNetlist;`
- **sch_sourcepin**: `function sch_SourcePin: SCH_SourcePin;`
- **sch_sourceprimitivearc**: `function sch_SourcePrimitiveArc: SCH_SourcePrimitiveArc;`
- **sch_sourceprimitiveattribute**: `function sch_SourcePrimitiveAttribute: SCH_SourcePrimitiveAttribute;`
- **sch_sourceprimitivecircle**: `function sch_SourcePrimitiveCircle: SCH_SourcePrimitiveCircle;`
- **sch_sourceprimitivecomponent**: `function sch_SourcePrimitiveComponent: SCH_SourcePrimitiveComponent;`
- **sch_sourceprimitivepolygon**: `function sch_SourcePrimitivePolygon: SCH_SourcePrimitivePolygon;`
- **sch_sourceprimitiverectangle**: `function sch_SourcePrimitiveRectangle: SCH_SourcePrimitiveRectangle;`
- **sch_sourceprimitivetext**: `function sch_SourcePrimitiveText: SCH_SourcePrimitiveText;`
- **sch_sourceprimitivewire**: `function sch_SourcePrimitiveWire: SCH_SourcePrimitiveWire;`
- **sch_utils**: `function sch_Utils: SCH_Utils;`
- **sys_clienturl**: `function sys_ClientUrl: SYS_ClientUrl;`
- **sys_dialog**: `function sys_Dialog: SYS_Dialog;`
- **sys_environment**: `function sys_Environment: SYS_Environment;`
- **sys_event**: `function sys_Event: SYS_Event;`
- **sys_externalapi**: `function sys_ExternalApi: SYS_ExternalApi;`
- **sys_filemanager**: `function sys_FileManager: SYS_FileManager;`
- **sys_filesystem**: `function sys_FileSystem: SYS_FileSystem;`
- **sys_fontmanager**: `function sys_FontManager: SYS_FontManager;`
- **sys_formatconversion**: `function sys_FormatConversion: SYS_FormatConversion;`
- **sys_headermenu**: `function sys_HeaderMenu: SYS_HeaderMenu;`
- **sys_help**: `function sys_Help: SYS_Help;`
- **sys_i18n**: `function sys_I18n: SYS_I18n;`
- **sys_iframe**: `function sys_IFrame: SYS_IFrame;`
- **sys_loadingandprogressbar**: `function sys_LoadingAndProgressBar: SYS_LoadingAndProgressBar;`
- **sys_log**: `function sys_Log: SYS_Log;`
- **sys_math**: `function sys_Math: SYS_Math;`
- **sys_message**: `function sys_Message: SYS_Message;`
- **sys_messagebox**: `function sys_MessageBox: SYS_MessageBox;`
- **sys_messagebus**: `function sys_MessageBus: SYS_MessageBus;`
- **sys_panelcontrol**: `function sys_PanelControl: SYS_PanelControl;`
- **sys_rightclickmenu**: `function sys_RightClickMenu: SYS_RightClickMenu;`
- **sys_setting**: `function sys_Setting: SYS_Setting;`
- **sys_shortcutkey**: `function sys_ShortcutKey: SYS_ShortcutKey;`
- **sys_storage**: `function sys_Storage: SYS_Storage;`
- **sys_timer**: `function sys_Timer: SYS_Timer;`
- **sys_toastmessage**: `function sys_ToastMessage: SYS_ToastMessage;`
- **sys_tool**: `function sys_Tool: SYS_Tool;`
- **sys_unit**: `function sys_Unit: SYS_Unit;`
- **sys_websocket**: `function sys_WebSocket: SYS_WebSocket;`
- **sys_window**: `function sys_Window: SYS_Window;`

---

## IPCB_ComplexPolygon

Complex polygon

> developer.mozilla.org/zh-CN/docs/Web/SVG/Attribute/fill-rule \| fill-rule} to combine them to achieve Boolean operations on polygons.

```typescript
class IPCB_ComplexPolygon
```

- **addsource**: `function addSource( 	complexPolygon: 		| TPCB_PolygonSourceArray 		| Array<TPCB_PolygonSourceArray> 		| IPCB_Polygon 		| Array<IPCB_Polygon>, ): IPCB_ComplexPolygon;`
- **getcenter**: `function getCenter(): Promise<ISYS_MathPoint>;`
- **getsource**: `function getSource(): TPCB_PolygonSourceArray | Array<TPCB_PolygonSourceArray>;`
- **getsourcestrictcomplex**: `function getSourceStrictComplex(): Array<TPCB_PolygonSourceArray>;`
- **topolygon**: `function toPolygon(): Array<IPCB_Polygon>;`

---

## IPCB_Polygon

Single polygon

```typescript
class IPCB_Polygon
```

- **discretize**: `function discretize(options?: IPCB_DiscretizeOptions): Promise<Array<IPCB_DiscretizedPoint> | null>;`
- **getcenter**: `function getCenter(): Promise<ISYS_MathPoint>;`
- **getsource**: `function getSource(): TPCB_PolygonSourceArray;`

---

## IPCB_PrimitiveArc

Arc line primitive

> Both lines and arc lines are wires, corresponding to the line traces and arc traces on the canvas

```typescript
class IPCB_PrimitiveArc implements IPCB_Primitive
```

- **done**: `function done(): Promise<IPCB_PrimitiveArc>;`
- **getadjacentprimitives**: `function getAdjacentPrimitives(): Promise< 	Array<IPCB_PrimitiveLine | IPCB_PrimitiveVia | IPCB_PrimitiveArc> >;`
- **getentiretrack**: `function getEntireTrack(includeVias: false): Promise<Array<IPCB_PrimitiveLine | IPCB_PrimitiveArc>>;`
- **getentiretrack_1**: `function getEntireTrack( 	includeVias: true, ): Promise<Array<IPCB_PrimitiveLine | IPCB_PrimitiveArc | IPCB_PrimitiveVia>>;`
- **getstate_arcangle**: `function getState_ArcAngle(): number;`
- **getstate_endx**: `function getState_EndX(): number;`
- **getstate_endy**: `function getState_EndY(): number;`
- **getstate_interactivemode**: `function getState_InteractiveMode(): EPCB_PrimitiveArcInteractiveMode;`
- **getstate_layer**: `function getState_Layer(): TPCB_LayersOfLine;`
- **getstate_linewidth**: `function getState_LineWidth(): number;`
- **getstate_net**: `function getState_Net(): string;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivelock**: `function getState_PrimitiveLock(): boolean;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPCB_PrimitiveType;`
- **getstate_startx**: `function getState_StartX(): number;`
- **getstate_starty**: `function getState_StartY(): number;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<IPCB_PrimitiveArc>;`
- **setstate_arcangle**: `function setState_ArcAngle(arcAngle: number): IPCB_PrimitiveArc;`
- **setstate_endx**: `function setState_EndX(endX: number): IPCB_PrimitiveArc;`
- **setstate_endy**: `function setState_EndY(endY: number): IPCB_PrimitiveArc;`
- **setstate_interactivemode**: `function setState_InteractiveMode( 	interactiveMode: EPCB_PrimitiveArcInteractiveMode, ): IPCB_PrimitiveArc;`
- **setstate_layer**: `function setState_Layer(layer: TPCB_LayersOfLine): IPCB_PrimitiveArc;`
- **setstate_linewidth**: `function setState_LineWidth(lineWidth: number): IPCB_PrimitiveArc;`
- **setstate_net**: `function setState_Net(net: string): IPCB_PrimitiveArc;`
- **setstate_primitivelock**: `function setState_PrimitiveLock(primitiveLock: boolean): IPCB_PrimitiveArc;`
- **setstate_startx**: `function setState_StartX(startX: number): IPCB_PrimitiveArc;`
- **setstate_starty**: `function setState_StartY(startY: number): IPCB_PrimitiveArc;`
- **toasync**: `function toAsync(): IPCB_PrimitiveArc;`
- **tosync**: `function toSync(): IPCB_PrimitiveArc;`

---

## IPCB_PrimitiveAttribute

Property primitive

```typescript
class IPCB_PrimitiveAttribute implements IPCB_Primitive
```

- **_constructor_**: `function constructor( 	layer: TPCB_LayersOfImage, 	x: number | null, 	y: number | null, 	key: string, 	value: string, 	keyVisible: boolean, 	valueVisible: boolean, 	fontFamily: string, 	fontSize: number, 	lineWidth: number, 	alignMode: EPCB_PrimitiveStringAlignMode, 	rotation: number, 	reverse: boolean, 	expansion: number, 	mirror: boolean, 	primitiveLock: boolean, 	primitiveId: string, 	parentPrimitiveId: string, );`
- **done**: `function done(): Promise<IPCB_PrimitiveAttribute>;`
- **getstate_alignmode**: `function getState_AlignMode(): EPCB_PrimitiveStringAlignMode;`
- **getstate_expansion**: `function getState_Expansion(): number;`
- **getstate_fontfamily**: `function getState_FontFamily(): string;`
- **getstate_fontsize**: `function getState_FontSize(): number;`
- **getstate_key**: `function getState_Key(): string;`
- **getstate_keyvisible**: `function getState_KeyVisible(): boolean;`
- **getstate_layer**: `function getState_Layer(): TPCB_LayersOfImage;`
- **getstate_linewidth**: `function getState_LineWidth(): number;`
- **getstate_mirror**: `function getState_Mirror(): boolean;`
- **getstate_parentprimitiveid**: `function getState_ParentPrimitiveId(): string;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivelock**: `function getState_PrimitiveLock(): boolean;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPCB_PrimitiveType;`
- **getstate_reverse**: `function getState_Reverse(): boolean;`
- **getstate_rotation**: `function getState_Rotation(): number;`
- **getstate_value**: `function getState_Value(): string;`
- **getstate_valuevisible**: `function getState_ValueVisible(): boolean;`
- **getstate_x**: `function getState_X(): number | null;`
- **getstate_y**: `function getState_Y(): number | null;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<IPCB_PrimitiveAttribute>;`
- **setstate_alignmode**: `function setState_AlignMode(alignMode: EPCB_PrimitiveStringAlignMode): IPCB_PrimitiveAttribute;`
- **setstate_expansion**: `function setState_Expansion(expansion: number): IPCB_PrimitiveAttribute;`
- **setstate_fontfamily**: `function setState_FontFamily(fontFamily: string): IPCB_PrimitiveAttribute;`
- **setstate_fontsize**: `function setState_FontSize(fontSize: number): IPCB_PrimitiveAttribute;`
- **setstate_key**: `function setState_Key(key: string): IPCB_PrimitiveAttribute;`
- **setstate_keyvisible**: `function setState_KeyVisible(keyVisible: boolean): IPCB_PrimitiveAttribute;`
- **setstate_layer**: `function setState_Layer(layer: TPCB_LayersOfImage): IPCB_PrimitiveAttribute;`
- **setstate_linewidth**: `function setState_LineWidth(lineWidth: number): IPCB_PrimitiveAttribute;`
- **setstate_mirror**: `function setState_Mirror(mirror: boolean): IPCB_PrimitiveAttribute;`
- **setstate_primitivelock**: `function setState_PrimitiveLock(primitiveLock: boolean): IPCB_PrimitiveAttribute;`
- **setstate_reverse**: `function setState_Reverse(reverse: boolean): IPCB_PrimitiveAttribute;`
- **setstate_rotation**: `function setState_Rotation(rotation: number): IPCB_PrimitiveAttribute;`
- **setstate_value**: `function setState_Value(value: string): IPCB_PrimitiveAttribute;`
- **setstate_valuevisible**: `function setState_ValueVisible(valueVisible: boolean): IPCB_PrimitiveAttribute;`
- **setstate_x**: `function setState_X(x: number): IPCB_PrimitiveAttribute;`
- **setstate_y**: `function setState_Y(y: number): IPCB_PrimitiveAttribute;`
- **toasync**: `function toAsync(): IPCB_PrimitiveAttribute;`
- **tosync**: `function toSync(): IPCB_PrimitiveAttribute;`

---

## IPCB_PrimitiveComponent

Device primitive

```typescript
class IPCB_PrimitiveComponent implements IPCB_Primitive
```

- **done**: `function done(): Promise<IPCB_PrimitiveComponent>;`
- **getallpins**: `function getAllPins(): Promise<Array<IPCB_PrimitiveComponentPad>>;`
- **getstate_addintobom**: `function getState_AddIntoBom(): boolean;`
- **getstate_component**: `function getState_Component(): IPCB_PrimitiveComponentLibraryItemInfo | undefined;`
- **getstate_designator**: `function getState_Designator(): string | undefined;`
- **getstate_footprint**: `function getState_Footprint(): IPCB_PrimitiveComponentLibraryItemInfo | undefined;`
- **getstate_layer**: `function getState_Layer(): TPCB_LayersOfComponent;`
- **getstate_manufacturer**: `function getState_Manufacturer(): string | undefined;`
- **getstate_manufacturerid**: `function getState_ManufacturerId(): string | undefined;`
- **getstate_model3d**: `function getState_Model3D(): IPCB_PrimitiveComponentLibraryItemInfo | undefined;`
- **getstate_name**: `function getState_Name(): string | undefined;`
- **getstate_otherproperty**: `function getState_OtherProperty(): Record<string, string | number | boolean> | undefined;`
- **getstate_pads**: `function getState_Pads(): Array<IPCB_PrimitiveComponentPadInfo> | undefined;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivelock**: `function getState_PrimitiveLock(): boolean;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPCB_PrimitiveType;`
- **getstate_rotation**: `function getState_Rotation(): number;`
- **getstate_supplier**: `function getState_Supplier(): string | undefined;`
- **getstate_supplierid**: `function getState_SupplierId(): string | undefined;`
- **getstate_uniqueid**: `function getState_UniqueId(): string | undefined;`
- **getstate_x**: `function getState_X(): number;`
- **getstate_y**: `function getState_Y(): number;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<IPCB_PrimitiveComponent>;`
- **setattribute**: `function setAttribute( 	key: string, 	value?: string | number | boolean, 	keyVisible?: boolean, 	valueVisible?: boolean, ): Promise<IPCB_PrimitiveAttribute>;`
- **setstate_addintobom**: `function setState_AddIntoBom(addIntoBom: boolean): IPCB_PrimitiveComponent;`
- **setstate_designator**: `function setState_Designator(designator: string | undefined): IPCB_PrimitiveComponent;`
- **setstate_layer**: `function setState_Layer(layer: TPCB_LayersOfComponent): IPCB_PrimitiveComponent;`
- **setstate_manufacturer**: `function setState_Manufacturer(manufacturer: string | undefined): IPCB_PrimitiveComponent;`
- **setstate_manufacturerid**: `function setState_ManufacturerId(manufacturerId: string | undefined): IPCB_PrimitiveComponent;`
- **setstate_name**: `function setState_Name(name: string | undefined): IPCB_PrimitiveComponent;`
- **setstate_otherproperty**: `function setState_OtherProperty( 	otherProperty: Record<string, string | number | boolean>, ): IPCB_PrimitiveComponent;`
- **setstate_primitivelock**: `function setState_PrimitiveLock(primitiveLock: boolean): IPCB_PrimitiveComponent;`
- **setstate_rotation**: `function setState_Rotation(rotation: number): IPCB_PrimitiveComponent;`
- **setstate_supplier**: `function setState_Supplier(supplier: string | undefined): IPCB_PrimitiveComponent;`
- **setstate_supplierid**: `function setState_SupplierId(supplierId: string | undefined): IPCB_PrimitiveComponent;`
- **setstate_uniqueid**: `function setState_UniqueId(uniqueId: string | undefined): IPCB_PrimitiveComponent;`
- **setstate_x**: `function setState_X(x: number): IPCB_PrimitiveComponent;`
- **setstate_y**: `function setState_Y(y: number): IPCB_PrimitiveComponent;`
- **toasync**: `function toAsync(): IPCB_PrimitiveComponent;`
- **tosync**: `function toSync(): IPCB_PrimitiveComponent;`

---

## IPCB_PrimitiveComponentPad

Device pad primitive

> A device pad primitive is a special primitive. It refers to the pad associated with a footprint on the PCB canvas You can only obtain a device pad primitive through [the getAllPinsByPrimitiveId method of the device class](classes/PCB_PrimitiveComponent.md) or [the getAllPads method of the device primitive](classes/IPCB_PrimitiveComponent.md)

```typescript
class IPCB_PrimitiveComponentPad extends IPCB_PrimitivePad
```

- **done**: `function done(): Promise<IPCB_PrimitiveComponentPad>;`
- **getconnectedprimitives**: `function getConnectedPrimitives( 	onlyCentreConnection: true, ): Promise<Array<IPCB_PrimitiveLine | IPCB_PrimitiveArc | IPCB_PrimitiveVia>>;`
- **getconnectedprimitives_1**: `function getConnectedPrimitives( 	onlyCentreConnection: false, ): Promise< 	Array< 		| IPCB_PrimitiveLine 		| IPCB_PrimitiveArc 		| IPCB_PrimitiveVia 		| IPCB_PrimitivePolyline 		| IPCB_PrimitiveFill 	> >;`
- **getstate_parentcomponentprimitiveid**: `function getState_ParentComponentPrimitiveId(): string;`
- **primitivetype**: `function readonly primitiveType: EPCB_PrimitiveType.COMPONENT_PAD;`
- **setstate_parentcomponentprimitiveid**: `function setState_ParentComponentPrimitiveId(): IPCB_PrimitiveComponentPad;`

---

## IPCB_PrimitiveDimension

Dimension primitive

```typescript
class IPCB_PrimitiveDimension implements IPCB_Primitive
```

- **done**: `function done(): Promise<IPCB_PrimitiveDimension>;`
- **getstate_coordinateset**: `function getState_CoordinateSet(): TPCB_PrimitiveDimensionCoordinateSet;`
- **getstate_dimensiontype**: `function getState_DimensionType(): EPCB_PrimitiveDimensionType;`
- **getstate_layer**: `function getState_Layer(): TPCB_LayersOfDimension;`
- **getstate_linewidth**: `function getState_LineWidth(): number;`
- **getstate_precision**: `function getState_Precision(): number;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivelock**: `function getState_PrimitiveLock(): boolean;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPCB_PrimitiveType;`
- **getstate_textfollow**: `function getState_TextFollow(): 0 | 1;`
- **getstate_unit**: `function getState_Unit(): 	ESYS_Unit.MILLIMETER | ESYS_Unit.CENTIMETER | ESYS_Unit.INCH | ESYS_Unit.MIL;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<IPCB_PrimitiveDimension>;`
- **setstate_coordinateset**: `function setState_CoordinateSet( 	coordinateSet: TPCB_PrimitiveDimensionCoordinateSet, ): IPCB_PrimitiveDimension;`
- **setstate_dimensiontype**: `function setState_DimensionType( 	dimensionType: EPCB_PrimitiveDimensionType, ): IPCB_PrimitiveDimension;`
- **setstate_layer**: `function setState_Layer(layer: TPCB_LayersOfDimension): IPCB_PrimitiveDimension;`
- **setstate_linewidth**: `function setState_LineWidth(lineWidth: number): IPCB_PrimitiveDimension;`
- **setstate_precision**: `function setState_Precision(precision: number): IPCB_PrimitiveDimension;`
- **setstate_primitivelock**: `function setState_PrimitiveLock(primitiveLock: boolean): IPCB_PrimitiveDimension;`
- **setstate_unit**: `function setState_Unit( 	unit: ESYS_Unit.MILLIMETER | ESYS_Unit.CENTIMETER | ESYS_Unit.INCH | ESYS_Unit.MIL, ): IPCB_PrimitiveDimension;`
- **toasync**: `function toAsync(): IPCB_PrimitiveDimension;`
- **tosync**: `function toSync(): IPCB_PrimitiveDimension;`

---

## IPCB_PrimitiveFill

Fill primitive

```typescript
class IPCB_PrimitiveFill implements IPCB_Primitive
```

- **converttopolyline**: `function convertToPolyline(): Promise<IPCB_PrimitivePolyline>;`
- **converttopour**: `function convertToPour(): Promise<IPCB_PrimitivePour>;`
- **converttoregion**: `function convertToRegion(): Promise<IPCB_PrimitiveRegion>;`
- **done**: `function done(): Promise<IPCB_PrimitiveFill>;`
- **getstate_complexpolygon**: `function getState_ComplexPolygon(): IPCB_Polygon;`
- **getstate_fillmode**: `function getState_FillMode(): EPCB_PrimitiveFillMode | undefined;`
- **getstate_layer**: `function getState_Layer(): TPCB_LayersOfFill;`
- **getstate_linewidth**: `function getState_LineWidth(): number;`
- **getstate_net**: `function getState_Net(): string | undefined;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivelock**: `function getState_PrimitiveLock(): boolean;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPCB_PrimitiveType;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<IPCB_PrimitiveFill>;`
- **setstate_complexpolygon**: `function setState_ComplexPolygon(complexPolygon: IPCB_Polygon): IPCB_PrimitiveFill;`
- **setstate_fillmode**: `function setState_FillMode(fillMode: EPCB_PrimitiveFillMode): IPCB_PrimitiveFill;`
- **setstate_layer**: `function setState_Layer(layer: TPCB_LayersOfFill): IPCB_PrimitiveFill;`
- **setstate_linewidth**: `function setState_LineWidth(lineWidth: number): IPCB_PrimitiveFill;`
- **setstate_net**: `function setState_Net(net: string): IPCB_PrimitiveFill;`
- **setstate_primitivelock**: `function setState_PrimitiveLock(primitiveLock: boolean): IPCB_PrimitiveFill;`
- **toasync**: `function toAsync(): IPCB_PrimitiveFill;`
- **tosync**: `function toSync(): IPCB_PrimitiveFill;`

---

## IPCB_PrimitiveImage

Image primitive

```typescript
class IPCB_PrimitiveImage implements IPCB_Primitive
```

- **done**: `function done(): Promise<IPCB_PrimitiveImage>;`
- **getstate_complexpolygon**: `function getState_ComplexPolygon(): TPCB_PolygonSourceArray | Array<TPCB_PolygonSourceArray>;`
- **getstate_height**: `function getState_Height(): number;`
- **getstate_horizonmirror**: `function getState_HorizonMirror(): boolean;`
- **getstate_layer**: `function getState_Layer(): TPCB_LayersOfImage;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivelock**: `function getState_PrimitiveLock(): boolean;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPCB_PrimitiveType;`
- **getstate_rotation**: `function getState_Rotation(): number;`
- **getstate_width**: `function getState_Width(): number;`
- **getstate_x**: `function getState_X(): number;`
- **getstate_y**: `function getState_Y(): number;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<IPCB_PrimitiveImage>;`
- **setstate_height**: `function setState_Height(height: number): IPCB_PrimitiveImage;`
- **setstate_horizonmirror**: `function setState_HorizonMirror(horizonMirror: boolean): IPCB_PrimitiveImage;`
- **setstate_layer**: `function setState_Layer(layer: TPCB_LayersOfImage): IPCB_PrimitiveImage;`
- **setstate_primitivelock**: `function setState_PrimitiveLock(primitiveLock: boolean): IPCB_PrimitiveImage;`
- **setstate_rotation**: `function setState_Rotation(rotation: number): IPCB_PrimitiveImage;`
- **setstate_width**: `function setState_Width(width: number): IPCB_PrimitiveImage;`
- **setstate_x**: `function setState_X(x: number): IPCB_PrimitiveImage;`
- **setstate_y**: `function setState_Y(y: number): IPCB_PrimitiveImage;`
- **toasync**: `function toAsync(): IPCB_PrimitiveImage;`
- **tosync**: `function toSync(): IPCB_PrimitiveImage;`

---

## IPCB_PrimitiveLine

Line primitive

> Both lines and arc lines are wires, corresponding to the line traces and arc traces on the canvas

```typescript
class IPCB_PrimitiveLine implements IPCB_Primitive
```

- **done**: `function done(): Promise<IPCB_PrimitiveLine>;`
- **getadjacentprimitives**: `function getAdjacentPrimitives(): Promise< 	Array<IPCB_PrimitiveLine | IPCB_PrimitiveVia | IPCB_PrimitiveArc> >;`
- **getentiretrack**: `function getEntireTrack(includeVias: false): Promise<Array<IPCB_PrimitiveLine | IPCB_PrimitiveArc>>;`
- **getentiretrack_1**: `function getEntireTrack( 	includeVias: true, ): Promise<Array<IPCB_PrimitiveLine | IPCB_PrimitiveArc | IPCB_PrimitiveVia>>;`
- **getstate_endx**: `function getState_EndX(): number;`
- **getstate_endy**: `function getState_EndY(): number;`
- **getstate_layer**: `function getState_Layer(): TPCB_LayersOfLine;`
- **getstate_linewidth**: `function getState_LineWidth(): number;`
- **getstate_net**: `function getState_Net(): string;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivelock**: `function getState_PrimitiveLock(): boolean;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPCB_PrimitiveType;`
- **getstate_startx**: `function getState_StartX(): number;`
- **getstate_starty**: `function getState_StartY(): number;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<IPCB_PrimitiveLine>;`
- **setstate_endx**: `function setState_EndX(endX: number): IPCB_PrimitiveLine;`
- **setstate_endy**: `function setState_EndY(endY: number): IPCB_PrimitiveLine;`
- **setstate_layer**: `function setState_Layer(layer: TPCB_LayersOfLine): IPCB_PrimitiveLine;`
- **setstate_linewidth**: `function setState_LineWidth(lineWidth: number): IPCB_PrimitiveLine;`
- **setstate_net**: `function setState_Net(net: string): IPCB_PrimitiveLine;`
- **setstate_primitivelock**: `function setState_PrimitiveLock(primitiveLock: boolean): IPCB_PrimitiveLine;`
- **setstate_startx**: `function setState_StartX(startX: number): IPCB_PrimitiveLine;`
- **setstate_starty**: `function setState_StartY(startY: number): IPCB_PrimitiveLine;`
- **toasync**: `function toAsync(): IPCB_PrimitiveLine;`
- **tosync**: `function toSync(): IPCB_PrimitiveLine;`

---

## IPCB_PrimitiveObject

Binary embedded object primitive

```typescript
class IPCB_PrimitiveObject implements IPCB_Primitive
```

- **done**: `function done(): Promise<IPCB_PrimitiveObject>;`
- **getstate_binarydata**: `function getState_BinaryData(): string;`
- **getstate_filename**: `function getState_FileName(): string;`
- **getstate_height**: `function getState_Height(): number;`
- **getstate_layer**: `function getState_Layer(): TPCB_LayersOfObject | undefined;`
- **getstate_mirror**: `function getState_Mirror(): boolean;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivelock**: `function getState_PrimitiveLock(): boolean;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPCB_PrimitiveType;`
- **getstate_rotation**: `function getState_Rotation(): number;`
- **getstate_topleftx**: `function getState_TopLeftX(): number | undefined;`
- **getstate_toplefty**: `function getState_TopLeftY(): number | undefined;`
- **getstate_width**: `function getState_Width(): number;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<IPCB_PrimitiveObject>;`
- **setstate_binarydata**: `function setState_BinaryData(binaryData: string): IPCB_PrimitiveObject;`
- **setstate_filename**: `function setState_FileName(fileName: string): IPCB_PrimitiveObject;`
- **setstate_height**: `function setState_Height(height: number): IPCB_PrimitiveObject;`
- **setstate_layer**: `function setState_Layer(layer: TPCB_LayersOfObject): IPCB_PrimitiveObject;`
- **setstate_mirror**: `function setState_Mirror(mirror: boolean): IPCB_PrimitiveObject;`
- **setstate_primitivelock**: `function setState_PrimitiveLock(primitiveLock: boolean): IPCB_PrimitiveObject;`
- **setstate_rotation**: `function setState_Rotation(rotation: number): IPCB_PrimitiveObject;`
- **setstate_topleftx**: `function setState_TopLeftX(topLeftX: number): IPCB_PrimitiveObject;`
- **setstate_toplefty**: `function setState_TopLeftY(topLeftY: number): IPCB_PrimitiveObject;`
- **setstate_width**: `function setState_Width(width: number): IPCB_PrimitiveObject;`
- **toasync**: `function toAsync(): IPCB_PrimitiveObject;`
- **tosync**: `function toSync(): IPCB_PrimitiveObject;`

---

## IPCB_PrimitivePad

Pad primitive

```typescript
class IPCB_PrimitivePad implements IPCB_Primitive
```

- **async**: `function async: boolean;`
- **create**: `function create(): Promise<IPCB_PrimitivePad>;`
- **done**: `function done(): Promise<IPCB_PrimitivePad>;`
- **getstate_heatwelding**: `function getState_HeatWelding(): IPCB_PrimitivePadHeatWelding | null;`
- **getstate_hole**: `function getState_Hole(): TPCB_PrimitivePadHole | null;`
- **getstate_holeoffsetx**: `function getState_HoleOffsetX(): number;`
- **getstate_holeoffsety**: `function getState_HoleOffsetY(): number;`
- **getstate_holerotation**: `function getState_HoleRotation(): number;`
- **getstate_layer**: `function getState_Layer(): TPCB_LayersOfPad;`
- **getstate_metallization**: `function getState_Metallization(): boolean;`
- **getstate_net**: `function getState_Net(): string | undefined;`
- **getstate_pad**: `function getState_Pad(): TPCB_PrimitivePadShape | undefined;`
- **getstate_padnumber**: `function getState_PadNumber(): string;`
- **getstate_padtype**: `function getState_PadType(): EPCB_PrimitivePadType;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivelock**: `function getState_PrimitiveLock(): boolean;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPCB_PrimitiveType;`
- **getstate_rotation**: `function getState_Rotation(): number;`
- **getstate_soldermaskandpastemaskexpansion**: `function getState_SolderMaskAndPasteMaskExpansion(): IPCB_PrimitiveSolderMaskAndPasteMaskExpansion | null;`
- **getstate_specialpad**: `function getState_SpecialPad(): TPCB_PrimitiveSpecialPadShape | undefined;`
- **getstate_x**: `function getState_X(): number;`
- **getstate_y**: `function getState_Y(): number;`
- **heatwelding**: `function heatWelding: IPCB_PrimitivePadHeatWelding | null;`
- **hole**: `function hole: TPCB_PrimitivePadHole | null;`
- **holeoffsetx**: `function holeOffsetX: number;`
- **holeoffsety**: `function holeOffsetY: number;`
- **holerotation**: `function holeRotation: number;`
- **isasync**: `function isAsync(): boolean;`
- **layer**: `function layer: TPCB_LayersOfPad;`
- **metallization**: `function metallization: boolean;`
- **net**: `function net?: string;`
- **pad**: `function pad?: TPCB_PrimitivePadShape;`
- **padnumber**: `function padNumber: string;`
- **padtype**: `function padType: EPCB_PrimitivePadType;`
- **primitiveid**: `function primitiveId?: string;`
- **primitivelock**: `function primitiveLock: boolean;`
- **primitivetype**: `function readonly primitiveType: EPCB_PrimitiveType;`
- **reset**: `function reset(): Promise<IPCB_PrimitivePad>;`
- **rotation**: `function rotation: number;`
- **setstate_heatwelding**: `function setState_HeatWelding(heatWelding: IPCB_PrimitivePadHeatWelding | null): IPCB_PrimitivePad;`
- **setstate_hole**: `function setState_Hole(hole: TPCB_PrimitivePadHole): IPCB_PrimitivePad;`
- **setstate_holeoffsetx**: `function setState_HoleOffsetX(holeOffsetX: number): IPCB_PrimitivePad;`
- **setstate_holeoffsety**: `function setState_HoleOffsetY(holeOffsetY: number): IPCB_PrimitivePad;`
- **setstate_holerotation**: `function setState_HoleRotation(holeRotation: number): IPCB_PrimitivePad;`
- **setstate_layer**: `function setState_Layer(layer: TPCB_LayersOfPad): IPCB_PrimitivePad;`
- **setstate_metallization**: `function setState_Metallization(metallization: boolean): IPCB_PrimitivePad;`
- **setstate_net**: `function setState_Net(net?: string): IPCB_PrimitivePad;`
- **setstate_pad**: `function setState_Pad(pad: TPCB_PrimitivePadShape): IPCB_PrimitivePad;`
- **setstate_padnumber**: `function setState_PadNumber(padNumber: string): IPCB_PrimitivePad;`
- **setstate_primitivelock**: `function setState_PrimitiveLock(primitiveLock: boolean): IPCB_PrimitivePad;`
- **setstate_rotation**: `function setState_Rotation(rotation: number): IPCB_PrimitivePad;`
- **setstate_soldermaskandpastemaskexpansion**: `function setState_SolderMaskAndPasteMaskExpansion( 	solderMaskAndPasteMaskExpansion: IPCB_PrimitiveSolderMaskAndPasteMaskExpansion | null, ): IPCB_PrimitivePad;`
- **setstate_specialpad**: `function setState_SpecialPad(specialPad: TPCB_PrimitiveSpecialPadShape): IPCB_PrimitivePad;`
- **setstate_x**: `function setState_X(x: number): IPCB_PrimitivePad;`
- **setstate_y**: `function setState_Y(y: number): IPCB_PrimitivePad;`
- **soldermaskandpastemaskexpansion**: `function solderMaskAndPasteMaskExpansion: IPCB_PrimitiveSolderMaskAndPasteMaskExpansion | null;`
- **specialpad**: `function specialPad?: TPCB_PrimitiveSpecialPadShape;`
- **toasync**: `function toAsync(): IPCB_PrimitivePad;`
- **tosync**: `function toSync(): IPCB_PrimitivePad;`
- **x**: `function x: number;`
- **y**: `function y: number;`

---

## IPCB_PrimitivePolyline

Polyline primitive

```typescript
class IPCB_PrimitivePolyline implements IPCB_Primitive
```

- **converttofill**: `function convertToFill(): Promise<IPCB_PrimitiveFill>;`
- **converttopour**: `function convertToPour(): Promise<IPCB_PrimitivePour>;`
- **converttoregion**: `function convertToRegion(): Promise<IPCB_PrimitiveRegion>;`
- **done**: `function done(): Promise<IPCB_PrimitivePolyline>;`
- **getstate_layer**: `function getState_Layer(): TPCB_LayersOfLine;`
- **getstate_linewidth**: `function getState_LineWidth(): number;`
- **getstate_net**: `function getState_Net(): string;`
- **getstate_polygon**: `function getState_Polygon(): IPCB_Polygon;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivelock**: `function getState_PrimitiveLock(): boolean;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPCB_PrimitiveType;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<IPCB_PrimitivePolyline>;`
- **setstate_layer**: `function setState_Layer(layer: TPCB_LayersOfLine): IPCB_PrimitivePolyline;`
- **setstate_linewidth**: `function setState_LineWidth(lineWidth: number): IPCB_PrimitivePolyline;`
- **setstate_net**: `function setState_Net(net: string): IPCB_PrimitivePolyline;`
- **setstate_polygon**: `function setState_Polygon(polygon: IPCB_Polygon): IPCB_PrimitivePolyline;`
- **setstate_primitivelock**: `function setState_PrimitiveLock(primitiveLock: boolean): IPCB_PrimitivePolyline;`
- **toasync**: `function toAsync(): IPCB_PrimitivePolyline;`
- **tosync**: `function toSync(): IPCB_PrimitivePolyline;`

---

## IPCB_PrimitivePour

Copper border primitive

```typescript
class IPCB_PrimitivePour implements IPCB_Primitive
```

- **converttofill**: `function convertToFill(): Promise<IPCB_PrimitiveFill>;`
- **converttopolyline**: `function convertToPolyline(): Promise<IPCB_PrimitivePolyline>;`
- **converttoregion**: `function convertToRegion(): Promise<IPCB_PrimitiveRegion>;`
- **done**: `function done(): Promise<IPCB_PrimitivePour>;`
- **getcopperregion**: `function getCopperRegion(): Promise<IPCB_PrimitivePoured | undefined>;`
- **getstate_complexpolygon**: `function getState_ComplexPolygon(): IPCB_Polygon;`
- **getstate_layer**: `function getState_Layer(): TPCB_LayersOfCopper;`
- **getstate_linewidth**: `function getState_LineWidth(): number;`
- **getstate_net**: `function getState_Net(): string;`
- **getstate_pourfillmethod**: `function getState_PourFillMethod(): any;`
- **getstate_pourname**: `function getState_PourName(): string;`
- **getstate_pourpriority**: `function getState_PourPriority(): number;`
- **getstate_preservesilos**: `function getState_PreserveSilos(): boolean;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivelock**: `function getState_PrimitiveLock(): boolean;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPCB_PrimitiveType;`
- **isasync**: `function isAsync(): boolean;`
- **rebuildcopperregion**: `function rebuildCopperRegion(): Promise<IPCB_PrimitivePoured | undefined>;`
- **reset**: `function reset(): Promise<IPCB_PrimitivePour>;`
- **setstate_complexpolygon**: `function setState_ComplexPolygon(complexPolygon: IPCB_Polygon): IPCB_PrimitivePour;`
- **setstate_layer**: `function setState_Layer(layer: TPCB_LayersOfCopper): IPCB_PrimitivePour;`
- **setstate_linewidth**: `function setState_LineWidth(lineWidth: number): IPCB_PrimitivePour;`
- **setstate_net**: `function setState_Net(net: string): IPCB_PrimitivePour;`
- **setstate_pourfillmethod**: `function setState_PourFillMethod(pourFillMethod: EPCB_PrimitivePourFillMethod): IPCB_PrimitivePour;`
- **setstate_pourname**: `function setState_PourName(pourName: string): IPCB_PrimitivePour;`
- **setstate_pourpriority**: `function setState_PourPriority(pourPriority: number): IPCB_PrimitivePour;`
- **setstate_preservesilos**: `function setState_PreserveSilos(preserveSilos: boolean): IPCB_PrimitivePour;`
- **setstate_primitivelock**: `function setState_PrimitiveLock(primitiveLock: boolean): IPCB_PrimitivePour;`
- **toasync**: `function toAsync(): IPCB_PrimitivePour;`
- **tosync**: `function toSync(): IPCB_PrimitivePour;`

---

## IPCB_PrimitivePoured

Copper fill primitive

```typescript
class IPCB_PrimitivePoured implements IPCB_Primitive
```

- **addsoldermaskfill**: `function addSolderMaskFill( 	pourFillId: IPCB_PrimitivePouredPourFill['id'], ): Promise<IPCB_PrimitiveFill | undefined>;`
- **converttofill**: `function convertToFill( 	pourFillId: IPCB_PrimitivePouredPourFill['id'], ): Promise<IPCB_PrimitiveFill | undefined>;`
- **deletepourfills**: `function deletePourFills( 	pourFillIds: IPCB_PrimitivePouredPourFill['id'] | Array<IPCB_PrimitivePouredPourFill['id']>, ): Promise<boolean>;`
- **getstate_layer**: `function getState_Layer(): TPCB_LayersOfCopper;`
- **getstate_pourfills**: `function getState_PourFills(): Array<IPCB_PrimitivePouredPourFill>;`
- **getstate_pourprimitiveid**: `function getState_PourPrimitiveId(): string | undefined;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPCB_PrimitiveType;`
- **reset**: `function reset(): Promise<IPCB_PrimitivePoured>;`

---

## IPCB_PrimitiveRegion

Region primitive

```typescript
class IPCB_PrimitiveRegion implements IPCB_Primitive
```

- **converttofill**: `function convertToFill(): Promise<IPCB_PrimitiveFill>;`
- **converttopolyline**: `function convertToPolyline(): Promise<IPCB_PrimitivePolyline>;`
- **converttopour**: `function convertToPour(): Promise<IPCB_PrimitivePour>;`
- **done**: `function done(): Promise<IPCB_PrimitiveRegion>;`
- **getstate_complexpolygon**: `function getState_ComplexPolygon(): IPCB_Polygon;`
- **getstate_layer**: `function getState_Layer(): TPCB_LayersOfRegion;`
- **getstate_linewidth**: `function getState_LineWidth(): number;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivelock**: `function getState_PrimitiveLock(): boolean;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPCB_PrimitiveType;`
- **getstate_regionname**: `function getState_RegionName(): string | undefined;`
- **getstate_ruletype**: `function getState_RuleType(): Array<EPCB_PrimitiveRegionRuleType>;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<IPCB_PrimitiveRegion>;`
- **setstate_complexpolygon**: `function setState_ComplexPolygon(complexPolygon: IPCB_Polygon): IPCB_PrimitiveRegion;`
- **setstate_layer**: `function setState_Layer(layer: TPCB_LayersOfRegion): IPCB_PrimitiveRegion;`
- **setstate_linewidth**: `function setState_LineWidth(lineWidth: number): IPCB_PrimitiveRegion;`
- **setstate_primitivelock**: `function setState_PrimitiveLock(primitiveLock: boolean): IPCB_PrimitiveRegion;`
- **setstate_regionname**: `function setState_RegionName(regionName?: string): IPCB_PrimitiveRegion;`
- **setstate_ruletype**: `function setState_RuleType(ruleType: Array<EPCB_PrimitiveRegionRuleType>): IPCB_PrimitiveRegion;`
- **toasync**: `function toAsync(): IPCB_PrimitiveRegion;`
- **tosync**: `function toSync(): IPCB_PrimitiveRegion;`

---

## IPCB_PrimitiveString

Text primitive

```typescript
class IPCB_PrimitiveString implements IPCB_Primitive
```

- **_constructor_**: `function constructor( 	layer: TPCB_LayersOfImage, 	x: number, 	y: number, 	text: string, 	fontFamily?: string, 	fontSize?: number, 	lineWidth?: number, 	alignMode?: EPCB_PrimitiveStringAlignMode, 	rotation?: number, 	reverse?: boolean, 	expansion?: number, 	mirror?: boolean, 	primitiveLock?: boolean, 	primitiveId?: string, );`
- **done**: `function done(): Promise<IPCB_PrimitiveString>;`
- **getstate_alignmode**: `function getState_AlignMode(): EPCB_PrimitiveStringAlignMode;`
- **getstate_expansion**: `function getState_Expansion(): number;`
- **getstate_fontfamily**: `function getState_FontFamily(): string;`
- **getstate_fontsize**: `function getState_FontSize(): number;`
- **getstate_layer**: `function getState_Layer(): TPCB_LayersOfImage;`
- **getstate_linewidth**: `function getState_LineWidth(): number;`
- **getstate_mirror**: `function getState_Mirror(): boolean;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivelock**: `function getState_PrimitiveLock(): boolean;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPCB_PrimitiveType;`
- **getstate_reverse**: `function getState_Reverse(): boolean;`
- **getstate_rotation**: `function getState_Rotation(): number;`
- **getstate_text**: `function getState_Text(): string;`
- **getstate_x**: `function getState_X(): number;`
- **getstate_y**: `function getState_Y(): number;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<IPCB_PrimitiveString>;`
- **setstate_alignmode**: `function setState_AlignMode(alignMode: EPCB_PrimitiveStringAlignMode): IPCB_PrimitiveString;`
- **setstate_expansion**: `function setState_Expansion(expansion: number): IPCB_PrimitiveString;`
- **setstate_fontfamily**: `function setState_FontFamily(fontFamily: string): IPCB_PrimitiveString;`
- **setstate_fontsize**: `function setState_FontSize(fontSize: number): IPCB_PrimitiveString;`
- **setstate_layer**: `function setState_Layer(layer: TPCB_LayersOfImage): IPCB_PrimitiveString;`
- **setstate_linewidth**: `function setState_LineWidth(lineWidth: number): IPCB_PrimitiveString;`
- **setstate_mirror**: `function setState_Mirror(mirror: boolean): IPCB_PrimitiveString;`
- **setstate_primitivelock**: `function setState_PrimitiveLock(primitiveLock: boolean): IPCB_PrimitiveString;`
- **setstate_reverse**: `function setState_Reverse(reverse: boolean): IPCB_PrimitiveString;`
- **setstate_rotation**: `function setState_Rotation(rotation: number): IPCB_PrimitiveString;`
- **setstate_text**: `function setState_Text(text: string): IPCB_PrimitiveString;`
- **setstate_x**: `function setState_X(x: number): IPCB_PrimitiveString;`
- **setstate_y**: `function setState_Y(y: number): IPCB_PrimitiveString;`
- **toasync**: `function toAsync(): IPCB_PrimitiveString;`
- **tosync**: `function toSync(): IPCB_PrimitiveString;`

---

## IPCB_PrimitiveVia

Via primitive

```typescript
class IPCB_PrimitiveVia implements IPCB_Primitive
```

- **done**: `function done(): Promise<IPCB_PrimitiveVia>;`
- **getadjacentprimitives**: `function getAdjacentPrimitives(): Promise<Array<IPCB_PrimitiveLine | IPCB_PrimitiveArc>>;`
- **getstate_designruleblindvianame**: `function getState_DesignRuleBlindViaName(): string | null;`
- **getstate_diameter**: `function getState_Diameter(): number;`
- **getstate_holediameter**: `function getState_HoleDiameter(): number;`
- **getstate_net**: `function getState_Net(): string;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivelock**: `function getState_PrimitiveLock(): boolean;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPCB_PrimitiveType;`
- **getstate_soldermaskexpansion**: `function getState_SolderMaskExpansion(): IPCB_PrimitiveSolderMaskAndPasteMaskExpansion | null;`
- **getstate_viatype**: `function getState_ViaType(): EPCB_PrimitiveViaType;`
- **getstate_x**: `function getState_X(): number;`
- **getstate_y**: `function getState_Y(): number;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<IPCB_PrimitiveVia>;`
- **setstate_designruleblindvianame**: `function setState_DesignRuleBlindViaName(designRuleBlindViaName: string | null): IPCB_PrimitiveVia;`
- **setstate_diameter**: `function setState_Diameter(diameter: number): IPCB_PrimitiveVia;`
- **setstate_holediameter**: `function setState_HoleDiameter(holeDiameter: number): IPCB_PrimitiveVia;`
- **setstate_net**: `function setState_Net(net: string): IPCB_PrimitiveVia;`
- **setstate_primitivelock**: `function setState_PrimitiveLock(primitiveLock: boolean): IPCB_PrimitiveVia;`
- **setstate_soldermaskexpansion**: `function setState_SolderMaskExpansion( 	solderMaskExpansion: IPCB_PrimitiveSolderMaskAndPasteMaskExpansion | null, ): IPCB_PrimitiveVia;`
- **setstate_viatype**: `function setState_ViaType(viaType: EPCB_PrimitiveViaType): IPCB_PrimitiveVia;`
- **setstate_x**: `function setState_X(x: number): IPCB_PrimitiveVia;`
- **setstate_y**: `function setState_Y(y: number): IPCB_PrimitiveVia;`
- **toasync**: `function toAsync(): IPCB_PrimitiveVia;`
- **tosync**: `function toSync(): IPCB_PrimitiveVia;`

---

## IPNL_PrimitiveArc

圆弧图元

> 圆弧图元对象，通过操作类创建或查询获得

```typescript
class IPNL_PrimitiveArc implements IPNL_Primitive
```

- **done**: `function done(): Promise<IPNL_PrimitiveArc>;`
- **getstate_angle**: `function getState_Angle(): number;`
- **getstate_arctype**: `function getState_ArcType(): EPNL_ArcType | undefined;`
- **getstate_endx**: `function getState_EndX(): number;`
- **getstate_endy**: `function getState_EndY(): number;`
- **getstate_fillcolor**: `function getState_FillColor(): string | undefined;`
- **getstate_large**: `function getState_Large(): EPNL_ArcLarge | undefined;`
- **getstate_layer**: `function getState_Layer(): EPNL_LayerId | undefined;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivelock**: `function getState_PrimitiveLock(): boolean;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPNL_PrimitiveType;`
- **getstate_radiusx**: `function getState_RadiusX(): number;`
- **getstate_radiusy**: `function getState_RadiusY(): number;`
- **getstate_rotation**: `function getState_Rotation(): number | undefined;`
- **getstate_startx**: `function getState_StartX(): number;`
- **getstate_starty**: `function getState_StartY(): number;`
- **getstate_strokecolor**: `function getState_StrokeColor(): string | undefined;`
- **getstate_strokewidth**: `function getState_StrokeWidth(): number | undefined;`
- **getstate_sweep**: `function getState_Sweep(): EPNL_ArcSweep | undefined;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<IPNL_PrimitiveArc>;`
- **setstate_angle**: `function setState_Angle(angle: number): IPNL_PrimitiveArc;`
- **setstate_arctype**: `function setState_ArcType(arcType?: EPNL_ArcType): IPNL_PrimitiveArc;`
- **setstate_endx**: `function setState_EndX(endX: number): IPNL_PrimitiveArc;`
- **setstate_endy**: `function setState_EndY(endY: number): IPNL_PrimitiveArc;`
- **setstate_fillcolor**: `function setState_FillColor(fillColor?: string): IPNL_PrimitiveArc;`
- **setstate_large**: `function setState_Large(large?: EPNL_ArcLarge): IPNL_PrimitiveArc;`
- **setstate_layer**: `function setState_Layer(layer?: EPNL_LayerId): IPNL_PrimitiveArc;`
- **setstate_primitivelock**: `function setState_PrimitiveLock(primitiveLock: boolean): IPNL_PrimitiveArc;`
- **setstate_radiusx**: `function setState_RadiusX(radiusX: number): IPNL_PrimitiveArc;`
- **setstate_radiusy**: `function setState_RadiusY(radiusY: number): IPNL_PrimitiveArc;`
- **setstate_rotation**: `function setState_Rotation(rotation?: number): IPNL_PrimitiveArc;`
- **setstate_startx**: `function setState_StartX(startX: number): IPNL_PrimitiveArc;`
- **setstate_starty**: `function setState_StartY(startY: number): IPNL_PrimitiveArc;`
- **setstate_strokecolor**: `function setState_StrokeColor(strokeColor?: string): IPNL_PrimitiveArc;`
- **setstate_strokewidth**: `function setState_StrokeWidth(strokeWidth?: number): IPNL_PrimitiveArc;`
- **setstate_sweep**: `function setState_Sweep(sweep?: EPNL_ArcSweep): IPNL_PrimitiveArc;`
- **toasync**: `function toAsync(): IPNL_PrimitiveArc;`
- **tosync**: `function toSync(): IPNL_PrimitiveArc;`

---

## IPNL_PrimitiveAuxiliaryLine

辅助线图元

> 辅助线图元对象，通过操作类创建或查询获得

```typescript
class IPNL_PrimitiveAuxiliaryLine implements IPNL_Primitive
```

- **done**: `function done(): Promise<IPNL_PrimitiveAuxiliaryLine>;`
- **getstate_layer**: `function getState_Layer(): EPNL_LayerId | undefined;`
- **getstate_orientation**: `function getState_Orientation(): EPNL_PrimitiveAuxiliaryLineOrientation | undefined;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivelock**: `function getState_PrimitiveLock(): boolean;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPNL_PrimitiveType;`
- **getstate_strokecolor**: `function getState_StrokeColor(): string | undefined;`
- **getstate_strokestyle**: `function getState_StrokeStyle(): number | undefined;`
- **getstate_x**: `function getState_X(): number;`
- **getstate_y**: `function getState_Y(): number;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<IPNL_PrimitiveAuxiliaryLine>;`
- **setstate_layer**: `function setState_Layer(layer?: EPNL_LayerId): IPNL_PrimitiveAuxiliaryLine;`
- **setstate_orientation**: `function setState_Orientation( 	orientation?: EPNL_PrimitiveAuxiliaryLineOrientation, ): IPNL_PrimitiveAuxiliaryLine;`
- **setstate_primitivelock**: `function setState_PrimitiveLock(primitiveLock: boolean): IPNL_PrimitiveAuxiliaryLine;`
- **setstate_strokecolor**: `function setState_StrokeColor(strokeColor?: string): IPNL_PrimitiveAuxiliaryLine;`
- **setstate_strokestyle**: `function setState_StrokeStyle(strokeStyle?: number): IPNL_PrimitiveAuxiliaryLine;`
- **setstate_x**: `function setState_X(x: number): IPNL_PrimitiveAuxiliaryLine;`
- **setstate_y**: `function setState_Y(y: number): IPNL_PrimitiveAuxiliaryLine;`
- **toasync**: `function toAsync(): IPNL_PrimitiveAuxiliaryLine;`
- **tosync**: `function toSync(): IPNL_PrimitiveAuxiliaryLine;`

---

## IPNL_PrimitiveAuxiliaryPoint

辅助点图元

> 辅助点图元对象，通过操作类创建或查询获得

```typescript
class IPNL_PrimitiveAuxiliaryPoint implements IPNL_Primitive
```

- **done**: `function done(): Promise<IPNL_PrimitiveAuxiliaryPoint>;`
- **getstate_fillcolor**: `function getState_FillColor(): string | undefined;`
- **getstate_layer**: `function getState_Layer(): EPNL_LayerId | undefined;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivelock**: `function getState_PrimitiveLock(): boolean;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPNL_PrimitiveType;`
- **getstate_x**: `function getState_X(): number;`
- **getstate_y**: `function getState_Y(): number;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<IPNL_PrimitiveAuxiliaryPoint>;`
- **setstate_fillcolor**: `function setState_FillColor(fillColor?: string): IPNL_PrimitiveAuxiliaryPoint;`
- **setstate_layer**: `function setState_Layer(layer?: EPNL_LayerId): IPNL_PrimitiveAuxiliaryPoint;`
- **setstate_primitivelock**: `function setState_PrimitiveLock(primitiveLock: boolean): IPNL_PrimitiveAuxiliaryPoint;`
- **setstate_x**: `function setState_X(x: number): IPNL_PrimitiveAuxiliaryPoint;`
- **setstate_y**: `function setState_Y(y: number): IPNL_PrimitiveAuxiliaryPoint;`
- **toasync**: `function toAsync(): IPNL_PrimitiveAuxiliaryPoint;`
- **tosync**: `function toSync(): IPNL_PrimitiveAuxiliaryPoint;`

---

## IPNL_PrimitiveDimension

尺寸标注图元

> 尺寸标注图元对象，通过操作类创建或查询获得

```typescript
class IPNL_PrimitiveDimension implements IPNL_Primitive
```

- **done**: `function done(): Promise<IPNL_PrimitiveDimension>;`
- **getstate_coordinateset**: `function getState_CoordinateSet(): TPNL_PrimitiveDimensionCoordinateSet;`
- **getstate_dimensiontype**: `function getState_DimensionType(): EPNL_PrimitiveDimensionType;`
- **getstate_layer**: `function getState_Layer(): EPNL_LayerId | undefined;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivelock**: `function getState_PrimitiveLock(): boolean;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPNL_PrimitiveType;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<IPNL_PrimitiveDimension>;`
- **setstate_coordinateset**: `function setState_CoordinateSet( 	coordinateSet: TPNL_PrimitiveDimensionCoordinateSet, ): IPNL_PrimitiveDimension;`
- **setstate_dimensiontype**: `function setState_DimensionType( 	dimensionType: EPNL_PrimitiveDimensionType, ): IPNL_PrimitiveDimension;`
- **setstate_layer**: `function setState_Layer(layer?: EPNL_LayerId): IPNL_PrimitiveDimension;`
- **setstate_primitivelock**: `function setState_PrimitiveLock(primitiveLock: boolean): IPNL_PrimitiveDimension;`
- **toasync**: `function toAsync(): IPNL_PrimitiveDimension;`
- **tosync**: `function toSync(): IPNL_PrimitiveDimension;`

---

## IPNL_PrimitiveEllipse

椭圆图元

> 椭圆图元对象，通过操作类创建或查询获得

```typescript
class IPNL_PrimitiveEllipse implements IPNL_Primitive
```

- **done**: `function done(): Promise<IPNL_PrimitiveEllipse>;`
- **getstate_centerx**: `function getState_CenterX(): number;`
- **getstate_centery**: `function getState_CenterY(): number;`
- **getstate_fillcolor**: `function getState_FillColor(): string | undefined;`
- **getstate_layer**: `function getState_Layer(): EPNL_LayerId | undefined;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivelock**: `function getState_PrimitiveLock(): boolean;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPNL_PrimitiveType;`
- **getstate_radiusx**: `function getState_RadiusX(): number;`
- **getstate_radiusy**: `function getState_RadiusY(): number;`
- **getstate_rotation**: `function getState_Rotation(): number | undefined;`
- **getstate_strokecolor**: `function getState_StrokeColor(): string | undefined;`
- **getstate_strokewidth**: `function getState_StrokeWidth(): number | undefined;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<IPNL_PrimitiveEllipse>;`
- **setstate_centerx**: `function setState_CenterX(centerX: number): IPNL_PrimitiveEllipse;`
- **setstate_centery**: `function setState_CenterY(centerY: number): IPNL_PrimitiveEllipse;`
- **setstate_fillcolor**: `function setState_FillColor(fillColor?: string): IPNL_PrimitiveEllipse;`
- **setstate_layer**: `function setState_Layer(layer?: EPNL_LayerId): IPNL_PrimitiveEllipse;`
- **setstate_primitivelock**: `function setState_PrimitiveLock(primitiveLock: boolean): IPNL_PrimitiveEllipse;`
- **setstate_radiusx**: `function setState_RadiusX(radiusX: number): IPNL_PrimitiveEllipse;`
- **setstate_radiusy**: `function setState_RadiusY(radiusY: number): IPNL_PrimitiveEllipse;`
- **setstate_rotation**: `function setState_Rotation(rotation?: number): IPNL_PrimitiveEllipse;`
- **setstate_strokecolor**: `function setState_StrokeColor(strokeColor?: string): IPNL_PrimitiveEllipse;`
- **setstate_strokewidth**: `function setState_StrokeWidth(strokeWidth?: number): IPNL_PrimitiveEllipse;`
- **toasync**: `function toAsync(): IPNL_PrimitiveEllipse;`
- **tosync**: `function toSync(): IPNL_PrimitiveEllipse;`

---

## IPNL_PrimitiveImage

图片图元

> 图片图元对象，通过操作类创建或查询获得；图片来源（`File` / `Blob` 对象或内容字符串）经 [getState\_Source](classes/IPNL_PrimitiveImage.md) 读取；经内核返回数据刷新后恒为内容字符串

```typescript
class IPNL_PrimitiveImage implements IPNL_Primitive
```

- **done**: `function done(): Promise<IPNL_PrimitiveImage>;`
- **getstate_height**: `function getState_Height(): number;`
- **getstate_layer**: `function getState_Layer(): EPNL_LayerId | undefined;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivelock**: `function getState_PrimitiveLock(): boolean;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPNL_PrimitiveType;`
- **getstate_rotation**: `function getState_Rotation(): number | undefined;`
- **getstate_source**: `function getState_Source(): File | Blob | string | undefined;`
- **getstate_width**: `function getState_Width(): number;`
- **getstate_x**: `function getState_X(): number;`
- **getstate_y**: `function getState_Y(): number;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<IPNL_PrimitiveImage>;`
- **setstate_height**: `function setState_Height(height: number): IPNL_PrimitiveImage;`
- **setstate_layer**: `function setState_Layer(layer?: EPNL_LayerId): IPNL_PrimitiveImage;`
- **setstate_primitivelock**: `function setState_PrimitiveLock(primitiveLock: boolean): IPNL_PrimitiveImage;`
- **setstate_rotation**: `function setState_Rotation(rotation?: number): IPNL_PrimitiveImage;`
- **setstate_source**: `function setState_Source(source?: File | Blob | string): IPNL_PrimitiveImage;`
- **setstate_width**: `function setState_Width(width: number): IPNL_PrimitiveImage;`
- **setstate_x**: `function setState_X(x: number): IPNL_PrimitiveImage;`
- **setstate_y**: `function setState_Y(y: number): IPNL_PrimitiveImage;`
- **toasync**: `function toAsync(): IPNL_PrimitiveImage;`
- **tosync**: `function toSync(): IPNL_PrimitiveImage;`

---

## IPNL_PrimitivePath

复合路径图元

> 复合路径图元对象，通过操作类创建或查询获得；数据来源可能是点集或 SVG 路径字符串，二者同一时间只会使用其中一种。闭合状态随表示形式走：点集形式看 `close`，SVG 路径字符串形式看 `d` 里的 `Z` 指令

```typescript
class IPNL_PrimitivePath implements IPNL_Primitive
```

- **done**: `function done(): Promise<IPNL_PrimitivePath>;`
- **getstate_close**: `function getState_Close(): boolean | undefined;`
- **getstate_fillcolor**: `function getState_FillColor(): string | undefined;`
- **getstate_layer**: `function getState_Layer(): EPNL_LayerId | undefined;`
- **getstate_pathdata**: `function getState_PathData(): string | undefined;`
- **getstate_points**: `function getState_Points(): Array<number>;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivelock**: `function getState_PrimitiveLock(): boolean;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPNL_PrimitiveType;`
- **getstate_rotation**: `function getState_Rotation(): number | undefined;`
- **getstate_strokecolor**: `function getState_StrokeColor(): string | undefined;`
- **getstate_strokewidth**: `function getState_StrokeWidth(): number | undefined;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<IPNL_PrimitivePath>;`
- **setstate_close**: `function setState_Close(close?: boolean): IPNL_PrimitivePath;`
- **setstate_fillcolor**: `function setState_FillColor(fillColor?: string): IPNL_PrimitivePath;`
- **setstate_layer**: `function setState_Layer(layer?: EPNL_LayerId): IPNL_PrimitivePath;`
- **setstate_pathdata**: `function setState_PathData(pathData?: string): IPNL_PrimitivePath;`
- **setstate_points**: `function setState_Points(points: Array<number>): IPNL_PrimitivePath;`
- **setstate_primitivelock**: `function setState_PrimitiveLock(primitiveLock: boolean): IPNL_PrimitivePath;`
- **setstate_rotation**: `function setState_Rotation(rotation?: number): IPNL_PrimitivePath;`
- **setstate_strokecolor**: `function setState_StrokeColor(strokeColor?: string): IPNL_PrimitivePath;`
- **setstate_strokewidth**: `function setState_StrokeWidth(strokeWidth?: number): IPNL_PrimitivePath;`
- **toasync**: `function toAsync(): IPNL_PrimitivePath;`
- **tosync**: `function toSync(): IPNL_PrimitivePath;`

---

## IPNL_PrimitiveRectangle

矩形图元

> 矩形图元对象，通过操作类创建或查询获得

```typescript
class IPNL_PrimitiveRectangle implements IPNL_Primitive
```

- **done**: `function done(): Promise<IPNL_PrimitiveRectangle>;`
- **getstate_fillcolor**: `function getState_FillColor(): string | undefined;`
- **getstate_height**: `function getState_Height(): number;`
- **getstate_layer**: `function getState_Layer(): EPNL_LayerId | undefined;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivelock**: `function getState_PrimitiveLock(): boolean;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPNL_PrimitiveType;`
- **getstate_rotation**: `function getState_Rotation(): number | undefined;`
- **getstate_rx**: `function getState_Rx(): number | undefined;`
- **getstate_ry**: `function getState_Ry(): number | undefined;`
- **getstate_strokecolor**: `function getState_StrokeColor(): string | undefined;`
- **getstate_strokewidth**: `function getState_StrokeWidth(): number | undefined;`
- **getstate_width**: `function getState_Width(): number;`
- **getstate_x**: `function getState_X(): number;`
- **getstate_y**: `function getState_Y(): number;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<IPNL_PrimitiveRectangle>;`
- **setstate_fillcolor**: `function setState_FillColor(fillColor?: string): IPNL_PrimitiveRectangle;`
- **setstate_height**: `function setState_Height(height: number): IPNL_PrimitiveRectangle;`
- **setstate_layer**: `function setState_Layer(layer?: EPNL_LayerId): IPNL_PrimitiveRectangle;`
- **setstate_primitivelock**: `function setState_PrimitiveLock(primitiveLock: boolean): IPNL_PrimitiveRectangle;`
- **setstate_rotation**: `function setState_Rotation(rotation?: number): IPNL_PrimitiveRectangle;`
- **setstate_rx**: `function setState_Rx(rx?: number): IPNL_PrimitiveRectangle;`
- **setstate_ry**: `function setState_Ry(ry?: number): IPNL_PrimitiveRectangle;`
- **setstate_strokecolor**: `function setState_StrokeColor(strokeColor?: string): IPNL_PrimitiveRectangle;`
- **setstate_strokewidth**: `function setState_StrokeWidth(strokeWidth?: number): IPNL_PrimitiveRectangle;`
- **setstate_width**: `function setState_Width(width: number): IPNL_PrimitiveRectangle;`
- **setstate_x**: `function setState_X(x: number): IPNL_PrimitiveRectangle;`
- **setstate_y**: `function setState_Y(y: number): IPNL_PrimitiveRectangle;`
- **toasync**: `function toAsync(): IPNL_PrimitiveRectangle;`
- **tosync**: `function toSync(): IPNL_PrimitiveRectangle;`

---

## IPNL_PrimitiveText

文本图元

> 文本图元对象，通过操作类创建或查询获得

```typescript
class IPNL_PrimitiveText implements IPNL_Primitive
```

- **done**: `function done(): Promise<IPNL_PrimitiveText>;`
- **getstate_bold**: `function getState_Bold(): boolean | undefined;`
- **getstate_content**: `function getState_Content(): string;`
- **getstate_fontfamily**: `function getState_FontFamily(): string | undefined;`
- **getstate_fontsize**: `function getState_FontSize(): number | undefined;`
- **getstate_halign**: `function getState_HAlign(): EPNL_TextHAlign | undefined;`
- **getstate_italic**: `function getState_Italic(): boolean | undefined;`
- **getstate_layer**: `function getState_Layer(): EPNL_LayerId | undefined;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivelock**: `function getState_PrimitiveLock(): boolean;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): EPNL_PrimitiveType;`
- **getstate_rotation**: `function getState_Rotation(): number | undefined;`
- **getstate_textcolor**: `function getState_TextColor(): string | undefined;`
- **getstate_underline**: `function getState_Underline(): boolean | undefined;`
- **getstate_valign**: `function getState_VAlign(): EPNL_TextVAlign | undefined;`
- **getstate_x**: `function getState_X(): number;`
- **getstate_y**: `function getState_Y(): number;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<IPNL_PrimitiveText>;`
- **setstate_bold**: `function setState_Bold(bold?: boolean): IPNL_PrimitiveText;`
- **setstate_content**: `function setState_Content(content: string): IPNL_PrimitiveText;`
- **setstate_fontfamily**: `function setState_FontFamily(fontFamily?: string): IPNL_PrimitiveText;`
- **setstate_fontsize**: `function setState_FontSize(fontSize?: number): IPNL_PrimitiveText;`
- **setstate_halign**: `function setState_HAlign(hAlign?: EPNL_TextHAlign): IPNL_PrimitiveText;`
- **setstate_italic**: `function setState_Italic(italic?: boolean): IPNL_PrimitiveText;`
- **setstate_layer**: `function setState_Layer(layer?: EPNL_LayerId): IPNL_PrimitiveText;`
- **setstate_primitivelock**: `function setState_PrimitiveLock(primitiveLock: boolean): IPNL_PrimitiveText;`
- **setstate_rotation**: `function setState_Rotation(rotation?: number): IPNL_PrimitiveText;`
- **setstate_textcolor**: `function setState_TextColor(textColor?: string): IPNL_PrimitiveText;`
- **setstate_underline**: `function setState_Underline(underline?: boolean): IPNL_PrimitiveText;`
- **setstate_valign**: `function setState_VAlign(vAlign?: EPNL_TextVAlign): IPNL_PrimitiveText;`
- **setstate_x**: `function setState_X(x: number): IPNL_PrimitiveText;`
- **setstate_y**: `function setState_Y(y: number): IPNL_PrimitiveText;`
- **toasync**: `function toAsync(): IPNL_PrimitiveText;`
- **tosync**: `function toSync(): IPNL_PrimitiveText;`

---

## ISCH_PrimitiveArc

Arc primitive

```typescript
class ISCH_PrimitiveArc implements ISCH_Primitive
```

- **done**: `function done(): Promise<ISCH_PrimitiveArc>;`
- **getstate_color**: `function getState_Color(): string | null;`
- **getstate_endx**: `function getState_EndX(): number;`
- **getstate_endy**: `function getState_EndY(): number;`
- **getstate_fillcolor**: `function getState_FillColor(): string | null;`
- **getstate_linetype**: `function getState_LineType(): ESCH_PrimitiveLineType | null;`
- **getstate_linewidth**: `function getState_LineWidth(): number | null;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): ESCH_PrimitiveType;`
- **getstate_referencex**: `function getState_ReferenceX(): number;`
- **getstate_referencey**: `function getState_ReferenceY(): number;`
- **getstate_startx**: `function getState_StartX(): number;`
- **getstate_starty**: `function getState_StartY(): number;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<ISCH_PrimitiveArc>;`
- **setstate_color**: `function setState_Color(color: string | null): ISCH_PrimitiveArc;`
- **setstate_endx**: `function setState_EndX(endX: number): ISCH_PrimitiveArc;`
- **setstate_endy**: `function setState_EndY(endY: number): ISCH_PrimitiveArc;`
- **setstate_fillcolor**: `function setState_FillColor(fillColor: string | null): ISCH_PrimitiveArc;`
- **setstate_linetype**: `function setState_LineType(lineType: ESCH_PrimitiveLineType | null): ISCH_PrimitiveArc;`
- **setstate_linewidth**: `function setState_LineWidth(lineWidth: number | null): ISCH_PrimitiveArc;`
- **setstate_referencex**: `function setState_ReferenceX(referenceX: number): ISCH_PrimitiveArc;`
- **setstate_referencey**: `function setState_ReferenceY(referenceY: number): ISCH_PrimitiveArc;`
- **setstate_startx**: `function setState_StartX(startX: number): ISCH_PrimitiveArc;`
- **setstate_starty**: `function setState_StartY(startY: number): ISCH_PrimitiveArc;`
- **toasync**: `function toAsync(): ISCH_PrimitiveArc;`
- **tosync**: `function toSync(): ISCH_PrimitiveArc;`

---

## ISCH_PrimitiveAttribute

Property primitive

```typescript
class ISCH_PrimitiveAttribute implements ISCH_Primitive
```

- **done**: `function done(): Promise<ISCH_PrimitiveAttribute>;`
- **getstate_alignmode**: `function getState_AlignMode(): ESCH_PrimitiveTextAlignMode | null;`
- **getstate_bold**: `function getState_Bold(): boolean | null;`
- **getstate_color**: `function getState_Color(): string | null;`
- **getstate_fillcolor**: `function getState_FillColor(): string | null;`
- **getstate_fontname**: `function getState_FontName(): string | null;`
- **getstate_fontsize**: `function getState_FontSize(): number | null;`
- **getstate_italic**: `function getState_Italic(): boolean | null;`
- **getstate_key**: `function getState_Key(): string;`
- **getstate_keyvisible**: `function getState_KeyVisible(): boolean | null;`
- **getstate_parentprimitiveid**: `function getState_ParentPrimitiveId(): string;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): ESCH_PrimitiveType;`
- **getstate_rotation**: `function getState_Rotation(): number | null;`
- **getstate_underline**: `function getState_UnderLine(): boolean | null;`
- **getstate_value**: `function getState_Value(): string;`
- **getstate_valuevisible**: `function getState_ValueVisible(): boolean | null;`
- **getstate_x**: `function getState_X(): number | null;`
- **getstate_y**: `function getState_Y(): number | null;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<ISCH_PrimitiveAttribute>;`
- **setstate_alignmode**: `function setState_AlignMode(alignMode: ESCH_PrimitiveTextAlignMode | null): ISCH_PrimitiveAttribute;`
- **setstate_bold**: `function setState_Bold(bold: boolean | null): ISCH_PrimitiveAttribute;`
- **setstate_color**: `function setState_Color(color: string | null): ISCH_PrimitiveAttribute;`
- **setstate_fillcolor**: `function setState_FillColor(fillColor: string | null): ISCH_PrimitiveAttribute;`
- **setstate_fontname**: `function setState_FontName(fontName: string | null): ISCH_PrimitiveAttribute;`
- **setstate_fontsize**: `function setState_FontSize(fontSize: number | null): ISCH_PrimitiveAttribute;`
- **setstate_italic**: `function setState_Italic(italic: boolean | null): ISCH_PrimitiveAttribute;`
- **setstate_key**: `function setState_Key(key: string): ISCH_PrimitiveAttribute;`
- **setstate_keyvisible**: `function setState_KeyVisible(keyVisible: boolean | null): ISCH_PrimitiveAttribute;`
- **setstate_rotation**: `function setState_Rotation(rotation: number | null): ISCH_PrimitiveAttribute;`
- **setstate_underline**: `function setState_UnderLine(underLine: boolean | null): ISCH_PrimitiveAttribute;`
- **setstate_value**: `function setState_Value(value: string): ISCH_PrimitiveAttribute;`
- **setstate_valuevisible**: `function setState_ValueVisible(valueVisible: boolean | null): ISCH_PrimitiveAttribute;`
- **setstate_x**: `function setState_X(x: number | null): ISCH_PrimitiveAttribute;`
- **setstate_y**: `function setState_Y(y: number | null): ISCH_PrimitiveAttribute;`
- **toasync**: `function toAsync(): ISCH_PrimitiveAttribute;`
- **tosync**: `function toSync(): ISCH_PrimitiveAttribute;`

---

## ISCH_PrimitiveBus

Bus primitive

> Unresolved issues: The `ISCH_PrimitiveWire.net` global net name property involves multi-sheet refresh, so the currently obtained value may be \*\*incorrect\*\*. When you try to set multiple names for a wire or bus (by placing multiple net labels), the obtained `net` property may not be the latest. You need to wait for the canvas event to asynchronously refresh the global nets before reading it again.

```typescript
class ISCH_PrimitiveBus implements ISCH_Primitive
```

- **done**: `function done(): Promise<ISCH_PrimitiveBus>;`
- **getstate_busname**: `function getState_BusName(): string;`
- **getstate_color**: `function getState_Color(): string | null;`
- **getstate_line**: `function getState_Line(): Array<number> | Array<Array<number>>;`
- **getstate_linetype**: `function getState_LineType(): ESCH_PrimitiveLineType | null;`
- **getstate_linewidth**: `function getState_LineWidth(): number | null;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): ESCH_PrimitiveType;`
- **isasync**: `function isAsync(): boolean;`
- **setstate_busname**: `function setState_BusName(busName: string): ISCH_PrimitiveBus;`
- **setstate_color**: `function setState_Color(color: string | null): ISCH_PrimitiveBus;`
- **setstate_line**: `function setState_Line(line: Array<number> | Array<Array<number>>): ISCH_PrimitiveBus;`
- **setstate_linetype**: `function setState_LineType(lineType: ESCH_PrimitiveLineType | null): ISCH_PrimitiveBus;`
- **setstate_linewidth**: `function setState_LineWidth(lineWidth: number | null): ISCH_PrimitiveBus;`
- **toasync**: `function toAsync(): ISCH_PrimitiveBus;`
- **tosync**: `function toSync(): ISCH_PrimitiveBus;`

---

## ISCH_PrimitiveCbbSymbolComponent

Reuse block symbol primitive

```typescript
class ISCH_PrimitiveCbbSymbolComponent extends ISCH_PrimitiveComponent
```

- **done**: `function done(): Promise<ISCH_PrimitiveCbbSymbolComponent>;`
- **getstate_cbb**: `function getState_Cbb(): ISCH_CbbInfo;`
- **getstate_cbbsymbol**: `function getState_CbbSymbol(): ISCH_CbbSymbolInfo;`
- **reset**: `function reset(): Promise<ISCH_PrimitiveCbbSymbolComponent>;`

---

## ISCH_PrimitiveCircle

Circle primitive

```typescript
class ISCH_PrimitiveCircle implements ISCH_Primitive
```

- **done**: `function done(): Promise<ISCH_PrimitiveCircle>;`
- **getstate_centerx**: `function getState_CenterX(): number;`
- **getstate_centery**: `function getState_CenterY(): number;`
- **getstate_color**: `function getState_Color(): string | null;`
- **getstate_fillcolor**: `function getState_FillColor(): string | null;`
- **getstate_fillstyle**: `function getState_FillStyle(): ESCH_PrimitiveFillStyle | null;`
- **getstate_linetype**: `function getState_LineType(): ESCH_PrimitiveLineType | null;`
- **getstate_linewidth**: `function getState_LineWidth(): number | null;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): ESCH_PrimitiveType;`
- **getstate_radius**: `function getState_Radius(): number;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<ISCH_PrimitiveCircle>;`
- **setstate_centerx**: `function setState_CenterX(centerX: number): ISCH_PrimitiveCircle;`
- **setstate_centery**: `function setState_CenterY(centerY: number): ISCH_PrimitiveCircle;`
- **setstate_color**: `function setState_Color(color: string | null): ISCH_PrimitiveCircle;`
- **setstate_fillcolor**: `function setState_FillColor(fillColor: string | null): ISCH_PrimitiveCircle;`
- **setstate_fillstyle**: `function setState_FillStyle(fillStyle: ESCH_PrimitiveFillStyle | null): ISCH_PrimitiveCircle;`
- **setstate_linetype**: `function setState_LineType(lineType: ESCH_PrimitiveLineType | null): ISCH_PrimitiveCircle;`
- **setstate_linewidth**: `function setState_LineWidth(lineWidth: number | null): ISCH_PrimitiveCircle;`
- **setstate_radius**: `function setState_Radius(radius: number): ISCH_PrimitiveCircle;`
- **toasync**: `function toAsync(): ISCH_PrimitiveCircle;`
- **tosync**: `function toSync(): ISCH_PrimitiveCircle;`

---

## ISCH_PrimitiveComponent

Device primitive

```typescript
class ISCH_PrimitiveComponent implements ISCH_Primitive
```

- **async**: `function async: boolean;`
- **designator**: `function designator?: string;`
- **done**: `function done(): Promise<ISCH_PrimitiveComponent>;`
- **getallpins**: `function getAllPins(): Promise<Array<ISCH_PrimitiveComponentPin> | undefined>;`
- **getstate_addintobom**: `function getState_AddIntoBom(): boolean | undefined;`
- **getstate_addintopcb**: `function getState_AddIntoPcb(): boolean | undefined;`
- **getstate_component**: `function getState_Component(): ISCH_LibraryObjectInfo | undefined;`
- **getstate_componenttype**: `function getState_ComponentType(): ESCH_PrimitiveComponentType;`
- **getstate_designator**: `function getState_Designator(): string | undefined;`
- **getstate_footprint**: `function getState_Footprint(): ISCH_LibraryObjectInfo | undefined;`
- **getstate_manufacturer**: `function getState_Manufacturer(): string | undefined;`
- **getstate_manufacturerid**: `function getState_ManufacturerId(): string | undefined;`
- **getstate_mirror**: `function getState_Mirror(): boolean;`
- **getstate_name**: `function getState_Name(): string | undefined;`
- **getstate_net**: `function getState_Net(): string | undefined;`
- **getstate_otherproperty**: `function getState_OtherProperty(): Record<string, string | number | boolean> | undefined;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): ESCH_PrimitiveType;`
- **getstate_rotation**: `function getState_Rotation(): number;`
- **getstate_subpartname**: `function getState_SubPartName(): string | undefined;`
- **getstate_supplier**: `function getState_Supplier(): string | undefined;`
- **getstate_supplierid**: `function getState_SupplierId(): string | undefined;`
- **getstate_symbol**: `function getState_Symbol(): ISCH_LibraryObjectInfo | undefined;`
- **getstate_uniqueid**: `function getState_UniqueId(): string | undefined;`
- **getstate_x**: `function getState_X(): number;`
- **getstate_y**: `function getState_Y(): number;`
- **isasync**: `function isAsync(): boolean;`
- **mirror**: `function mirror: boolean;`
- **name**: `function name?: string;`
- **otherproperty**: `function otherProperty?: Record<string, string | number | boolean>;`
- **primitiveid**: `function primitiveId?: string;`
- **reset**: `function reset(): Promise<ISCH_PrimitiveComponent>;`
- **rotation**: `function rotation: number;`
- **setstate_addintobom**: `function setState_AddIntoBom(addIntoBom: boolean | undefined): ISCH_PrimitiveComponent;`
- **setstate_addintopcb**: `function setState_AddIntoPcb(addIntoPcb: boolean | undefined): ISCH_PrimitiveComponent;`
- **setstate_designator**: `function setState_Designator(designator: string | undefined): ISCH_PrimitiveComponent;`
- **setstate_manufacturer**: `function setState_Manufacturer(manufacturer: string | undefined): ISCH_PrimitiveComponent;`
- **setstate_manufacturerid**: `function setState_ManufacturerId(manufacturerId: string | undefined): ISCH_PrimitiveComponent;`
- **setstate_mirror**: `function setState_Mirror(mirror: boolean): ISCH_PrimitiveComponent;`
- **setstate_name**: `function setState_Name(name: string | undefined): ISCH_PrimitiveComponent;`
- **setstate_net**: `function setState_Net(net: string | undefined): ISCH_PrimitiveComponent;`
- **setstate_otherproperty**: `function setState_OtherProperty( 	otherProperty: Record<string, string | number | boolean>, ): ISCH_PrimitiveComponent;`
- **setstate_rotation**: `function setState_Rotation(rotation: number): ISCH_PrimitiveComponent;`
- **setstate_supplier**: `function setState_Supplier(supplier: string | undefined): ISCH_PrimitiveComponent;`
- **setstate_supplierid**: `function setState_SupplierId(supplierId: string | undefined): ISCH_PrimitiveComponent;`
- **setstate_uniqueid**: `function setState_UniqueId(uniqueId: string | undefined): ISCH_PrimitiveComponent;`
- **setstate_x**: `function setState_X(x: number): ISCH_PrimitiveComponent;`
- **setstate_y**: `function setState_Y(y: number): ISCH_PrimitiveComponent;`
- **toasync**: `function toAsync(): ISCH_PrimitiveComponent;`
- **tosync**: `function toSync(): ISCH_PrimitiveComponent;`
- **x**: `function x: number;`
- **y**: `function y: number;`

---

## ISCH_PrimitiveComponentPin

Device pin primitive

> A device pin primitive is a special primitive. It refers to the pin associated with a symbol on the schematic canvas For a device pin primitive, only the `pinNumber` and `noConnected` properties can be changed; all other properties are read-only. And you can only obtain a device pin primitive through [the getAllPinsByPrimitiveId method of the device class](classes/SCH_PrimitiveComponent.md) or [the getAllPins method of the device primitive](classes/ISCH_PrimitiveComponent.md)

```typescript
class ISCH_PrimitiveComponentPin extends ISCH_PrimitivePin
```

- **done**: `function done(): Promise<ISCH_PrimitiveComponentPin>;`
- **primitivetype**: `function readonly primitiveType: ESCH_PrimitiveType.COMPONENT_PIN;`

---

## ISCH_PrimitiveGenericPort

网络端口图元

```typescript
class ISCH_PrimitiveGenericPort implements ISCH_Primitive
```

- **done**: `function done(): Promise<ISCH_PrimitiveGenericPort>;`
- **getstate_fillcolor**: `function getState_FillColor(): string | null;`
- **getstate_fontcolor**: `function getState_FontColor(): string | null;`
- **getstate_fontfamily**: `function getState_FontFamily(): string | null;`
- **getstate_fontsize**: `function getState_FontSize(): number | null;`
- **getstate_harnesstype**: `function getState_HarnessType(): string | null;`
- **getstate_height**: `function getState_Height(): number | null;`
- **getstate_iotype**: `function getState_IoType(): ESCH_PrimitiveGenericPortIoType | null;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): ESCH_PrimitiveType;`
- **getstate_rotation**: `function getState_Rotation(): number | null;`
- **getstate_strokecolor**: `function getState_StrokeColor(): string | null;`
- **getstate_strokestyle**: `function getState_StrokeStyle(): ESCH_PrimitiveGenericPortStrokeStyle | null;`
- **getstate_strokewidth**: `function getState_StrokeWidth(): number | null;`
- **getstate_textalign**: `function getState_TextAlign(): ESCH_PrimitiveGenericPortTextAlign | null;`
- **getstate_value**: `function getState_Value(): string;`
- **getstate_width**: `function getState_Width(): number | null;`
- **getstate_x**: `function getState_X(): number;`
- **getstate_y**: `function getState_Y(): number;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<ISCH_PrimitiveGenericPort>;`
- **setstate_fillcolor**: `function setState_FillColor(fillColor: string | null): ISCH_PrimitiveGenericPort;`
- **setstate_fontcolor**: `function setState_FontColor(fontColor: string | null): ISCH_PrimitiveGenericPort;`
- **setstate_fontfamily**: `function setState_FontFamily(fontFamily: string | null): ISCH_PrimitiveGenericPort;`
- **setstate_fontsize**: `function setState_FontSize(fontSize: number | null): ISCH_PrimitiveGenericPort;`
- **setstate_harnesstype**: `function setState_HarnessType(harnessType: string | null): ISCH_PrimitiveGenericPort;`
- **setstate_height**: `function setState_Height(height: number | null): ISCH_PrimitiveGenericPort;`
- **setstate_iotype**: `function setState_IoType(ioType: ESCH_PrimitiveGenericPortIoType | null): ISCH_PrimitiveGenericPort;`
- **setstate_rotation**: `function setState_Rotation(rotation: number | null): ISCH_PrimitiveGenericPort;`
- **setstate_strokecolor**: `function setState_StrokeColor(strokeColor: string | null): ISCH_PrimitiveGenericPort;`
- **setstate_strokestyle**: `function setState_StrokeStyle( 	strokeStyle: ESCH_PrimitiveGenericPortStrokeStyle | null, ): ISCH_PrimitiveGenericPort;`
- **setstate_strokewidth**: `function setState_StrokeWidth(strokeWidth: number | null): ISCH_PrimitiveGenericPort;`
- **setstate_textalign**: `function setState_TextAlign( 	textAlign: ESCH_PrimitiveGenericPortTextAlign | null, ): ISCH_PrimitiveGenericPort;`
- **setstate_value**: `function setState_Value(value: string): ISCH_PrimitiveGenericPort;`
- **setstate_width**: `function setState_Width(width: number | null): ISCH_PrimitiveGenericPort;`
- **setstate_x**: `function setState_X(x: number): ISCH_PrimitiveGenericPort;`
- **setstate_y**: `function setState_Y(y: number): ISCH_PrimitiveGenericPort;`
- **toasync**: `function toAsync(): ISCH_PrimitiveGenericPort;`
- **tosync**: `function toSync(): ISCH_PrimitiveGenericPort;`

---

## ISCH_PrimitiveObject

Binary embedded object primitive

```typescript
class ISCH_PrimitiveObject implements ISCH_Primitive
```

- **done**: `function done(): Promise<ISCH_PrimitiveObject>;`
- **getstate_content**: `function getState_Content(): File | string;`
- **getstate_filename**: `function getState_FileName(): string;`
- **getstate_height**: `function getState_Height(): number;`
- **getstate_mirror**: `function getState_Mirror(): boolean;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): ESCH_PrimitiveType;`
- **getstate_rotation**: `function getState_Rotation(): number;`
- **getstate_startx**: `function getState_StartX(): number;`
- **getstate_starty**: `function getState_StartY(): number;`
- **getstate_width**: `function getState_Width(): number;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<ISCH_PrimitiveObject>;`
- **setstate_content**: `function setState_Content(content: File | string): ISCH_PrimitiveObject;`
- **setstate_filename**: `function setState_FileName(fileName: string): ISCH_PrimitiveObject;`
- **setstate_height**: `function setState_Height(height: number): ISCH_PrimitiveObject;`
- **setstate_mirror**: `function setState_Mirror(mirror: boolean): ISCH_PrimitiveObject;`
- **setstate_rotation**: `function setState_Rotation(rotation: number): ISCH_PrimitiveObject;`
- **setstate_startx**: `function setState_StartX(startX: number): ISCH_PrimitiveObject;`
- **setstate_starty**: `function setState_StartY(startY: number): ISCH_PrimitiveObject;`
- **setstate_width**: `function setState_Width(width: number): ISCH_PrimitiveObject;`
- **toasync**: `function toAsync(): ISCH_PrimitiveObject;`
- **tosync**: `function toSync(): ISCH_PrimitiveObject;`

---

## ISCH_PrimitivePin

Pin primitive

> Pin primitives are only available in the symbol editor. In a schematic sheet, the pin associated with a symbol is called [a device pin primitive](classes/ISCH_PrimitiveComponentPin.md)

```typescript
class ISCH_PrimitivePin implements ISCH_Primitive
```

- **async**: `function async: boolean;`
- **done**: `function done(): Promise<ISCH_PrimitivePin>;`
- **getstate_noconnected**: `function getState_NoConnected(): boolean | undefined;`
- **getstate_otherproperty**: `function getState_OtherProperty(): Record<string, string | number | boolean> | undefined;`
- **getstate_pincolor**: `function getState_PinColor(): string | null;`
- **getstate_pinlength**: `function getState_PinLength(): number;`
- **getstate_pinname**: `function getState_PinName(): string;`
- **getstate_pinnumber**: `function getState_PinNumber(): string;`
- **getstate_pinshape**: `function getState_PinShape(): ESCH_PrimitivePinShape;`
- **getstate_pintype**: `function getState_pinType(): ESCH_PrimitivePinType;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): ESCH_PrimitiveType;`
- **getstate_rotation**: `function getState_Rotation(): number;`
- **getstate_x**: `function getState_X(): number;`
- **getstate_y**: `function getState_Y(): number;`
- **isasync**: `function isAsync(): boolean;`
- **noconnected**: `function noConnected?: boolean;`
- **otherproperty**: `function otherProperty?: Record<string, string | number | boolean>;`
- **pincolor**: `function pinColor: string | null;`
- **pinlength**: `function pinLength: number;`
- **pinname**: `function pinName: string;`
- **pinnumber**: `function pinNumber: string;`
- **pinshape**: `function pinShape: ESCH_PrimitivePinShape;`
- **pintype**: `function pinType: ESCH_PrimitivePinType;`
- **primitiveid**: `function primitiveId?: string;`
- **primitivetype**: `function readonly primitiveType: ESCH_PrimitiveType;`
- **reset**: `function reset(): Promise<ISCH_PrimitivePin>;`
- **rotation**: `function rotation: number;`
- **setstate_noconnected**: `function setState_NoConnected(noConnected: boolean): ISCH_PrimitivePin;`
- **setstate_otherproperty**: `function setState_OtherProperty( 	otherProperty: Record<string, string | number | boolean>, ): ISCH_PrimitivePin;`
- **setstate_pincolor**: `function setState_PinColor(pinColor: string | null): ISCH_PrimitivePin;`
- **setstate_pinlength**: `function setState_PinLength(pinLength: number): ISCH_PrimitivePin;`
- **setstate_pinname**: `function setState_PinName(pinName: string): ISCH_PrimitivePin;`
- **setstate_pinnumber**: `function setState_PinNumber(pinNumber: string): ISCH_PrimitivePin;`
- **setstate_pinshape**: `function setState_PinShape(pinShape: ESCH_PrimitivePinShape): ISCH_PrimitivePin;`
- **setstate_pintype**: `function setState_PinType(pinType: ESCH_PrimitivePinType): ISCH_PrimitivePin;`
- **setstate_rotation**: `function setState_Rotation(rotation: number): ISCH_PrimitivePin;`
- **setstate_x**: `function setState_X(x: number): ISCH_PrimitivePin;`
- **setstate_y**: `function setState_Y(y: number): ISCH_PrimitivePin;`
- **toasync**: `function toAsync(): ISCH_PrimitivePin;`
- **tosync**: `function toSync(): ISCH_PrimitivePin;`
- **x**: `function x: number;`
- **y**: `function y: number;`

---

## ISCH_PrimitivePolygon

Polygon (polyline) primitive

```typescript
class ISCH_PrimitivePolygon implements ISCH_Primitive
```

- **done**: `function done(): Promise<ISCH_PrimitivePolygon>;`
- **getstate_color**: `function getState_Color(): string | null;`
- **getstate_fillcolor**: `function getState_FillColor(): string | null;`
- **getstate_line**: `function getState_Line(): Array<number>;`
- **getstate_linetype**: `function getState_LineType(): ESCH_PrimitiveLineType | null;`
- **getstate_linewidth**: `function getState_LineWidth(): number | null;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): ESCH_PrimitiveType;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<ISCH_PrimitivePolygon>;`
- **setstate_color**: `function setState_Color(color: string | null): ISCH_PrimitivePolygon;`
- **setstate_fillcolor**: `function setState_FillColor(fillColor: string | null): ISCH_PrimitivePolygon;`
- **setstate_line**: `function setState_Line(line: Array<number>): ISCH_PrimitivePolygon;`
- **setstate_linetype**: `function setState_LineType(lineType: ESCH_PrimitiveLineType | null): ISCH_PrimitivePolygon;`
- **setstate_linewidth**: `function setState_LineWidth(lineWidth: number | null): ISCH_PrimitivePolygon;`
- **toasync**: `function toAsync(): ISCH_PrimitivePolygon;`
- **tosync**: `function toSync(): ISCH_PrimitivePolygon;`

---

## ISCH_PrimitiveRectangle

Rectangle primitive

```typescript
class ISCH_PrimitiveRectangle implements ISCH_Primitive
```

- **done**: `function done(): Promise<ISCH_PrimitiveRectangle>;`
- **getstate_bindschematicpageuuid**: `function getState_BindSchematicPageUuid(): string | null;`
- **getstate_color**: `function getState_Color(): string | null;`
- **getstate_cornerradius**: `function getState_CornerRadius(): number;`
- **getstate_fillcolor**: `function getState_FillColor(): string | null;`
- **getstate_fillstyle**: `function getState_FillStyle(): ESCH_PrimitiveFillStyle | null;`
- **getstate_height**: `function getState_Height(): number;`
- **getstate_linetype**: `function getState_LineType(): ESCH_PrimitiveLineType | null;`
- **getstate_linewidth**: `function getState_LineWidth(): number | null;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): ESCH_PrimitiveType;`
- **getstate_rotation**: `function getState_Rotation(): number;`
- **getstate_topleftx**: `function getState_TopLeftX(): number;`
- **getstate_toplefty**: `function getState_TopLeftY(): number;`
- **getstate_width**: `function getState_Width(): number;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<ISCH_PrimitiveRectangle>;`
- **setstate_bindschematicpageuuid**: `function setState_BindSchematicPageUuid( 	bindSchematicPageUuid: string | null, ): ISCH_PrimitiveRectangle;`
- **setstate_color**: `function setState_Color(color: string | null): ISCH_PrimitiveRectangle;`
- **setstate_cornerradius**: `function setState_CornerRadius(cornerRadius: number): ISCH_PrimitiveRectangle;`
- **setstate_fillcolor**: `function setState_FillColor(fillColor: string | null): ISCH_PrimitiveRectangle;`
- **setstate_fillstyle**: `function setState_FillStyle(fillStyle: ESCH_PrimitiveFillStyle | null): ISCH_PrimitiveRectangle;`
- **setstate_height**: `function setState_Height(height: number): ISCH_PrimitiveRectangle;`
- **setstate_linetype**: `function setState_LineType(lineType: ESCH_PrimitiveLineType | null): ISCH_PrimitiveRectangle;`
- **setstate_linewidth**: `function setState_LineWidth(lineWidth: number | null): ISCH_PrimitiveRectangle;`
- **setstate_rotation**: `function setState_Rotation(rotation: number): ISCH_PrimitiveRectangle;`
- **setstate_topleftx**: `function setState_TopLeftX(topLeftX: number): ISCH_PrimitiveRectangle;`
- **setstate_toplefty**: `function setState_TopLeftY(topLeftY: number): ISCH_PrimitiveRectangle;`
- **setstate_width**: `function setState_Width(width: number): ISCH_PrimitiveRectangle;`
- **toasync**: `function toAsync(): ISCH_PrimitiveRectangle;`
- **tosync**: `function toSync(): ISCH_PrimitiveRectangle;`

---

## ISCH_PrimitiveText

Text primitive

```typescript
class ISCH_PrimitiveText implements ISCH_Primitive
```

- **done**: `function done(): Promise<ISCH_PrimitiveText>;`
- **getstate_alignmode**: `function getState_AlignMode(): ESCH_PrimitiveTextAlignMode;`
- **getstate_bold**: `function getState_Bold(): boolean;`
- **getstate_content**: `function getState_Content(): string;`
- **getstate_fontname**: `function getState_FontName(): string | null;`
- **getstate_fontsize**: `function getState_FontSize(): number | null;`
- **getstate_italic**: `function getState_Italic(): boolean;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): ESCH_PrimitiveType;`
- **getstate_rotation**: `function getState_Rotation(): number;`
- **getstate_textcolor**: `function getState_TextColor(): string | null;`
- **getstate_underline**: `function getState_UnderLine(): boolean;`
- **getstate_x**: `function getState_X(): number;`
- **getstate_y**: `function getState_Y(): number;`
- **isasync**: `function isAsync(): boolean;`
- **reset**: `function reset(): Promise<ISCH_PrimitiveText>;`
- **setstate_alignmode**: `function setState_AlignMode(alignMode: ESCH_PrimitiveTextAlignMode): ISCH_PrimitiveText;`
- **setstate_bold**: `function setState_Bold(bold: boolean): ISCH_PrimitiveText;`
- **setstate_content**: `function setState_Content(content: string): ISCH_PrimitiveText;`
- **setstate_fontname**: `function setState_FontName(fontName: string | null): ISCH_PrimitiveText;`
- **setstate_fontsize**: `function setState_FontSize(fontSize: number | null): ISCH_PrimitiveText;`
- **setstate_italic**: `function setState_Italic(italic: boolean): ISCH_PrimitiveText;`
- **setstate_rotation**: `function setState_Rotation(rotation: number): ISCH_PrimitiveText;`
- **setstate_textcolor**: `function setState_TextColor(textColor: string | null): ISCH_PrimitiveText;`
- **setstate_underline**: `function setState_UnderLine(underLine: boolean): ISCH_PrimitiveText;`
- **setstate_x**: `function setState_X(x: number): ISCH_PrimitiveText;`
- **setstate_y**: `function setState_Y(y: number): ISCH_PrimitiveText;`
- **toasync**: `function toAsync(): ISCH_PrimitiveText;`
- **tosync**: `function toSync(): ISCH_PrimitiveText;`

---

## ISCH_PrimitiveWire

Wire primitive

> Unresolved issues: The `ISCH_PrimitiveWire.net` global net name property involves multi-sheet refresh, so the currently obtained value may be \*\*incorrect\*\*. When you try to set multiple names for a wire or bus (by placing multiple net labels), the obtained `net` property may not be the latest. You need to wait for the canvas event to asynchronously refresh the global nets before reading it again.

```typescript
class ISCH_PrimitiveWire implements ISCH_Primitive
```

- **done**: `function done(): Promise<ISCH_PrimitiveWire>;`
- **getstate_color**: `function getState_Color(): string | null;`
- **getstate_line**: `function getState_Line(): Array<number> | Array<Array<number>>;`
- **getstate_linetype**: `function getState_LineType(): ESCH_PrimitiveLineType | null;`
- **getstate_linewidth**: `function getState_LineWidth(): number | null;`
- **getstate_net**: `function getState_Net(): string;`
- **getstate_primitiveid**: `function getState_PrimitiveId(): string;`
- **getstate_primitivetype**: `function getState_PrimitiveType(): ESCH_PrimitiveType;`
- **isasync**: `function isAsync(): boolean;`
- **setstate_color**: `function setState_Color(color: string | null): ISCH_PrimitiveWire;`
- **setstate_line**: `function setState_Line(line: Array<number> | Array<Array<number>>): ISCH_PrimitiveWire;`
- **setstate_linetype**: `function setState_LineType(lineType: ESCH_PrimitiveLineType | null): ISCH_PrimitiveWire;`
- **setstate_linewidth**: `function setState_LineWidth(lineWidth: number | null): ISCH_PrimitiveWire;`
- **setstate_net**: `function setState_Net(net: string): ISCH_PrimitiveWire;`
- **toasync**: `function toAsync(): ISCH_PrimitiveWire;`
- **tosync**: `function toSync(): ISCH_PrimitiveWire;`

---

## LIB_3DModel

Comprehensive library / 3D model class

```typescript
class LIB_3DModel
```

- **copy**: `function copy( 	modelUuid: string, 	libraryUuid: string, 	targetLibraryUuid: string, 	targetClassification?: ILIB_ClassificationIndex | Array<string>, 	newModelName?: string, ): Promise<string | undefined>;`
- **create**: `function create( 	libraryUuid: string, 	modelFile: Blob, 	classification?: ILIB_ClassificationIndex | Array<string>, 	unit?: 		| ESYS_Unit.MILLIMETER 		| ESYS_Unit.CENTIMETER 		| ESYS_Unit.METER 		| ESYS_Unit.MIL 		| ESYS_Unit.INCH, ): Promise<Array<string> | undefined>;`
- **delete**: `function delete(modelUuid: string, libraryUuid: string): Promise<boolean | undefined>;`
- **get**: `function get(modelUuid: string, libraryUuid?: string): Promise<ILIB_3DModelItem | undefined>;`
- **modify**: `function modify( 	modelUuid: string, 	libraryUuid: string, 	modelName?: string, 	classification?: ILIB_ClassificationIndex | Array<string> | null, 	description?: string | null, ): Promise<boolean>;`
- **search**: `function search( 	key: string, 	libraryUuid?: string, 	classification?: ILIB_ClassificationIndex | Array<string>, 	itemsOfPage?: number, 	page?: number, ): Promise<Array<ILIB_3DModelSearchItem>>;`

---

## LIB_Cbb

Comprehensive library / reuse block class

```typescript
class LIB_Cbb
```

- **copy**: `function copy( 	cbbUuid: string, 	libraryUuid: string, 	targetLibraryUuid: string, 	targetClassification?: ILIB_ClassificationIndex | Array<string>, 	newCbbName?: string, ): Promise<string | undefined>;`
- **create**: `function create( 	libraryUuid: string, 	cbbName: string, 	classification?: ILIB_ClassificationIndex | Array<string>, 	description?: string, ): Promise<string | undefined>;`
- **delete**: `function delete(cbbUuid: string, libraryUuid: string): Promise<boolean | undefined>;`
- **get**: `function get(cbbUuid: string, libraryUuid?: string): Promise<ILIB_CbbItem | undefined>;`
- **modify**: `function modify( 	cbbUuid: string, 	libraryUuid: string, 	cbbName?: string, 	classification?: ILIB_ClassificationIndex | Array<string> | null, 	description?: string | null, ): Promise<boolean>;`
- **openprojectineditor**: `function openProjectInEditor(cbbUuid: string, libraryUuid: string): Promise<boolean>;`
- **opensymbolineditor**: `function openSymbolInEditor( 	cbbUuid: string, 	libraryUuid: string, 	splitScreenId?: string, ): Promise<string | undefined>;`
- **search**: `function search( 	key: string, 	libraryUuid?: string, 	classification?: ILIB_ClassificationIndex | Array<string>, 	itemsOfPage?: number, 	page?: number, ): Promise<Array<ILIB_CbbSearchItem>>;`

---

## LIB_Classification

Comprehensive library / library classification index class

```typescript
class LIB_Classification
```

- **createprimary**: `function createPrimary( 	libraryUuid: string, 	libraryType: ELIB_LibraryType, 	primaryClassificationName: string, ): Promise<ILIB_ClassificationIndex | undefined>;`
- **createsecondary**: `function createSecondary( 	libraryUuid: string, 	libraryType: ELIB_LibraryType, 	primaryClassificationUuid: string, 	secondaryClassificationName: string, ): Promise<ILIB_ClassificationIndex | undefined>;`
- **deletebyindex**: `function deleteByIndex(classificationIndex: ILIB_ClassificationIndex): Promise<boolean>;`
- **deletebyuuid**: `function deleteByUuid(libraryUuid: string, classificationUuid: string): Promise<boolean>;`
- **getallclassificationtree**: `function getAllClassificationTree( 	libraryUuid: string, 	libraryType: ELIB_LibraryType, ): Promise<Array<ILIB_ClassificationTreeNode>>;`
- **getindexbyname**: `function getIndexByName( 	libraryUuid: string, 	libraryType: ELIB_LibraryType, 	primaryClassificationName: string, 	secondaryClassificationName?: string, ): Promise<ILIB_ClassificationIndex | undefined>;`
- **getnamebyindex**: `function getNameByIndex( 	classificationIndex: ILIB_ClassificationIndex, ): Promise<ILIB_ClassificationNameInfo | undefined>;`
- **getnamebyuuid**: `function getNameByUuid( 	libraryUuid: string, 	libraryType: ELIB_LibraryType, 	primaryClassificationUuid: string, 	secondaryClassificationUuid?: string, ): Promise<ILIB_ClassificationNameInfo | undefined>;`

---

## LIB_Device

Comprehensive library / device class

```typescript
class LIB_Device
```

- **batchsearchdevices**: `function batchSearchDevices( 	options: ILIB_DeviceBatchSearchOptions, ): Promise<Array<ILIB_DeviceBatchSearchGroup>>;`
- **copy**: `function copy( 	deviceUuid: string, 	libraryUuid: string, 	targetLibraryUuid: string, 	targetClassification?: ILIB_ClassificationIndex | Array<string>, 	newDeviceName?: string, ): Promise<string | undefined>;`
- **create**: `function create( 	libraryUuid: string, 	deviceName: string, 	classification?: ILIB_ClassificationIndex | Array<string>, 	association?: ILIB_DeviceAssociation, 	description?: string, 	property?: ILIB_DeviceExtendPropertyItem, ): Promise<string | undefined>;`
- **delete**: `function delete(deviceUuid: string, libraryUuid: string): Promise<boolean | undefined>;`
- **get**: `function get(deviceUuid: string, libraryUuid?: string): Promise<ILIB_DeviceItem | undefined>;`
- **getbylcscids**: `function getByLcscIds<T extends boolean>( 	lcscIds: string, 	libraryUuid?: string, 	allowMultiMatch?: T, ): Promise<T extends true ? Array<ILIB_DeviceSearchItem> : ILIB_DeviceSearchItem | undefined>;`
- **getbylcscids_1**: `function getByLcscIds( 	lcscIds: Array<string>, 	libraryUuid?: string, 	allowMultiMatch?: boolean, ): Promise<Array<ILIB_DeviceSearchItem>>;`
- **modify**: `function modify( 	deviceUuid: string, 	libraryUuid: string, 	deviceName?: string, 	classification?: ILIB_ClassificationIndex | Array<string> | null, 	association?: ILIB_DeviceModifyAssociation, 	description?: string | null, 	property?: ILIB_DeviceModifyProperty, ): Promise<boolean>;`
- **search**: `function search( 	key: string, 	libraryUuid?: string, 	classification?: ILIB_ClassificationIndex | Array<string>, 	symbolType?: ELIB_SymbolType, 	itemsOfPage?: number, 	page?: number, ): Promise<Array<ILIB_DeviceSearchItem>>;`
- **searchbyproperties**: `function searchByProperties( 	properties: ILIB_DevicePropertiesForSearch, 	libraryUuid?: string, 	classification?: Array<string>, 	symbolType?: ELIB_SymbolType, 	itemsOfPage?: number, 	page?: number, ): Promise<Array<ILIB_DeviceSearchItem>>;`

---

## LIB_Footprint

Comprehensive library / footprint class

```typescript
class LIB_Footprint
```

- **copy**: `function copy( 	footprintUuid: string, 	libraryUuid: string, 	targetLibraryUuid: string, 	targetClassification?: ILIB_ClassificationIndex | Array<string>, 	newFootprintName?: string, ): Promise<string | undefined>;`
- **create**: `function create( 	libraryUuid: string, 	footprintName: string, 	classification?: ILIB_ClassificationIndex | Array<string>, 	description?: string, 	otherProperty?: Record<string, boolean | number | string | undefined>, 	model3D?: ILIB_FootprintModel3D, ): Promise<string | undefined>;`
- **delete**: `function delete(footprintUuid: string, libraryUuid: string): Promise<boolean | undefined>;`
- **generatefootprintbywizard**: `function generateFootprintByWizard(params: TLIB_FootprintWizardParams): Promise<boolean>;`
- **get**: `function get(footprintUuid: string, libraryUuid?: string): Promise<ILIB_FootprintItem | undefined>;`
- **getdocumentsource**: `function getDocumentSource( 	footprintUuid: string, 	libraryUuid?: string, ): Promise<string | undefined>;`
- **getgeometry**: `function getGeometry( 	footprintUuid: string, 	libraryUuid: string, ): Promise<ILIB_FootprintGeometry | undefined>;`
- **getrenderimage**: `function getRenderImage(source: ILIB_FootprintRenderImageSource): Promise<Blob | undefined>;`
- **modify**: `function modify( 	footprintUuid: string, 	libraryUuid: string, 	footprintName?: string, 	classification?: ILIB_ClassificationIndex | Array<string> | null, 	description?: string | null, 	otherProperty?: Record<string, boolean | number | string | undefined | null>, 	model3D?: ILIB_FootprintModel3D, ): Promise<boolean>;`
- **openineditor**: `function openInEditor( 	footprintUuid: string, 	libraryUuid: string, 	splitScreenId?: string, ): Promise<string | undefined>;`
- **search**: `function search( 	key: string, 	libraryUuid?: string, 	classification?: ILIB_ClassificationIndex | Array<string>, 	itemsOfPage?: number, 	page?: number, ): Promise<Array<ILIB_FootprintSearchItem>>;`
- **searchbyproperties**: `function searchByProperties( 	properties: ILIB_FootprintPropertiesForSearch, 	libraryUuid?: string, ): Promise<Array<ILIB_FootprintSearchItem>>;`
- **updatedocumentsource**: `function updateDocumentSource( 	footprintUuid: string, 	libraryUuid: string, 	documentSource: string, ): Promise<boolean | undefined>;`

---

## LIB_LibrariesList

Comprehensive library / library list class

> All APIs here are based on the current workspace environment of the editor. To switch to another workspace, use the [DMT\_Workspace.toggleToWorkspace()](classes/DMT_Workspace.md) API

```typescript
class LIB_LibrariesList
```

- **getalllibrarieslist**: `function getAllLibrariesList(): Promise<Array<ILIB_LibraryInfo>>;`
- **getfavoritelibraryuuid**: `function getFavoriteLibraryUuid(): Promise<string | undefined>;`
- **getlibrariesreadystate**: `function getLibrariesReadyState(): Promise<ELIB_LibrariesReadyState>;`
- **getpersonallibraryuuid**: `function getPersonalLibraryUuid(): Promise<string | undefined>;`
- **getprojectlibraryuuid**: `function getProjectLibraryUuid(): Promise<string | undefined>;`
- **getsystemlibraryuuid**: `function getSystemLibraryUuid(): Promise<string | undefined>;`
- **registerextendlibrary**: `function registerExtendLibrary( 	title: string, 	libraryFunctions: ILIB_RegisterExtendLibraryFunctions, 	props?: ILIB_RegisterExtendLibraryProps, ): Promise<string | undefined>;`

---

## LIB_PanelLibrary

Comprehensive library / panel library class

```typescript
class LIB_PanelLibrary
```

- **copy**: `function copy( 	panelLibraryUuid: string, 	libraryUuid: string, 	targetLibraryUuid: string, 	targetClassification?: ILIB_ClassificationIndex | Array<string>, 	newPanelLibraryName?: string, ): Promise<string | undefined>;`
- **create**: `function create( 	libraryUuid: string, 	panelLibraryName: string, 	classification?: ILIB_ClassificationIndex | Array<string>, 	description?: string, ): Promise<string | undefined>;`
- **delete**: `function delete(panelLibraryUuid: string, libraryUuid: string): Promise<boolean | undefined>;`
- **get**: `function get( 	panelLibraryUuid: string, 	libraryUuid?: string, ): Promise<ILIB_PanelLibraryItem | undefined>;`
- **modify**: `function modify( 	panelLibraryUuid: string, 	libraryUuid: string, 	panelLibraryName?: string, 	classification?: ILIB_ClassificationIndex | Array<string> | null, 	description?: string | null, ): Promise<boolean>;`
- **openineditor**: `function openInEditor( 	panelLibraryUuid: string, 	libraryUuid: string, 	splitScreenId?: string, ): Promise<string | undefined>;`
- **search**: `function search( 	key: string, 	libraryUuid?: string, 	classification?: ILIB_ClassificationIndex | Array<string>, 	itemsOfPage?: number, 	page?: number, ): Promise<Array<ILIB_PanelLibrarySearchItem>>;`

---

## LIB_SelectControl

Comprehensive library / selection control class

```typescript
class LIB_SelectControl
```

- **getselectedlibraryrowinfo**: `function getSelectedLibraryRowInfo(): Promise<ILIB_LibraryItem | undefined>;`

---

## LIB_SimulationModel

Comprehensive library / simulation model class

```typescript
class LIB_SimulationModel
```

- **copy**: `function copy( 	simulationModelUuid: string, 	libraryUuid: string, 	targetLibraryUuid: string, 	targetClassification?: Array<string>, 	newSimulationModelName?: string, ): Promise<string | undefined>;`
- **create**: `function create( 	libraryUuid: string, 	model: ILIB_SimulationModelFileProps | ILIB_SimulationModelDataProps, 	classification?: Array<string>, 	description?: string, ): Promise<string | undefined>;`
- **delete**: `function delete(simulationModelUuid: string, libraryUuid: string): Promise<boolean | undefined>;`
- **get**: `function get( 	simulationModelUuid: string, 	libraryUuid?: string, ): Promise<ILIB_SimulationModelItem | undefined>;`
- **modify**: `function modify( 	simulationModelUuid: string, 	libraryUuid: string, 	modelProps?: ILIB_SimulationModelModifyProps, 	classification?: Array<string> | null, 	description?: string | null, ): Promise<boolean>;`
- **search**: `function search( 	key: string, 	libraryUuid?: string, 	classification?: Array<string>, 	simulationModelType?: ELIB_SimulationModelType, 	itemsOfPage?: number, 	page?: number, ): Promise<Array<ILIB_SimulationModelSearchItem>>;`

---

## LIB_Symbol

Comprehensive library / symbol class

```typescript
class LIB_Symbol
```

- **copy**: `function copy( 	symbolUuid: string, 	libraryUuid: string, 	targetLibraryUuid: string, 	targetClassification?: ILIB_ClassificationIndex | Array<string>, 	newSymbolName?: string, ): Promise<string | undefined>;`
- **create**: `function create( 	libraryUuid: string, 	symbolName: string, 	classification?: ILIB_ClassificationIndex | Array<string>, 	symbolType?: ELIB_SymbolType, 	description?: string, 	otherProperty?: Record<string, boolean | number | string | undefined>, ): Promise<string | undefined>;`
- **delete**: `function delete(symbolUuid: string, libraryUuid: string): Promise<boolean | undefined>;`
- **generatesymbolbywizard**: `function generateSymbolByWizard(params: TLIB_SymbolWizardParams): Promise<boolean>;`
- **get**: `function get(symbolUuid: string, libraryUuid?: string): Promise<ILIB_SymbolItem | undefined>;`
- **getdocumentsource**: `function getDocumentSource(symbolUuid: string, libraryUuid?: string): Promise<string | undefined>;`
- **getgeometry**: `function getGeometry( 	symbolUuid: string, 	libraryUuid: string, 	subPartName?: string, ): Promise<ILIB_SymbolGeometry | undefined>;`
- **getrenderimage**: `function getRenderImage(source: ILIB_SymbolRenderImageSource): Promise<Blob | undefined>;`
- **modify**: `function modify( 	symbolUuid: string, 	libraryUuid: string, 	symbolName?: string, 	classification?: ILIB_ClassificationIndex | Array<string> | null, 	description?: string | null, 	otherProperty?: Record<string, boolean | number | string | undefined | null>, ): Promise<boolean>;`
- **openineditor**: `function openInEditor( 	symbolUuid: string, 	libraryUuid: string, 	splitScreenId?: string, ): Promise<string | undefined>;`
- **search**: `function search( 	key: string, 	libraryUuid?: string, 	classification?: ILIB_ClassificationIndex | Array<string>, 	symbolType?: ELIB_SymbolType, 	itemsOfPage?: number, 	page?: number, ): Promise<Array<ILIB_SymbolSearchItem>>;`
- **searchbyproperties**: `function searchByProperties( 	properties: ILIB_SymbolPropertiesForSearch, 	libraryUuid?: string, ): Promise<Array<ILIB_SymbolSearchItem>>;`
- **updatedocumentsource**: `function updateDocumentSource( 	symbolUuid: string, 	libraryUuid: string, 	documentSource: string, ): Promise<boolean | undefined>;`

---

## PCB_3DPreview

PCB 3D 预览管理类

> 提供光栅化与光线追踪模式共用的引擎信息和相机控制接口

```typescript
class PCB_3DPreview
```

- **getcamera**: `function getCamera(): Promise<IPCB_3DPreviewCameraPose | null>;`
- **getengineinfo**: `function getEngineInfo(): Promise<IPCB_3DPreviewEngineInfo>;`
- **setcamera**: `function setCamera(config: IPCB_3DPreviewCameraPose): Promise<void>;`

---

## PCB_Dfm

PCB &amp; 封装 / 可制造性设计（DFM）类

> DFM 仅在\*\*私有化构建\*\*可用，其它构建下无法执行 DFM 检查 可先调用 [PCB\_Dfm.getDfmAvailability()](classes/PCB_Dfm.md) 探测当前环境是否支持 DFM，再决定是否调用其余接口

```typescript
class PCB_Dfm
```

- **checkdfm**: `function checkDfm(options?: IPCB_DfmCheckOptions): Promise<IPCB_DfmCheckResult>;`
- **getdfmavailability**: `function getDfmAvailability(): Promise<IPCB_DfmAvailability>;`
- **getdfmrules**: `function getDfmRules(): Promise<Array<IPCB_DfmRule>>;`

---

## PCB_Document

PCB &amp; footprint / document operation class

> Operations performed on the design document as a whole

```typescript
class PCB_Document
```

- **autolayout**: `function autoLayout(): Promise<IPCB_AutoLayoutResult>;`
- **autorouting**: `function autoRouting(props?: IPCB_AutoRoutingProps): Promise<IPCB_AutoRoutingResult>;`
- **begincommandgroup**: `function beginCommandGroup(name?: string): Promise<IPCB_CommandGroupResult>;`
- **cancelautojob**: `function cancelAutoJob(jobId: string): Promise<boolean>;`
- **clearrouting**: `function clearRouting(type?: 'all' | 'net' | 'connection'): Promise<boolean>;`
- **commitcommandgroup**: `function commitCommandGroup(groupId: string): Promise<boolean>;`
- **convertcanvasorigintodataorigin**: `function convertCanvasOriginToDataOrigin(x: number, y: number): Promise<IPCB_Point>;`
- **convertdataorigintocanvasorigin**: `function convertDataOriginToCanvasOrigin(x: number, y: number): Promise<IPCB_Point>;`
- **fanout**: `function fanout(options: IPCB_FanoutOptions): Promise<IPCB_FanoutResult>;`
- **getautojoblog**: `function getAutoJobLog(jobId: string): Promise<IPCB_AutoJobSnapshot>;`
- **getautojobstatus**: `function getAutoJobStatus(jobId: string): Promise<ISYS_JobStatus | undefined>;`
- **getcalculatingratlinestatus**: `function getCalculatingRatlineStatus(): Promise< 	EPCB_DocumentRatlineCalculatingActiveStatus | undefined >;`
- **getcanvasorigin**: `function getCanvasOrigin(): Promise<IPCB_CanvasOriginOffset>;`
- **getcanvasupdatecalculationstatus**: `function getCanvasUpdateCalculationStatus(): Promise< 	EPCB_DocumentCanvasUpdateCalculationActiveStatus | undefined >;`
- **getcurrentfilterconfiguration**: `function getCurrentFilterConfiguration(): Promise<Record<string, any> | undefined>;`
- **getprimitiveatpoint**: `function getPrimitiveAtPoint(x: number, y: number): Promise<IPCB_Primitive | undefined>;`
- **getprimitivesinregion**: `function getPrimitivesInRegion( 	left: number, 	right: number, 	top: number, 	bottom: number, 	leftToRight?: boolean, ): Promise<Array<IPCB_Primitive>>;`
- **getratlines**: `function getRatlines(options?: IPCB_RatlineQueryOptions): Promise<IPCB_PageResult<IPCB_Ratline>>;`
- **importautolayoutjsonfile**: `function importAutoLayoutJsonFile(autoLayoutFile: File): Promise<boolean>;`
- **importautoroutejsonfile**: `function importAutoRouteJsonFile(autoRouteFile: File): Promise<boolean>;`
- **importautoroutesesfile**: `function importAutoRouteSesFile(autoRouteFile: File): Promise<boolean>;`
- **importchanges**: `function importChanges(uuid?: string): Promise<boolean>;`
- **navigatetocoordinates**: `function navigateToCoordinates(x: number, y: number): Promise<boolean>;`
- **navigatetoregion**: `function navigateToRegion( 	left: number, 	right: number, 	top: number, 	bottom: number, ): Promise<boolean>;`
- **redolastcommandgroup**: `function redoLastCommandGroup(): Promise<boolean>;`
- **rollbackcommandgroup**: `function rollbackCommandGroup(groupId: string): Promise<boolean>;`
- **save**: `function save(): Promise<boolean>;`
- **setcanvasorigin**: `function setCanvasOrigin(offsetX: number, offsetY: number): Promise<boolean>;`
- **startautolayout**: `function startAutoLayout(): Promise<ISYS_JobHandle>;`
- **startautorouting**: `function startAutoRouting(props?: IPCB_AutoRoutingProps): Promise<ISYS_JobHandle>;`
- **startcalculatingratline**: `function startCalculatingRatline(): Promise<boolean>;`
- **startcanvasupdatecalculation**: `function startCanvasUpdateCalculation(): Promise<boolean>;`
- **stopcalculatingratline**: `function stopCalculatingRatline(): Promise<boolean>;`
- **stopcanvasupdatecalculation**: `function stopCanvasUpdateCalculation(): Promise<boolean>;`
- **triggercanvasupdatecalculation**: `function triggerCanvasUpdateCalculation(): Promise<boolean>;`
- **undolastcommandgroup**: `function undoLastCommandGroup(): Promise<boolean>;`
- **zoomtoboardoutline**: `function zoomToBoardOutline(): Promise<boolean>;`

---

## PCB_Drc

PCB &amp; footprint / design rule check (DRC) class

> Check and set DRC rules

```typescript
class PCB_Drc
```

- **addnettoequallengthnetgroup**: `function addNetToEqualLengthNetGroup( 	equalLengthNetGroupName: string, 	net: string | Array<string>, ): Promise<boolean>;`
- **addnettonetclass**: `function addNetToNetClass(netClassName: string, net: string | Array<string>): Promise<boolean>;`
- **addpadpairtopadpairgroup**: `function addPadPairToPadPairGroup( 	padPairGroupName: string, 	padPair: [string, string] | Array<[string, string]>, ): Promise<boolean>;`
- **check**: `function check( 	strict: boolean, 	userInterface: boolean, 	includeVerboseError: false, ): Promise<boolean>;`
- **check_1**: `function check( 	strict: boolean, 	userInterface: boolean, 	includeVerboseError: true, ): Promise<Array<any>>;`
- **checkdetailed**: `function checkDetailed(options?: IPCB_DrcCheckDetailedOptions): Promise<IPCB_DrcResult>;`
- **createdifferentialpair**: `function createDifferentialPair( 	differentialPairName: string, 	positiveNet: string, 	negativeNet: string, ): Promise<boolean>;`
- **createequallengthnetgroup**: `function createEqualLengthNetGroup( 	equalLengthNetGroupName: string, 	nets: Array<string>, 	color: IPCB_EqualLengthNetGroupItem['color'], ): Promise<boolean>;`
- **createnetclass**: `function createNetClass( 	netClassName: string, 	nets: Array<string>, 	color: IPCB_EqualLengthNetGroupItem['color'], ): Promise<boolean>;`
- **createpadpairgroup**: `function createPadPairGroup( 	padPairGroupName: string, 	padPairs: Array<[string, string]>, ): Promise<boolean>;`
- **deletedifferentialpair**: `function deleteDifferentialPair(differentialPairName: string): Promise<boolean>;`
- **deleteequallengthnetgroup**: `function deleteEqualLengthNetGroup(equalLengthNetGroupName: string): Promise<boolean>;`
- **deletenetclass**: `function deleteNetClass(netClassName: string): Promise<boolean>;`
- **deletepadpairgroup**: `function deletePadPairGroup(padPairGroupName: string): Promise<boolean>;`
- **deleteruleconfiguration**: `function deleteRuleConfiguration(configurationName: string): Promise<boolean>;`
- **getalldifferentialpairs**: `function getAllDifferentialPairs(): Promise<Array<IPCB_DifferentialPairItem> | Record<string, any>>;`
- **getallequallengthnetgroups**: `function getAllEqualLengthNetGroups(): Promise<Array<IPCB_EqualLengthNetGroupItem>>;`
- **getallnetclasses**: `function getAllNetClasses(): Promise<Array<IPCB_NetClassItem>>;`
- **getallpadpairgroups**: `function getAllPadPairGroups(): Promise<Array<IPCB_PadPairGroupItem>>;`
- **getallruleconfigurations**: `function getAllRuleConfigurations(includeSystem?: boolean): Promise<Array<Record<string, any>>>;`
- **getcurrentruleconfiguration**: `function getCurrentRuleConfiguration(): Promise<Record<string, any> | undefined>;`
- **getcurrentruleconfigurationname**: `function getCurrentRuleConfigurationName(): Promise<string | undefined>;`
- **getdefaultruleconfigurationname**: `function getDefaultRuleConfigurationName(): Promise<string | undefined>;`
- **getdrcresult**: `function getDrcResult(): Promise<IPCB_DrcResult>;`
- **getnetbynetrules**: `function getNetByNetRules(): Promise<Record<string, any>>;`
- **getnetrules**: `function getNetRules(): Promise<Array<Record<string, any>>>;`
- **getpadpairgroupminwirelength**: `function getPadPairGroupMinWireLength( 	padPairGroupName: string, ): Promise<Array<IPCB_PadPairMinWireLengthItem>>;`
- **getrealtimedrcstatus**: `function getRealTimeDrcStatus(): Promise<boolean>;`
- **getregionrules**: `function getRegionRules(): Promise<Array<Record<string, any>>>;`
- **getruleconfiguration**: `function getRuleConfiguration(configurationName: string): Promise<Record<string, any> | undefined>;`
- **modifydifferentialpairname**: `function modifyDifferentialPairName( 	originalDifferentialPairName: string, 	differentialPairName: string, ): Promise<boolean>;`
- **modifydifferentialpairnegativenet**: `function modifyDifferentialPairNegativeNet( 	differentialPairName: string, 	negativeNet: string, ): Promise<boolean>;`
- **modifydifferentialpairpositivenet**: `function modifyDifferentialPairPositiveNet( 	differentialPairName: string, 	positiveNet: string, ): Promise<boolean>;`
- **modifyequallengthnetgroupname**: `function modifyEqualLengthNetGroupName( 	originalEqualLengthNetGroupName: string, 	equalLengthNetGroupName: string, ): Promise<boolean>;`
- **modifynetclassname**: `function modifyNetClassName(originalNetClassName: string, netClassName: string): Promise<boolean>;`
- **modifypadpairgroupname**: `function modifyPadPairGroupName( 	originalPadPairGroupName: string, 	padPairGroupName: string, ): Promise<boolean>;`
- **overwritecurrentruleconfiguration**: `function overwriteCurrentRuleConfiguration( 	ruleConfiguration: Record<string, any>, ): Promise<boolean>;`
- **overwritenetbynetrules**: `function overwriteNetByNetRules(netByNetRules: Record<string, any>): Promise<boolean>;`
- **overwritenetrules**: `function overwriteNetRules(netRules: Array<Record<string, any>>): Promise<boolean>;`
- **overwriteregionrules**: `function overwriteRegionRules(regionRules: Array<Record<string, any>>): Promise<boolean>;`
- **removenetfromequallengthnetgroup**: `function removeNetFromEqualLengthNetGroup( 	equalLengthNetGroupName: string, 	net: string | Array<string>, ): Promise<boolean>;`
- **removenetfromnetclass**: `function removeNetFromNetClass(netClassName: string, net: string | Array<string>): Promise<boolean>;`
- **removepadpairfrompadpairgroup**: `function removePadPairFromPadPairGroup( 	padPairGroupName: string, 	padPair: [string, string] | Array<[string, string]>, ): Promise<boolean>;`
- **renameruleconfiguration**: `function renameRuleConfiguration( 	originalConfigurationName: string, 	configurationName: string, ): Promise<boolean>;`
- **saveruleconfiguration**: `function saveRuleConfiguration( 	ruleConfiguration: Record<string, any>, 	configurationName: string, 	allowOverwrite?: boolean, ): Promise<boolean>;`
- **setasdefaultruleconfiguration**: `function setAsDefaultRuleConfiguration(configurationName: string): Promise<boolean>;`
- **startrealtimedrc**: `function startRealTimeDrc(): Promise<boolean>;`
- **stoprealtimedrc**: `function stopRealTimeDrc(): Promise<boolean>;`

---

## PCB_Event

PCB &amp; footprint / event class

> Register an event callback

```typescript
class PCB_Event
```

- **addcrossprobeselecteventlistener**: `function addCrossProbeSelectEventListener( 	id: string, 	callFn: (props: any) => void | Promise<void>, ): void;`
- **addimageeventlistener**: `function addImageEventListener( 	id: string, 	callFn: (message: { file?: File; source: 'toolbar' | 'paste' }) => void | Promise<void>, ): boolean;`
- **addmouseeventlistener**: `function addMouseEventListener( 	id: string, 	eventType: 'all' | EPCB_MouseEventType, 	callFn: ( 		eventType: EPCB_MouseEventType, 		props: [ 			{ 				primitiveId: string; 				primitiveType: EPCB_PrimitiveType; 				net?: string; 				designator?: string; 				parentComponentPrimitiveId?: string; 				parentComponentDesignator?: string; 			}, 		], 	) => void | Promise<void>, 	onlyOnce?: boolean, ): void;`
- **addneteventlistener**: `function addNetEventListener( 	id: string, 	eventType: 'all' | EPCB_NetEventType, 	callFn: (eventType: EPCB_NetEventType, props: [{ net: string }]) => void | Promise<void>, 	onlyOnce?: boolean, ): void;`
- **addprimitiveeventlistener**: `function addPrimitiveEventListener( 	id: string, 	eventType: 'all' | EPCB_PrimitiveEventType, 	callFn: ( 		eventType: EPCB_PrimitiveEventType, 		props: [ 			{ 				primitiveId: string; 				primitiveType: EPCB_PrimitiveType; 				net?: string; 				designator?: string; 				parentComponentPrimitiveId?: string; 				parentComponentDesignator?: string; 			}, 		], 	) => void | Promise<void>, 	onlyOnce?: boolean, ): void;`
- **addraytracerengine3dviewcamerachangeeventlistener**: `function addRayTracerEngine3DViewCameraChangeEventListener( 	id: string, 	callFn: (props: { 		position: { x: number; y: number; z: number }; 		rotation: { x: number; y: number; z: number }; 		focalLength: number; 	}) => void | Promise<void>, 	onlyOnce?: boolean, ): void;`
- **addraytracerengine3dviewclickmaterialeventlistener**: `function addRayTracerEngine3DViewClickMaterialEventListener( 	id: string, 	callFn: (props: { materialId: number; material: any }) => void | Promise<void>, 	onlyOnce?: boolean, ): void;`
- **addrealtimedrcresulteventlistener**: `function addRealTimeDrcResultEventListener( 	id: string, 	eventType: 'all', 	callFn: (eventType: undefined, props: [{ drcResult: any }]) => void | Promise<void>, ): void;`
- **iseventlisteneralreadyexist**: `function isEventListenerAlreadyExist(id: string): boolean;`
- **removeeventlistener**: `function removeEventListener(id: string): boolean;`

---

## PCB_ImageTool

PCB 图片工具类

> ADD since EDA v5

```typescript
class PCB_ImageTool
```

- **processimage**: `function processImage( 	file: File, 	options?: IPCB_ImageToolProcessImageOptions, ): Promise<IPCB_ImageToolProcessImageResult>;`
- **runinsertimagecommand**: `function runInsertImageCommand(): Promise<boolean>;`
- **startplacetruecolorpicture**: `function startPlaceTrueColorPicture( 	options: IPCB_ImageToolStartPlaceTrueColorPictureOptions, ): Promise<boolean>;`
- **startplacevectorimage**: `function startPlaceVectorImage( 	options: IPCB_ImageToolStartPlaceVectorImageOptions, ): Promise<boolean>;`

---

## PCB_Layer

PCB &amp; footprint / layer operation class

```typescript
class PCB_Layer
```

- **addcustomlayer**: `function addCustomLayer(): Promise<TPCB_LayersOfCustom | undefined>;`
- **deletephysicalstackingconfiguration**: `function deletePhysicalStackingConfiguration( 	configurationName: string, 	physicalProps?: IPCB_SubstratePhysicalProperties, ): Promise<boolean>;`
- **getalllayers**: `function getAllLayers(): Promise<Array<IPCB_LayerItem>>;`
- **getallphysicalstackingconfigurations**: `function getAllPhysicalStackingConfigurations( 	physicalProps?: IPCB_SubstratePhysicalProperties, ): Promise<Array<IPCB_PhysicalStackingConfiguration>>;`
- **getcurrentlayer**: `function getCurrentLayer(): Promise<IPCB_LayerItem | undefined>;`
- **getcurrentphysicalstackingconfiguration**: `function getCurrentPhysicalStackingConfiguration(): Promise< 	IPCB_PhysicalStackingConfiguration | undefined >;`
- **getcurrentphysicalstackingconfigurationname**: `function getCurrentPhysicalStackingConfigurationName(): Promise<string | undefined>;`
- **getdefaultphysicalstackingconfigurationname**: `function getDefaultPhysicalStackingConfigurationName( 	physicalProps?: IPCB_SubstratePhysicalProperties, ): Promise<string | undefined>;`
- **getphysicalstackingconfiguration**: `function getPhysicalStackingConfiguration( 	configurationName: string, 	physicalProps?: IPCB_SubstratePhysicalProperties, ): Promise<IPCB_PhysicalStackingConfiguration | undefined>;`
- **getstackup**: `function getStackup(): Promise<IPCB_Stackup>;`
- **locklayer**: `function lockLayer( 	layer?: TPCB_LayersInTheSelectable | Array<TPCB_LayersInTheSelectable>, ): Promise<boolean>;`
- **modifylayer**: `function modifyLayer( 	layer: TPCB_LayersInTheSelectable, 	property: IPCB_LayerModifyOptions, ): Promise<boolean>;`
- **overwritecurrentphysicalstackingconfiguration**: `function overwriteCurrentPhysicalStackingConfiguration( 	physicalStackingConfiguration: IPCB_PhysicalStackingConfiguration, ): Promise<boolean>;`
- **removelayer**: `function removeLayer(layer: TPCB_LayersOfCustom): Promise<boolean>;`
- **renamephysicalstackingconfiguration**: `function renamePhysicalStackingConfiguration( 	originalConfigurationName: string, 	configurationName: string, 	physicalProps?: IPCB_SubstratePhysicalProperties, ): Promise<boolean>;`
- **savephysicalstackingconfiguration**: `function savePhysicalStackingConfiguration( 	physicalStackingConfiguration: IPCB_PhysicalStackingConfiguration, 	configurationName: string, 	physicalProps?: IPCB_SubstratePhysicalProperties, 	allowOverwrite?: boolean, ): Promise<boolean>;`
- **selectlayer**: `function selectLayer(layer: TPCB_LayersInTheSelectable): Promise<boolean>;`
- **setasdefaultphysicalstackingconfiguration**: `function setAsDefaultPhysicalStackingConfiguration( 	configurationName: string, 	physicalProps?: IPCB_SubstratePhysicalProperties, ): Promise<boolean>;`
- **setinactivelayerdisplaymode**: `function setInactiveLayerDisplayMode(displayMode?: EPCB_InactiveLayerDisplayMode): Promise<boolean>;`
- **setinactivelayertransparency**: `function setInactiveLayerTransparency(transparency: number): Promise<boolean>;`
- **setlayercolorconfiguration**: `function setLayerColorConfiguration( 	colorConfiguration: EPCB_LayerColorConfiguration, ): Promise<boolean>;`
- **setlayerinvisible**: `function setLayerInvisible( 	layer?: TPCB_LayersInTheSelectable | Array<TPCB_LayersInTheSelectable>, 	setOtherLayerVisible?: boolean, ): Promise<boolean>;`
- **setlayervisible**: `function setLayerVisible( 	layer?: TPCB_LayersInTheSelectable | Array<TPCB_LayersInTheSelectable>, 	setOtherLayerInvisible?: boolean, ): Promise<boolean>;`
- **setpcbtype**: `function setPcbType(pcbType: EPCB_PcbPlateType): Promise<boolean>;`
- **setthenumberofcopperlayers**: `function setTheNumberOfCopperLayers(numberOfLayers: TPCB_NumberOfCopperLayers): Promise<boolean>;`
- **unlocklayer**: `function unlockLayer( 	layer?: TPCB_LayersInTheSelectable | Array<TPCB_LayersInTheSelectable>, ): Promise<boolean>;`

---

## PCB_ManufactureData

PCB &amp; footprint / manufacture data class

> Get the manufacture data files of the current PCB and quick ordering

```typescript
class PCB_ManufactureData
```

- **deletebomtemplate**: `function deleteBomTemplate(template: string): Promise<boolean>;`
- **get3dfile**: `function get3DFile( 	fileName?: string, 	fileType?: 'step' | 'obj', 	element?: Array<'Component Model' | 'Via' | 'Silkscreen' | 'Wire In Signal Layer'>, 	modelMode?: 'Outfit' | 'Parts', 	autoGenerateModels?: boolean, ): Promise<File | undefined>;`
- **get3dshellfile**: `function get3DShellFile( 	fileName?: string, 	fileType?: 'stl' | 'step' | 'obj', ): Promise<File | undefined>;`
- **get3dshellorderurl**: `function get3DShellOrderUrl(): Promise<string | undefined>;`
- **getaltiumdesignerfile**: `function getAltiumDesignerFile(fileName?: string): Promise<File | undefined>;`
- **getautolayoutjsonfile**: `function getAutoLayoutJsonFile(fileName?: string): Promise<File | undefined>;`
- **getautoroutejsonfile**: `function getAutoRouteJsonFile(fileName?: string): Promise<File | undefined>;`
- **getautoroutejsonfileforjrouter**: `function getAutoRouteJsonFileForJRouter(fileName?: string): Promise<File | undefined>;`
- **getbomfile**: `function getBomFile( 	fileName?: string, 	fileType?: 'xlsx' | 'csv', 	template?: string, 	filterOptions?: Array<IPCB_ManufactureDataBomFilterOption>, 	statistics?: Array<string>, 	property?: Array<string>, 	columns?: Array<IPCB_BomPropertiesTableColumns>, ): Promise<File | undefined>;`
- **getbomtemplatefile**: `function getBomTemplateFile(template: string): Promise<File | undefined>;`
- **getbomtemplates**: `function getBomTemplates(): Promise<Array<string>>;`
- **getcomponentsorderurl**: `function getComponentsOrderUrl(): Promise<string | undefined>;`
- **getdsnfile**: `function getDsnFile(fileName?: string): Promise<File | undefined>;`
- **getdxfconfigfile**: `function getDxfConfigFile(fileName?: string): Promise<File | undefined>;`
- **getdxffile**: `function getDxfFile( 	fileName?: string, 	layers?: Array<IPCB_ManufactureDataLayerSelection>, 	objects?: Array<string>, ): Promise<File | undefined>;`
- **getflyingprobetestfile**: `function getFlyingProbeTestFile(fileName?: string): Promise<File | undefined>;`
- **getgerberfile**: *(signature too long, see the detailed docs)*
- **getidxfile**: `function getIdxFile(fileName?: string): Promise<File | undefined>;`
- **getipc2581cfile**: `function getIpc2581CFile( 	fileName?: string, 	fileType?: 'xml' | 'cvg' | '2581', 	unit?: ESYS_Unit.INCH | ESYS_Unit.MILLIMETER, 	oemNumber?: 'Device' | 'Manufacturer Part' | 'Supplier Part' | 'Comment', ): Promise<File | undefined>;`
- **getipcd356afile**: `function getIpcD356AFile(fileName?: string): Promise<File | undefined>;`
- **getlayoutorderurl**: `function getLayoutOrderUrl(): Promise<string | undefined>;`
- **getmanufacturedata**: `function getManufactureData(): Promise<File | undefined>;`
- **getnetlistfile**: `function getNetlistFile( 	fileName?: string, 	netlistType?: ESYS_NetlistType, ): Promise<File | undefined>;`
- **getopendatabasedoubleplusfile**: `function getOpenDatabaseDoublePlusFile( 	fileName?: string, 	unit?: ESYS_Unit.INCH | ESYS_Unit.MILLIMETER, 	otherData?: IPCB_ManufactureDataOdbOtherData, 	layers?: Array<IPCB_ManufactureDataLayerSelection>, 	objects?: Array<IPCB_ManufactureDataObjectConfig>, ): Promise<File | undefined>;`
- **getpadsfile**: `function getPadsFile(fileName?: string): Promise<File | undefined>;`
- **getpcbinfofile**: `function getPcbInfoFile(fileName?: string): Promise<File | undefined>;`
- **getpcborderurl**: `function getPcbOrderUrl(): Promise<string | undefined>;`
- **getpdfconfigfile**: `function getPdfConfigFile(fileName?: string): Promise<File | undefined>;`
- **getpdffile**: `function getPdfFile( 	fileName?: string, 	outputMethod?: EPCB_PdfOutputMethod, 	contentConfig?: IPCB_ManufactureDataPdfContentConfig, 	watermark?: IPCB_ManufactureDataPdfWatermarkOptions, 	graphPageConfig?: Array<IPCB_ManufactureDataPdfGraphPageConfig>, ): Promise<File | undefined>;`
- **getpickandplacefile**: `function getPickAndPlaceFile( 	fileName?: string, 	fileType?: 'xlsx' | 'csv', 	unit?: ESYS_Unit.MILLIMETER | ESYS_Unit.MIL, ): Promise<File | undefined>;`
- **getsmtcomponentsorderurl**: `function getSmtComponentsOrderUrl(): Promise<string | undefined>;`
- **gettestpointfile**: `function getTestPointFile(fileName?: string, fileType?: 'xlsx' | 'csv'): Promise<File | undefined>;`
- **importdxfconfigfile**: `function importDxfConfigFile(configFile: File): Promise<File | undefined>;`
- **importpdfconfigfile**: `function importPdfConfigFile(configFile: File): Promise<File | undefined>;`
- **place3dshellorder**: `function place3DShellOrder(interactive?: boolean, ignoreWarning?: boolean): Promise<boolean>;`
- **placecomponentsorder**: `function placeComponentsOrder(interactive?: boolean, ignoreWarning?: boolean): Promise<boolean>;`
- **placepcborder**: `function placePcbOrder(interactive?: boolean, ignoreWarning?: boolean): Promise<boolean>;`
- **placesmtcomponentsorder**: `function placeSmtComponentsOrder(interactive?: boolean, ignoreWarning?: boolean): Promise<boolean>;`
- **uploadbomtemplatefile**: `function uploadBomTemplateFile(templateFile: File, template?: string): Promise<string | undefined>;`

---

## PCB_MathPolygon

PCB &amp; footprint / polygon math class

```typescript
class PCB_MathPolygon
```

- **calculatebboxheight**: `function calculateBBoxHeight( 	complexPolygon: TPCB_PolygonSourceArray | Array<TPCB_PolygonSourceArray>, ): number;`
- **calculateheight**: `function calculateHeight( 	complexPolygon: 		| TPCB_PolygonSourceArray 		| Array<TPCB_PolygonSourceArray> 		| IPCB_Polygon 		| IPCB_ComplexPolygon, ): number;`
- **calculatewidth**: `function calculateWidth( 	complexPolygon: 		| TPCB_PolygonSourceArray 		| Array<TPCB_PolygonSourceArray> 		| IPCB_Polygon 		| IPCB_ComplexPolygon, ): number;`
- **convertimagetocomplexpolygon**: `function convertImageToComplexPolygon( 	imageBlob: Blob, 	imageWidth: number, 	imageHeight: number, 	tolerance?: number, 	simplification?: number, 	smoothing?: number, 	despeckling?: number, 	whiteAsBackgroundColor?: boolean, 	inversion?: boolean, ): Promise<IPCB_ComplexPolygon | undefined>;`
- **createcomplexpolygon**: `function createComplexPolygon( 	complexPolygon: 		| TPCB_PolygonSourceArray 		| Array<TPCB_PolygonSourceArray> 		| IPCB_Polygon 		| Array<IPCB_Polygon>, ): IPCB_ComplexPolygon | undefined;`
- **createpolygon**: `function createPolygon(polygon: TPCB_PolygonSourceArray): IPCB_Polygon | undefined;`
- **discretize**: `function discretize( 	polygon: IPCB_Polygon | TPCB_PolygonSourceArray, 	options?: IPCB_DiscretizeOptions, ): Promise<Array<IPCB_DiscretizedPoint> | null>;`
- **disposetrace**: `function disposeTrace(): Promise<void>;`
- **splitpolygon**: `function splitPolygon(...complexPolygons: Array<IPCB_ComplexPolygon>): Array<IPCB_Polygon>;`
- **traceimage**: `function traceImage( 	options: IPCB_MathPolygonTraceImageOptions, ): Promise<IPCB_MathPolygonTraceImageResult | undefined>;`

---

## PCB_Net

PCB &amp; footprint / net class

```typescript
class PCB_Net
```

- **getallnetname**: `function getAllNetName(): Promise<Array<string>>;`
- **getallnets**: `function getAllNets(): Promise<Array<IPCB_NetInfo>>;`
- **getallnetsname**: `function getAllNetsName(): Promise<Array<string>>;`
- **getallprimitivesbynet**: `function getAllPrimitivesByNet( 	net: string, 	primitiveTypes?: Array<EPCB_PrimitiveType>, ): Promise<Array<IPCB_Primitive>>;`
- **getnet**: `function getNet(net: string): Promise<IPCB_NetInfo | undefined>;`
- **getnetcolor**: `function getNetColor(net: string): Promise<IPCB_NetInfo['color'] | undefined>;`
- **getnetlength**: `function getNetLength(net: string): Promise<number | undefined>;`
- **getnetlist**: `function getNetlist(type?: ESYS_NetlistType): Promise<string>;`
- **highlightnet**: `function highlightNet(net: string): Promise<boolean>;`
- **selectnet**: `function selectNet(net: string): Promise<boolean>;`
- **setnetcolor**: `function setNetColor(net: string, color: IPCB_NetInfo['color']): Promise<boolean>;`
- **setnetlist**: `function setNetlist(type: ESYS_NetlistType | undefined, netlist: string): Promise<boolean>;`
- **unhighlightallnets**: `function unhighlightAllNets(): Promise<boolean>;`
- **unhighlightnet**: `function unhighlightNet(net: string): Promise<boolean>;`
- **unselectallnets**: `function unselectAllNets(): Promise<boolean>;`
- **unselectnet**: `function unselectNet(net: string): Promise<boolean>;`

---

## PCB_Primitive

PCB &amp; footprint / primitive class

> Unified operations on primitives

```typescript
class PCB_Primitive
```

- **findprimitives**: `function findPrimitives( 	options: IPCB_FindPrimitivesOptions, ): Promise<IPCB_PageResult<IPCB_PrimitiveSummary>>;`
- **getprimitiveboardline**: `function getPrimitiveBoardLine( 	primitiveId: string, 	layers?: Array<EPCB_LayerId>, ): Promise<IPCB_ComplexPolygon | undefined>;`
- **getprimitivesbbox**: `function getPrimitivesBBox( 	primitiveIds: Array<string | IPCB_Primitive>, ): Promise<IPCB_PrimitiveBBox | undefined>;`

---

## PCB_PrimitiveArc

PCB &amp; footprint / arc line primitive class

> Both lines and arc lines are wires, corresponding to the line traces and arc traces on the canvas

```typescript
class PCB_PrimitiveArc implements IPCB_PrimitiveAPI
```

- **create**: `function create( 	net: string, 	layer: TPCB_LayersOfLine, 	startX: number, 	startY: number, 	endX: number, 	endY: number, 	arcAngle: number, 	lineWidth?: number, 	interactiveMode?: EPCB_PrimitiveArcInteractiveMode, 	primitiveLock?: boolean, ): Promise<IPCB_PrimitiveArc | undefined>;`
- **delete**: `function delete(primitiveIds: string | IPCB_PrimitiveArc | Array<string> | Array<IPCB_PrimitiveArc>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<IPCB_PrimitiveArc | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<IPCB_PrimitiveArc>>;`
- **getall**: `function getAll( 	net?: string, 	layer?: TPCB_LayersOfLine, 	primitiveLock?: boolean, ): Promise<Array<IPCB_PrimitiveArc>>;`
- **getallprimitiveid**: `function getAllPrimitiveId( 	net?: string, 	layer?: TPCB_LayersOfLine, 	primitiveLock?: boolean, ): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | IPCB_PrimitiveArc, 	property: IPCB_PrimitiveArcModifyOptions, ): Promise<IPCB_PrimitiveArc | undefined>;`

---

## PCB_PrimitiveAttribute

PCB &amp; footprint / property primitive class

```typescript
class PCB_PrimitiveAttribute implements IPCB_PrimitiveAPI
```

- **delete**: `function delete(primitiveIds: string | IPCB_PrimitiveAttribute | Array<string> | Array<IPCB_PrimitiveAttribute>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<IPCB_PrimitiveAttribute | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<IPCB_PrimitiveAttribute>>;`
- **getall**: `function getAll( 	parentPrimitiveId?: string, 	layer?: TPCB_LayersOfImage, 	primitiveLock?: boolean, ): Promise<Array<IPCB_PrimitiveAttribute>>;`
- **getallprimitiveid**: `function getAllPrimitiveId( 	parentPrimitiveId?: string, 	layer?: TPCB_LayersOfImage, 	primitiveLock?: boolean, ): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | IPCB_PrimitiveAttribute, 	property: IPCB_PrimitiveAttributeModifyOptions, ): Promise<IPCB_PrimitiveAttribute | undefined>;`

---

## PCB_PrimitiveComponent

PCB &amp; footprint / device primitive class

```typescript
class PCB_PrimitiveComponent implements IPCB_PrimitiveAPI
```

- **create**: `function create( 	component: 		| IPCB_PrimitiveComponentLibraryItem 		| ILIB_DeviceItem 		| ILIB_DeviceSearchItem 		| IPCB_PrimitiveComponentFootprintLibraryItem 		| ILIB_FootprintItem 		| ILIB_FootprintSearchItem, 	layer: TPCB_LayersOfComponent, 	x: number, 	y: number, 	rotation?: number, 	primitiveLock?: boolean, ): Promise<IPCB_PrimitiveComponent | undefined>;`
- **delete**: `function delete(primitiveIds: string | IPCB_PrimitiveComponent | Array<string> | Array<IPCB_PrimitiveComponent>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<IPCB_PrimitiveComponent | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<IPCB_PrimitiveComponent>>;`
- **getall**: `function getAll( 	layer?: TPCB_LayersOfComponent, 	primitiveLock?: boolean, ): Promise<Array<IPCB_PrimitiveComponent>>;`
- **getallpinsbyprimitiveid**: `function getAllPinsByPrimitiveId( 	primitiveId: string, ): Promise<Array<IPCB_PrimitiveComponentPad> | undefined>;`
- **getallprimitiveid**: `function getAllPrimitiveId( 	layer?: TPCB_LayersOfComponent, 	primitiveLock?: boolean, ): Promise<Array<string>>;`
- **getallpropertynames**: `function getAllPropertyNames(): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | IPCB_PrimitiveComponent, 	property: IPCB_PrimitiveComponentModifyOptions, ): Promise<IPCB_PrimitiveComponent | undefined>;`
- **placecomponentwithmouse**: `function placeComponentWithMouse( 	component: IPCB_PrimitiveComponentLibraryItem | ILIB_DeviceItem | ILIB_DeviceSearchItem, ): Promise<boolean>;`
- **placefootprintwithmouse**: `function placeFootprintWithMouse( 	footprint: IPCB_PrimitiveComponentLibraryItem | ILIB_FootprintItem | ILIB_FootprintSearchItem, 	properties?: Record<string, boolean | number | string | undefined>, ): Promise<boolean>;`

---

## PCB_PrimitiveDimension

PCB &amp; footprint / dimension primitive class

```typescript
class PCB_PrimitiveDimension implements IPCB_PrimitiveAPI
```

- **create**: `function create( 	dimensionType: EPCB_PrimitiveDimensionType, 	coordinateSet: TPCB_PrimitiveDimensionCoordinateSet, 	layer?: TPCB_LayersOfDimension, 	unit?: ESYS_Unit.MILLIMETER | ESYS_Unit.CENTIMETER | ESYS_Unit.INCH | ESYS_Unit.MIL, 	lineWidth?: number, 	precision?: number, 	primitiveLock?: boolean, ): Promise<IPCB_PrimitiveDimension | undefined>;`
- **delete**: `function delete(primitiveIds: string | IPCB_PrimitiveDimension | Array<string> | Array<IPCB_PrimitiveDimension>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<IPCB_PrimitiveDimension | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<IPCB_PrimitiveDimension>>;`
- **getall**: `function getAll( 	layer?: TPCB_LayersOfDimension, 	primitiveLock?: boolean, ): Promise<Array<IPCB_PrimitiveDimension>>;`
- **getallprimitiveid**: `function getAllPrimitiveId( 	layer?: TPCB_LayersOfDimension, 	primitiveLock?: boolean, ): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | IPCB_PrimitiveDimension, 	property: IPCB_PrimitiveDimensionModifyOptions, ): Promise<IPCB_PrimitiveDimension | undefined>;`

---

## PCB_PrimitiveFill

PCB &amp; footprint / fill primitive class

```typescript
class PCB_PrimitiveFill implements IPCB_PrimitiveAPI
```

- **create**: `function create( 	layer: TPCB_LayersOfFill, 	complexPolygon: IPCB_Polygon, 	net?: string, 	fillMode?: EPCB_PrimitiveFillMode, 	lineWidth?: number, 	primitiveLock?: boolean, ): Promise<IPCB_PrimitiveFill | undefined>;`
- **delete**: `function delete(primitiveIds: string | IPCB_PrimitiveFill | Array<string> | Array<IPCB_PrimitiveFill>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<IPCB_PrimitiveFill | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<IPCB_PrimitiveFill>>;`
- **getall**: `function getAll( 	layer?: TPCB_LayersOfFill, 	net?: string, 	primitiveLock?: boolean, ): Promise<Array<IPCB_PrimitiveFill>>;`
- **getallprimitiveid**: `function getAllPrimitiveId( 	layer?: TPCB_LayersOfFill, 	net?: string, 	primitiveLock?: boolean, ): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | IPCB_PrimitiveFill, 	property: IPCB_PrimitiveFillModifyOptions, ): Promise<IPCB_PrimitiveFill | undefined>;`

---

## PCB_PrimitiveImage

PCB &amp; footprint / image primitive class

```typescript
class PCB_PrimitiveImage implements IPCB_PrimitiveAPI
```

- **create**: `function create( 	x: number, 	y: number, 	complexPolygon: 		| TPCB_PolygonSourceArray 		| Array<TPCB_PolygonSourceArray> 		| IPCB_Polygon 		| IPCB_ComplexPolygon, 	layer: TPCB_LayersOfImage, 	width?: number, 	height?: number, 	rotation?: number, 	horizonMirror?: boolean, 	primitiveLock?: boolean, ): Promise<IPCB_PrimitiveImage | undefined>;`
- **delete**: `function delete(primitiveIds: string | IPCB_PrimitiveImage | Array<string> | Array<IPCB_PrimitiveImage>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<IPCB_PrimitiveImage | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<IPCB_PrimitiveImage>>;`
- **getall**: `function getAll( 	layer?: TPCB_LayersOfImage, 	primitiveLock?: boolean, ): Promise<Array<IPCB_PrimitiveImage>>;`
- **getallprimitiveid**: `function getAllPrimitiveId( 	layer?: TPCB_LayersOfImage, 	primitiveLock?: boolean, ): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | IPCB_PrimitiveImage, 	property: IPCB_PrimitiveImageModifyOptions, ): Promise<IPCB_PrimitiveImage | undefined>;`

---

## PCB_PrimitiveLine

PCB &amp; footprint / line primitive class

> Both lines and arc lines are wires, corresponding to the line traces and arc traces on the canvas

```typescript
class PCB_PrimitiveLine implements IPCB_PrimitiveAPI
```

- **create**: `function create( 	net: string, 	layer: TPCB_LayersOfLine, 	startX: number, 	startY: number, 	endX: number, 	endY: number, 	lineWidth?: number, 	primitiveLock?: boolean, ): Promise<IPCB_PrimitiveLine | undefined>;`
- **delete**: `function delete(primitiveIds: string | IPCB_PrimitiveLine | Array<string> | Array<IPCB_PrimitiveLine>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<IPCB_PrimitiveLine | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<IPCB_PrimitiveLine>>;`
- **getall**: `function getAll( 	net?: string, 	layer?: TPCB_LayersOfLine, 	primitiveLock?: boolean, ): Promise<Array<IPCB_PrimitiveLine>>;`
- **getallprimitiveid**: `function getAllPrimitiveId( 	net?: string, 	layer?: TPCB_LayersOfLine, 	primitiveLock?: boolean, ): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | IPCB_PrimitiveLine, 	property: IPCB_PrimitiveLineModifyOptions, ): Promise<IPCB_PrimitiveLine | undefined>;`

---

## PCB_PrimitiveObject

PCB &amp; footprint / binary embedded object primitive class

> Color silkscreen images are binary embedded objects. They must be created and modified using the methods of binary embedded objects

```typescript
class PCB_PrimitiveObject implements IPCB_PrimitiveAPI
```

- **create**: `function create( 	layer: TPCB_LayersOfObject, 	topLeftX: number, 	topLeftY: number, 	binaryData: string, 	width: number, 	height: number, 	rotation?: number, 	mirror?: boolean, 	fileName?: string, 	primitiveLock?: boolean, ): Promise<IPCB_PrimitiveObject | undefined>;`
- **delete**: `function delete(primitiveIds: string | IPCB_PrimitiveObject | Array<string> | Array<IPCB_PrimitiveObject>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<IPCB_PrimitiveObject | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<IPCB_PrimitiveObject>>;`
- **getall**: `function getAll( 	layer?: TPCB_LayersOfObject, 	primitiveLock?: boolean, ): Promise<Array<IPCB_PrimitiveObject>>;`
- **getallprimitiveid**: `function getAllPrimitiveId( 	layer?: TPCB_LayersOfObject, 	primitiveLock?: boolean, ): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | IPCB_PrimitiveObject, 	property: IPCB_PrimitiveObjectModifyOptions, ): Promise<IPCB_PrimitiveObject | undefined>;`

---

## PCB_PrimitivePad

PCB &amp; footprint / pad primitive class

```typescript
class PCB_PrimitivePad implements IPCB_PrimitiveAPI
```

- **create**: *(signature too long, see the detailed docs)*
- **delete**: `function delete(primitiveIds: string | IPCB_PrimitivePad | Array<string> | Array<IPCB_PrimitivePad>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<IPCB_PrimitivePad | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<IPCB_PrimitivePad>>;`
- **getall**: `function getAll( 	layer?: TPCB_LayersOfPad, 	net?: string, 	primitiveLock?: boolean, 	padType?: EPCB_PrimitivePadType, ): Promise<Array<IPCB_PrimitivePad>>;`
- **getallprimitiveid**: `function getAllPrimitiveId( 	layer?: TPCB_LayersOfPad, 	net?: string, 	primitiveLock?: boolean, 	padType?: EPCB_PrimitivePadType, ): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | IPCB_PrimitivePad, 	property: IPCB_PrimitivePadModifyOptions, ): Promise<IPCB_PrimitivePad | undefined>;`

---

## PCB_PrimitivePolyline

PCB &amp; footprint / polyline primitive class

```typescript
class PCB_PrimitivePolyline implements IPCB_PrimitiveAPI
```

- **create**: `function create( 	net: string, 	layer: TPCB_LayersOfLine, 	polygon: IPCB_Polygon, 	lineWidth?: number, 	primitiveLock?: boolean, ): Promise<IPCB_PrimitivePolyline | undefined>;`
- **delete**: `function delete(primitiveIds: string | IPCB_PrimitivePolyline | Array<string> | Array<IPCB_PrimitivePolyline>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<IPCB_PrimitivePolyline | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<IPCB_PrimitivePolyline>>;`
- **getall**: `function getAll( 	net?: string, 	layer?: TPCB_LayersOfLine, 	primitiveLock?: boolean, ): Promise<Array<IPCB_PrimitivePolyline>>;`
- **getallprimitiveid**: `function getAllPrimitiveId( 	net?: string, 	layer?: TPCB_LayersOfLine, 	primitiveLock?: boolean, ): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | IPCB_PrimitivePolyline, 	property: IPCB_PrimitivePolylineModifyOptions, ): Promise<IPCB_PrimitivePolyline | undefined>;`

---

## PCB_PrimitivePour

PCB &amp; footprint / copper border primitive class

```typescript
class PCB_PrimitivePour implements IPCB_PrimitiveAPI
```

- **create**: `function create( 	net: string, 	layer: TPCB_LayersOfCopper, 	complexPolygon: IPCB_Polygon, 	pourFillMethod?: EPCB_PrimitivePourFillMethod, 	preserveSilos?: boolean, 	pourName?: string, 	pourPriority?: number, 	lineWidth?: number, 	primitiveLock?: boolean, ): Promise<IPCB_PrimitivePour | undefined>;`
- **delete**: `function delete(primitiveIds: string | IPCB_PrimitivePour | Array<string> | Array<IPCB_PrimitivePour>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<IPCB_PrimitivePour | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<IPCB_PrimitivePour>>;`
- **getall**: `function getAll( 	net?: string, 	layer?: TPCB_LayersOfCopper, 	primitiveLock?: boolean, ): Promise<Array<IPCB_PrimitivePour>>;`
- **getallprimitiveid**: `function getAllPrimitiveId( 	net?: string, 	layer?: TPCB_LayersOfCopper, 	primitiveLock?: boolean, ): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | IPCB_PrimitivePour, 	property: IPCB_PrimitivePourModifyOptions, ): Promise<IPCB_PrimitivePour | undefined>;`
- **rebuildallcopperregions**: `function rebuildAllCopperRegions(): Promise<Array<IPCB_PrimitivePoured>>;`
- **rebuildcopperregions**: `function rebuildCopperRegions(primitiveIds?: Array<string>): Promise<Array<IPCB_PrimitivePoured>>;`
- **rebuildcopperregionsbylayer**: `function rebuildCopperRegionsByLayer( 	layer: TPCB_LayersOfCopper | Array<TPCB_LayersOfCopper>, ): Promise<Array<IPCB_PrimitivePoured>>;`

---

## PCB_PrimitivePoured

PCB &amp; footprint / copper fill primitive class

```typescript
class PCB_PrimitivePoured implements IPCB_PrimitiveAPI
```

- **delete**: `function delete(primitiveIds: string | IPCB_PrimitivePoured | Array<string> | Array<IPCB_PrimitivePoured>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<IPCB_PrimitivePoured | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<IPCB_PrimitivePoured>>;`
- **getall**: `function getAll(): Promise<Array<IPCB_PrimitivePoured>>;`
- **getallprimitiveid**: `function getAllPrimitiveId(): Promise<Array<string>>;`

---

## PCB_PrimitiveRegion

PCB &amp; footprint / forbidden region and constrained region primitive class

```typescript
class PCB_PrimitiveRegion implements IPCB_PrimitiveAPI
```

- **create**: `function create( 	layer: TPCB_LayersOfRegion, 	complexPolygon: IPCB_Polygon, 	ruleType?: Array<EPCB_PrimitiveRegionRuleType>, 	regionName?: string, 	lineWidth?: number, 	primitiveLock?: boolean, ): Promise<IPCB_PrimitiveRegion | undefined>;`
- **delete**: `function delete(primitiveIds: string | IPCB_PrimitiveRegion | Array<string> | Array<IPCB_PrimitiveRegion>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<IPCB_PrimitiveRegion | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<IPCB_PrimitiveRegion>>;`
- **getall**: `function getAll( 	layer?: TPCB_LayersOfRegion, 	ruleType?: Array<EPCB_PrimitiveRegionRuleType>, 	primitiveLock?: boolean, ): Promise<Array<IPCB_PrimitiveRegion>>;`
- **getallprimitiveid**: `function getAllPrimitiveId( 	layer?: TPCB_LayersOfRegion, 	ruleType?: Array<EPCB_PrimitiveRegionRuleType>, 	primitiveLock?: boolean, ): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | IPCB_PrimitiveRegion, 	property: IPCB_PrimitiveRegionModifyOptions, ): Promise<IPCB_PrimitiveRegion | undefined>;`

---

## PCB_PrimitiveString

PCB &amp; footprint / text primitive class

```typescript
class PCB_PrimitiveString implements IPCB_PrimitiveAPI
```

- **create**: `function create( 	layer: TPCB_LayersOfImage, 	x: number, 	y: number, 	text: string, 	fontFamily: string, 	fontSize: number, 	lineWidth: number, 	alignMode: EPCB_PrimitiveStringAlignMode, 	rotation: number, 	reverse: boolean, 	expansion: number, 	mirror: boolean, 	primitiveLock: boolean, ): Promise<IPCB_PrimitiveString | undefined>;`
- **delete**: `function delete(primitiveIds: string | IPCB_PrimitiveString | Array<string> | Array<IPCB_PrimitiveString>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<IPCB_PrimitiveString | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<IPCB_PrimitiveString>>;`
- **getall**: `function getAll( 	layer?: TPCB_LayersOfImage, 	primitiveLock?: boolean, ): Promise<Array<IPCB_PrimitiveString>>;`
- **getallprimitiveid**: `function getAllPrimitiveId( 	layer?: TPCB_LayersOfImage, 	primitiveLock?: boolean, ): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | IPCB_PrimitiveString, 	property: IPCB_PrimitiveStringModifyOptions, ): Promise<IPCB_PrimitiveString | undefined>;`

---

## PCB_PrimitiveVia

PCB &amp; footprint / via primitive class

```typescript
class PCB_PrimitiveVia implements IPCB_PrimitiveAPI
```

- **create**: `function create( 	net: string, 	x: number, 	y: number, 	holeDiameter: number, 	diameter: number, 	viaType?: EPCB_PrimitiveViaType, 	designRuleBlindViaName?: string | null, 	solderMaskExpansion?: IPCB_PrimitiveSolderMaskAndPasteMaskExpansion | null, 	primitiveLock?: boolean, ): Promise<IPCB_PrimitiveVia | undefined>;`
- **delete**: `function delete(primitiveIds: string | IPCB_PrimitiveVia | Array<string> | Array<IPCB_PrimitiveVia>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<IPCB_PrimitiveVia | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<IPCB_PrimitiveVia>>;`
- **getall**: `function getAll(net?: string, primitiveLock?: boolean): Promise<Array<IPCB_PrimitiveVia>>;`
- **getallprimitiveid**: `function getAllPrimitiveId(net?: string, primitiveLock?: boolean): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | IPCB_PrimitiveVia, 	property: IPCB_PrimitiveViaModifyOptions, ): Promise<IPCB_PrimitiveVia | undefined>;`

---

## PCB_RayTracerEngine

PCB &amp; footprint / ray tracer engine class

> Controls the docking and interaction of the ray tracer engine

```typescript
class PCB_RayTracerEngine
```

- **addsceneelement**: `function addSceneElement(file: Blob): Promise<IPCB_RayTracerSceneElement>;`
- **dispose**: `function dispose(): Promise<void>;`
- **exportimage**: `function exportImage(): Promise<Blob | null>;`
- **exportpackage**: `function exportPackage(preset: 'geometry' | 'asset' | 'scene'): Promise<Blob>;`
- **getrenderconfigurations**: `function getRenderConfigurations(): Promise<IPCB_RayTracerRenderConfigurations>;`
- **getsceneelements**: `function getSceneElements(): Promise<IPCB_RayTracerSceneElement[]>;`
- **importpackage**: `function importPackage(file: Blob): Promise<void>;`
- **init**: `function init(): Promise<void>;`
- **pauserender**: `function pauseRender(): Promise<void>;`
- **removesceneelement**: `function removeSceneElement(id: string): Promise<void>;`
- **setrenderconfigurations**: `function setRenderConfigurations(configurations: IPCB_RayTracerRenderConfigurations): Promise<void>;`
- **setsceneelementtransform**: `function setSceneElementTransform( 	id: string, 	transform: IPCB_RayTracerSceneElementTransform, ): Promise<void>;`

---

## PCB_RightClickMenu

PCB / 右键菜单类

> 用于在 PCB 画布的各处右键菜单中插入、修改、删除菜单项 本类只能操作 PCB 画布内的右键菜单；EDA 框架自身的右键菜单请使用 `eda.sys_RightClickMenu`，原理图画布请使用 `eda.sch_RightClickMenu` 菜单项结构复用 [ISYS\_RightClickMenuItem](interfaces/ISYS_RightClickMenuItem.md)，三处右键菜单语义一致 所有方法均需要使用者启用扩展的外部交互权限，如若未启用将始终 `throw Error`

```typescript
class PCB_RightClickMenu
```

- **getmenu**: `function getMenu(target: EPCB_RightClickMenuTarget): Promise<Array<ISYS_RightClickMenuItem | null>>;`
- **insertmenuitem**: `function insertMenuItem( 	target: EPCB_RightClickMenuTarget, 	menuItem: ISYS_RightClickMenuItem, 	position: ISYS_RightClickMenuItemPosition, ): Promise<boolean>;`
- **removemenuitem**: `function removeMenuItem(target: EPCB_RightClickMenuTarget, menuItemId: string): Promise<boolean>;`
- **replacemenu**: `function replaceMenu( 	target: EPCB_RightClickMenuTarget, 	menuItems: Array<ISYS_RightClickMenuItem | null>, ): Promise<boolean>;`
- **resetmenu**: `function resetMenu(target: EPCB_RightClickMenuTarget): Promise<boolean>;`
- **updatemenuitem**: `function updateMenuItem( 	target: EPCB_RightClickMenuTarget, 	menuItemId: string, 	patch: Partial<Omit<ISYS_RightClickMenuItem, 'id'>>, ): Promise<boolean>;`

---

## PCB_SelectControl

PCB &amp; footprint / selection control class

> Get or operate the selected elements

```typescript
class PCB_SelectControl
```

- **clearselected**: `function clearSelected(): Promise<boolean>;`
- **docrossprobeselect**: `function doCrossProbeSelect( 	components?: Array<string>, 	pins?: Array<string>, 	nets?: Array<string>, 	highlight?: boolean, 	select?: boolean, ): Promise<boolean>;`
- **doselectprimitives**: `function doSelectPrimitives(primitiveIds: string | Array<string>): Promise<boolean>;`
- **getallselectedprimitives**: `function getAllSelectedPrimitives(): Promise<Array<IPCB_Primitive>>;`
- **getallselectedprimitives_primitiveid**: `function getAllSelectedPrimitives_PrimitiveId(): Promise<Array<string>>;`
- **getcurrentmouseposition**: `function getCurrentMousePosition(): Promise<IPCB_Point | undefined>;`
- **getselectedprimitives**: `function getSelectedPrimitives(): Promise<Array<object>>;`

---

## PCB_SourcePrimitiveComponent

PCB &amp; 封装 / 源数据器件类

> 直接操作工程源数据的器件接口，按数据标识寻址，不依赖当前打开的 PCB 编辑器；入参仅保留业务必要属性 本类接口是强制异步落盘的：调用返回并不表示数据已落盘生效， 紧接着调用其它接口（尤其是读取类）可能拿到尚未更新的数据

```typescript
class PCB_SourcePrimitiveComponent
```


---

## PCB_Tool

PCB / 设计工具类

```typescript
class PCB_Tool
```


---

## PNL_Combination

面板 / 组合类

> 组合（combination）是对象树容器，用于把多个图元 / 子组合组织在一起，与复合路径不同；组合操作不直接修改图元几何

```typescript
class PNL_Combination
```


---

## PNL_Document

Panel / document operation class

> Operations performed on the design document as a whole

```typescript
class PNL_Document
```

- **applyfilterconfiguration**: `function applyFilterConfiguration(name: string): Promise<boolean>;`
- **getcanvasorigin**: `function getCanvasOrigin(): Promise<{ x: number; y: number } | undefined>;`
- **getcurrentfilterconfiguration**: `function getCurrentFilterConfiguration(): Promise<IPNL_FilterConfiguration | undefined>;`
- **getdocumentinfo**: `function getDocumentInfo(): Promise<IPNL_DocumentInfo | undefined>;`
- **getdocumentstatus**: `function getDocumentStatus(): Promise<IPNL_DocumentStatus | undefined>;`
- **getfilterconfigurations**: `function getFilterConfigurations(): Promise<Array<IPNL_FilterConfiguration>>;`
- **getgridsetting**: `function getGridSetting(): Promise<IPNL_GridSetting | undefined>;`
- **getprimitiveatpoint**: `function getPrimitiveAtPoint(x: number, y: number): Promise<IPNL_Primitive | undefined>;`
- **getprimitivesinregion**: `function getPrimitivesInRegion( 	left: number, 	right: number, 	top: number, 	bottom: number, ): Promise<Array<IPNL_Primitive>>;`
- **getproductsize**: `function getProductSize(): Promise<{ width: string; height: string } | undefined>;`
- **mmtopixel**: `function mmToPixel(mm: number): number;`
- **modifydocumentinfo**: `function modifyDocumentInfo( 	property: Partial<Omit<IPNL_DocumentInfo, 'docType'>>, ): Promise<boolean>;`
- **navigatetocoordinates**: `function navigateToCoordinates(x: number, y: number): Promise<boolean>;`
- **navigatetoregion**: `function navigateToRegion( 	left: number, 	right: number, 	top: number, 	bottom: number, ): Promise<boolean>;`
- **pixeltomm**: `function pixelToMm(pixel: number): number;`
- **redo**: `function redo(): Promise<boolean>;`
- **save**: `function save(): Promise<boolean>;`
- **setcanvasorigin**: `function setCanvasOrigin(x: number, y: number): Promise<boolean>;`
- **setgridsetting**: `function setGridSetting(property: Partial<IPNL_GridSetting>): Promise<boolean>;`
- **setoriginbycenter**: `function setOriginByCenter(): Promise<boolean>;`
- **undo**: `function undo(): Promise<boolean>;`
- **undodraw**: `function undoDraw(): Promise<boolean>;`

---

## PNL_Drc

面板 / 设计规则检查类

> 面板设计规则检查，覆盖板框层图元缺失、图元超出板框、板框图元间距小于 2mm、材质边框四角禁绘、板框互含 / 相交等规则

```typescript
class PNL_Drc
```


---

## PNL_EditControl

面板 / 编辑命令类

> 面板图元的批量编辑命令，覆盖对齐、布尔运算、阵列、层级调整、旋转 / 镜像、锁定 / 显隐和复制粘贴；调用前请确保传入图元都属于当前打开的面板文档

```typescript
class PNL_EditControl
```


---

## PNL_Event

面板 / 事件类

> 订阅编辑器里发生的事：图元的新增 / 修改 / 删除、鼠标选中与移动。 回调只给必要信息（事件类型 + 相关 ID），要完整数据再调对应查询接口。 监听器按扩展内唯一的 ID 管理，可以只触发一次。

```typescript
class PNL_Event
```


---

## PNL_Import

面板导入类

> 面板 DXF 导入流程：先初始化预览，再按需调整参数，最后导入到画布；预览和导入均使用同一份 DXF 数据

```typescript
class PNL_Import
```


---

## PNL_Layer

面板 / 工艺图层类

> 面板的图层是固定的一套，用户不能加层也不能删层，这点和可以自由加层的 PCB 不一样。 每类图元只能放在特定的几个层上，放错会被拦下： - 文本：只能放打印层、遮盖层 - 矩形、椭圆、圆弧、折线 / 复合路径：可放打印层、遮盖层、板框层、槽孔层、背胶挖切层、灯光层、鼓包层 - 图片：只能放打印层 - 尺寸标注、辅助线、辅助点：只能放辅助层 材质外框层和「全部层」不对用户开放：前者是板子材料范围的边界，后者只在输出文件里用来追加图元。 创建或修改时传入不允许的层，接口直接返回 `false`，不会默默改到打印层——这种失败要调用方自己处理。

```typescript
class PNL_Layer
```


---

## PNL_ManufactureData

面板 / 制造数据类

> 面板制造数据与导出能力，覆盖 SVG / PDF 导出和下单生产文件生成；生产文件为加密包，具体格式由服务端 / 生产链路约定

```typescript
class PNL_ManufactureData
```


---

## PNL_Primitive

面板 / 图元类

> 不分具体图元类型的通用入口：按 ID 查类型、查图元对象、算包围盒、读写公共属性

```typescript
class PNL_Primitive
```


---

## PNL_PrimitiveArc

面板 / 圆弧图元类

> 圆弧的增删改查，支持两点式与圆心式两种绘制方式（由 `arcType` 记录，几何一律以起点 / 终点 / 半径 / x 轴旋转角表达）；坐标为画布坐标（px、Y 轴向上为正） 图元 ID（`primitiveId`）为稳定标识，对应数据模型 `gId`，会话内不变、跨保存有效；编辑器展示编号（`id`，形如 `e` + 序号）由编译器重排下发、会变化，不作为图元标识。

```typescript
class PNL_PrimitiveArc implements IPNL_PrimitiveAPI
```


---

## PNL_PrimitiveAuxiliaryLine

面板 / 辅助线图元类

> 辅助线的增删改查；辅助线用于批量布局定位基准，不参与生产导出；坐标 `x` / `y` 为辅助线中心点，`orientation` 决定水平还是垂直；单建一条用 ，十字用 图元 ID（`primitiveId`）为稳定标识，对应数据模型 `gId`，会话内不变、跨保存有效；编辑器展示编号（`id`，形如 `e` + 序号）由编译器重排下发、会变化，不作为图元标识。

```typescript
class PNL_PrimitiveAuxiliaryLine implements IPNL_PrimitiveAPI
```


---

## PNL_PrimitiveAuxiliaryPoint

面板 / 辅助点图元类

> 辅助点的增删改查；辅助点用于批量布局定位基准，不参与生产导出；坐标为画布坐标（px、Y 轴向上为正） 图元 ID（`primitiveId`）为稳定标识，对应数据模型 `gId`，会话内不变、跨保存有效；编辑器展示编号（`id`，形如 `e` + 序号）由编译器重排下发、会变化，不作为图元标识。

```typescript
class PNL_PrimitiveAuxiliaryPoint implements IPNL_PrimitiveAPI
```


---

## PNL_PrimitiveDimension

面板 / 尺寸标注图元类

> 尺寸标注图元的增删改查；标注值随被测对象变化，单位为画布像素，毫米显示值由编辑器按文档单位换算；坐标为画布坐标（px、Y 轴向上为正） 图元 ID（`primitiveId`）为稳定标识，对应数据模型 `gId`，会话内不变、跨保存有效；编辑器展示编号（`id`，形如 `e` + 序号）由编译器重排下发、会变化，不作为图元标识。

```typescript
class PNL_PrimitiveDimension implements IPNL_PrimitiveAPI
```

- **create**: `function create( 	dimensionType: EPNL_PrimitiveDimensionType, 	coordinateSet: TPNL_PrimitiveDimensionCoordinateSet, 	primitiveLock?: boolean, 	layer?: EPNL_LayerId, ): Promise<IPNL_PrimitiveDimension | undefined>;`
- **delete**: `function delete(primitiveIds: string | IPNL_PrimitiveDimension | Array<string> | Array<IPNL_PrimitiveDimension>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<IPNL_PrimitiveDimension | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<IPNL_PrimitiveDimension>>;`
- **getall**: `function getAll( 	layer?: EPNL_LayerId, 	primitiveLock?: boolean, ): Promise<Array<IPNL_PrimitiveDimension>>;`
- **getallprimitiveid**: `function getAllPrimitiveId(): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | IPNL_PrimitiveDimension, 	property: { 		dimensionType?: EPNL_PrimitiveDimensionType; 		coordinateSet?: TPNL_PrimitiveDimensionCoordinateSet; 		primitiveLock?: boolean; 		layer?: EPNL_LayerId; 	}, ): Promise<IPNL_PrimitiveDimension | undefined>;`

---

## PNL_PrimitiveEllipse

面板 / 椭圆图元类

> 椭圆图元的增删改查，radiusX / radiusY 相等即为正圆；坐标为笛卡尔坐标系（Y 轴向上为正） 图元 ID（`primitiveId`）为稳定标识，对应数据模型 `gId`，会话内不变、跨保存有效；编辑器展示编号（`id`，形如 `e` + 序号）由编译器重排下发、会变化，不作为图元标识。

```typescript
class PNL_PrimitiveEllipse implements IPNL_PrimitiveAPI
```

- **create**: `function create(params: IPNL_EllipseCreateParameters): Promise<IPNL_PrimitiveEllipse | undefined>;`
- **delete**: `function delete(primitiveIds: string | IPNL_PrimitiveEllipse | Array<string> | Array<IPNL_PrimitiveEllipse>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<IPNL_PrimitiveEllipse | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<IPNL_PrimitiveEllipse>>;`
- **getall**: `function getAll( 	layer?: EPNL_LayerId, 	primitiveLock?: boolean, ): Promise<Array<IPNL_PrimitiveEllipse>>;`
- **getallprimitiveid**: `function getAllPrimitiveId(): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | IPNL_PrimitiveEllipse, 	property: { 		centerX?: number; 		centerY?: number; 		radiusX?: number; 		radiusY?: number; 		layer?: EPNL_LayerId; 		strokeColor?: string; 		fillColor?: string; 		strokeWidth?: number; 		rotation?: number; 		primitiveLock?: boolean; 	}, ): Promise<IPNL_PrimitiveEllipse | undefined>;`

---

## PNL_PrimitiveImage

面板 / 图片图元类

> 图片图元的增删改查；坐标为画布坐标（px、Y 轴向上为正），`x` / `y` / `width` / `height` / `rotation` 统一为\*\*未旋转底座语义\*\*，与创建 / 修改入参同向；异形轮廓图片属后续扩展形状能力，首版仅支持矩形 图元 ID（`primitiveId`）为稳定标识，对应数据模型 `gId`，会话内不变、跨保存有效；编辑器展示编号（`id`，形如 `e` + 序号）由编译器重排下发、会变化，不作为图元标识。

```typescript
class PNL_PrimitiveImage implements IPNL_PrimitiveAPI
```

- **create**: `function create(params: IPNL_ImageCreateParameters): Promise<IPNL_PrimitiveImage | undefined>;`
- **delete**: `function delete(primitiveIds: string | IPNL_PrimitiveImage | Array<string> | Array<IPNL_PrimitiveImage>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<IPNL_PrimitiveImage | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<IPNL_PrimitiveImage>>;`
- **getall**: `function getAll(layer?: EPNL_LayerId, primitiveLock?: boolean): Promise<Array<IPNL_PrimitiveImage>>;`
- **getallprimitiveid**: `function getAllPrimitiveId(): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | IPNL_PrimitiveImage, 	property: IPNL_ImageModifyParameters, ): Promise<IPNL_PrimitiveImage | undefined>;`

---

## PNL_PrimitivePath

面板 / 复合路径图元类

> 面板里所有自由形状的入口：折线、多边形、带曲线的复合路径都用它，它们同属编辑器 `CmdKey.group` 数据桶，只是路径指令不同。布尔合并、钢笔、描边转形状的产物也是它。与组合容器无关（组合是对象树，不是几何形状）。坐标为画布坐标（px、Y 轴向上为正） 图元 ID（`primitiveId`）为稳定标识，对应数据模型 `gId`，会话内不变、跨保存有效；编辑器展示编号（`id`，形如 `e` + 序号）由编译器重排下发、会变化，不作为图元标识。

```typescript
class PNL_PrimitivePath implements IPNL_PrimitiveAPI
```


---

## PNL_PrimitiveRectangle

面板 / 矩形图元类

> 矩形图元的增删改查，含圆角能力；坐标为笛卡尔坐标系（Y 轴向上为正）

```typescript
class PNL_PrimitiveRectangle implements IPNL_PrimitiveAPI
```

- **create**: `function create( 	params: IPNL_RectangleCreateParameters, ): Promise<IPNL_PrimitiveRectangle | undefined>;`
- **delete**: `function delete(primitiveIds: string | IPNL_PrimitiveRectangle | Array<string> | Array<IPNL_PrimitiveRectangle>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<IPNL_PrimitiveRectangle | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<IPNL_PrimitiveRectangle>>;`
- **getall**: `function getAll( 	layer?: EPNL_LayerId, 	primitiveLock?: boolean, ): Promise<Array<IPNL_PrimitiveRectangle>>;`
- **getallprimitiveid**: `function getAllPrimitiveId(): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | IPNL_PrimitiveRectangle, 	property: { 		x?: number; 		y?: number; 		width?: number; 		height?: number; 		rx?: number; 		ry?: number; 		layer?: EPNL_LayerId; 		strokeColor?: string; 		fillColor?: string; 		strokeWidth?: number; 		rotation?: number; 		primitiveLock?: boolean; 	}, ): Promise<IPNL_PrimitiveRectangle | undefined>;`

---

## PNL_PrimitiveText

面板 / 文本图元类

> 文本图元的增删改查；坐标为画布坐标（px、Y 轴向上为正）

```typescript
class PNL_PrimitiveText implements IPNL_PrimitiveAPI
```


---

## PNL_SelectControl

面板 / 选择控制类

> 获取或操作当前画布的选择集，并提供高亮、选择模式、重叠选择等编辑器级选择能力

```typescript
class PNL_SelectControl
```


---

## SCH_Document

Schematic &amp; symbol / document operation class

> Operations performed on the design document as a whole

```typescript
class SCH_Document
```

- **autolayout**: `function autoLayout(props?: ISCH_DocumentAutoLayoutOptions): Promise<any>;`
- **autorouting**: `function autoRouting(props?: ISCH_DocumentAutoRoutingOptions): Promise<any>;`
- **checkcomponentoverlaps**: `function checkComponentOverlaps(): Promise<ISCH_DocumentComponentOverlapResult>;`
- **getcurrentfilterconfiguration**: `function getCurrentFilterConfiguration(): Promise<Record<string, boolean> | undefined>;`
- **getelementsinregion**: `function getElementsInRegion( 	options: ISCH_DocumentGetElementsInRegionOptions, ): Promise<TSCH_SourceResult<Array<ISCH_DocumentRegionElement>>>;`
- **getprimitiveatpoint**: `function getPrimitiveAtPoint(x: number, y: number): Promise<ISCH_Primitive | undefined>;`
- **getprimitivesinregion**: `function getPrimitivesInRegion( 	left: number, 	right: number, 	top: number, 	bottom: number, ): Promise<Array<ISCH_Primitive>>;`
- **importchanges**: `function importChanges(): Promise<boolean>;`
- **navigatetocoordinates**: `function navigateToCoordinates(x: number, y: number): Promise<boolean>;`
- **navigatetoregion**: `function navigateToRegion( 	left: number, 	right: number, 	top: number, 	bottom: number, ): Promise<boolean>;`
- **renderregion**: `function renderRegion(options: ISCH_DocumentRenderRegionOptions): Promise<TSCH_SourceResult<File>>;`
- **save**: `function save(): Promise<boolean>;`
- **waitforalldocsconsistent**: `function waitForAllDocsConsistent( 	params?: ISCH_DocumentWaitForAllDocsConsistentParams, ): Promise<ISCH_DocumentWaitForAllDocsConsistentResult>;`

---

## SCH_Drc

Schematic &amp; symbol / design rule check (DRC) class

> Check and set DRC rules

```typescript
class SCH_Drc
```

- **check**: `function check( 	strict: boolean, 	userInterface: boolean, 	includeVerboseError: false, ): Promise<boolean>;`
- **check_1**: `function check( 	strict: boolean, 	userInterface: boolean, 	includeVerboseError: true, ): Promise<Array<ISCH_DrcError>>;`

---

## SCH_Event

Schematic &amp; symbol / event class

> Register an event callback

```typescript
class SCH_Event
```

- **addmouseeventlistener**: `function addMouseEventListener( 	id: string, 	eventType: 'all' | ESCH_MouseEventType, 	callFn: (eventType: ESCH_MouseEventType) => void | Promise<void>, 	onlyOnce?: boolean, ): void;`
- **addprimitiveeventlistener**: `function addPrimitiveEventListener( 	id: string, 	eventType: 'all' | ESCH_PrimitiveEventType, 	callFn: ( 		eventType: ESCH_PrimitiveEventType, 		props: { primitiveIds: Array<string> }, 	) => void | Promise<void>, 	onlyOnce?: boolean, ): void;`
- **addsimulationenginepulleventlistener**: `function addSimulationEnginePullEventListener( 	id: string, 	eventType: 'all', 	callFn: ( 		eventType: 			ESCH_DynamicSimulationEnginePullEventType | ESCH_SpiceSimulationEnginePullEventType, 		props: Record<string, any>, 	) => void | Promise<void>, ): void;`
- **iseventlisteneralreadyexist**: `function isEventListenerAlreadyExist(id: string): boolean;`
- **removeeventlistener**: `function removeEventListener(id: string): boolean;`

---

## SCH_ManufactureData

Schematic &amp; symbol / manufacture data class

> Get the manufacture data files of the current schematic sheet and quick ordering

```typescript
class SCH_ManufactureData
```

- **deletebomtemplate**: `function deleteBomTemplate(template: string): Promise<boolean>;`
- **getassemblyvariantsconfigs**: `function getAssemblyVariantsConfigs(): Promise<Array<ISCH_AssemblyVariantsConfig>>;`
- **getbomfile**: `function getBomFile( 	fileName?: string, 	fileType?: 'xlsx' | 'csv', 	template?: string, 	filterOptions?: Array<ISCH_BomFilterRule>, 	statistics?: Array<string>, 	property?: Array<string>, 	columns?: Array<IPCB_BomPropertiesTableColumns>, 	assemblyVariantsConfig?: ISCH_AssemblyVariantsConfig, ): Promise<File | undefined>;`
- **getbomtemplatefile**: `function getBomTemplateFile(template: string): Promise<File | undefined>;`
- **getbomtemplates**: `function getBomTemplates(): Promise<Array<string>>;`
- **getcomponentsorderurl**: `function getComponentsOrderUrl(): Promise<string | undefined>;`
- **getexportdocumentfile**: `function getExportDocumentFile( 	fileName?: string, 	fileType?: ESCH_ExportDocumentFileType, 	typeSpecificParams?: ISCH_ExportDocumentTypeSpecificParams, 	object?: 'All Schematic' | 'Current Schematic' | 'Current Schematic Page' | string, 	objectSpecificParams?: ISCH_ExportDocumentObjectSpecificParams, ): Promise<File | undefined>;`
- **getnetlistfile**: `function getNetlistFile( 	fileName?: string, 	netlistType?: ESYS_NetlistType, ): Promise<File | undefined>;`
- **getpngfile**: `function getPngFile( 	fileName?: string, 	resolution?: ISCH_ExportPngResolution, ): Promise<File | undefined>;`
- **getsimulationnetlistfile**: `function getSimulationNetlistFile( 	fileName?: string, 	netlistType?: ESCH_SimulationNetlistType, ): Promise<File | undefined>;`
- **getsmtcomponentsorderurl**: `function getSmtComponentsOrderUrl(): Promise<string | undefined>;`
- **getsvgfile**: `function getSvgFile(fileName?: string): Promise<File | undefined>;`
- **placecomponentsorder**: `function placeComponentsOrder(interactive?: boolean, ignoreWarning?: boolean): Promise<boolean>;`
- **placesmtcomponentsorder**: `function placeSmtComponentsOrder(interactive?: boolean, ignoreWarning?: boolean): Promise<boolean>;`
- **uploadbomtemplatefile**: `function uploadBomTemplateFile(templateFile: File, template?: string): Promise<string | undefined>;`

---

## SCH_Net

Schematic &amp; symbol / net class

```typescript
class SCH_Net
```

- **getallnets**: `function getAllNets(): Promise<Array<ISCH_NetInfo>>;`
- **getallnetsname**: `function getAllNetsName(): Promise<Array<string>>;`
- **getcurrentprojectallnets**: `function getCurrentProjectAllNets(): Promise<Array<ISCH_ProjectNetInfo>>;`
- **getnet**: `function getNet(net: string): Promise<ISCH_NetInfo | undefined>;`

---

## SCH_Netlist

Schematic &amp; symbol / netlist class

> Get, update the netlist

```typescript
class SCH_Netlist
```

- **getnetlist**: `function getNetlist(type?: ESYS_NetlistType): Promise<string>;`
- **setnetlist**: `function setNetlist( 	type: ESYS_NetlistType | undefined, 	netlist: string, 	netType?: ESCH_NetlistImportNetType, ): Promise<void>;`

---

## SCH_Primitive

Schematic &amp; symbol / primitive class

> Unified operations on primitives

```typescript
class SCH_Primitive
```

- **getprimitivebyprimitiveid**: `function getPrimitiveByPrimitiveId(id: string): Promise<ISCH_Primitive | undefined>;`
- **getprimitivesbbox**: `function getPrimitivesBBox( 	primitiveIds: Array<string | ISCH_Primitive>, ): Promise<ISCH_PrimitiveBBox | undefined>;`
- **getprimitivesbyprimitiveid**: `function getPrimitivesByPrimitiveId(ids: Array<string>): Promise<Array<ISCH_Primitive>>;`
- **getprimitivetypebyprimitiveid**: `function getPrimitiveTypeByPrimitiveId(id: string): Promise<ESCH_PrimitiveType | undefined>;`

---

## SCH_PrimitiveArc

Schematic &amp; symbol / arc primitive class

```typescript
class SCH_PrimitiveArc implements ISCH_PrimitiveAPI
```

- **create**: `function create( 	startX: number, 	startY: number, 	referenceX: number, 	referenceY: number, 	endX: number, 	endY: number, 	color?: string | null, 	fillColor?: string | null, 	lineWidth?: number | null, 	lineType?: ESCH_PrimitiveLineType | null, ): Promise<ISCH_PrimitiveArc | undefined>;`
- **delete**: `function delete(primitiveIds: string | ISCH_PrimitiveArc | Array<string> | Array<ISCH_PrimitiveArc>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<ISCH_PrimitiveArc | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<ISCH_PrimitiveArc>>;`
- **getall**: `function getAll(): Promise<Array<ISCH_PrimitiveArc>>;`
- **getallprimitiveid**: `function getAllPrimitiveId(): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | ISCH_PrimitiveArc, 	property: ISCH_PrimitiveArcModifyOptions, ): Promise<ISCH_PrimitiveArc | undefined>;`

---

## SCH_PrimitiveAttribute

Schematic &amp; symbol / property primitive class

```typescript
class SCH_PrimitiveAttribute implements ISCH_PrimitiveAPI
```

- **createnetlabel**: `function createNetLabel( 	x: number, 	y: number, 	net: string, ): Promise<ISCH_PrimitiveAttribute | undefined>;`
- **get**: `function get(primitiveIds: string): Promise<ISCH_PrimitiveAttribute | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<ISCH_PrimitiveAttribute>>;`
- **getall**: `function getAll(parentPrimitiveId?: string): Promise<Array<ISCH_PrimitiveAttribute>>;`
- **getallprimitiveid**: `function getAllPrimitiveId(parentPrimitiveId?: string): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | ISCH_PrimitiveAttribute, 	property: ISCH_PrimitiveAttributeModifyOptions, ): Promise<ISCH_PrimitiveAttribute | undefined>;`

---

## SCH_PrimitiveBus

Schematic &amp; symbol / bus primitive class

```typescript
class SCH_PrimitiveBus implements ISCH_PrimitiveAPI
```

- **create**: `function create( 	busName: string, 	line: Array<number> | Array<Array<number>>, 	color?: string | null, 	lineWidth?: number | null, 	lineType?: ESCH_PrimitiveLineType | null, ): Promise<ISCH_PrimitiveBus | undefined>;`
- **delete**: `function delete(primitiveIds: string | ISCH_PrimitiveBus | Array<string> | Array<ISCH_PrimitiveBus>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<ISCH_PrimitiveBus | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<ISCH_PrimitiveBus>>;`
- **getall**: `function getAll(): Promise<Array<ISCH_PrimitiveBus>>;`
- **getallprimitiveid**: `function getAllPrimitiveId(): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | ISCH_PrimitiveBus, 	property: ISCH_PrimitiveBusModifyOptions, ): Promise<ISCH_PrimitiveBus | undefined>;`

---

## SCH_PrimitiveCircle

Schematic &amp; symbol / circle primitive class

```typescript
class SCH_PrimitiveCircle implements ISCH_PrimitiveAPI
```

- **create**: `function create( 	centerX: number, 	centerY: number, 	radius: number, 	color?: string | null, 	fillColor?: string | null, 	lineWidth?: number | null, 	lineType?: ESCH_PrimitiveLineType | null, 	fillStyle?: ESCH_PrimitiveFillStyle | null, ): Promise<ISCH_PrimitiveCircle | undefined>;`
- **delete**: `function delete(primitiveIds: string | ISCH_PrimitiveCircle | Array<string> | Array<ISCH_PrimitiveCircle>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<ISCH_PrimitiveCircle | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<ISCH_PrimitiveCircle>>;`
- **getall**: `function getAll(): Promise<Array<ISCH_PrimitiveCircle>>;`
- **getallprimitiveid**: `function getAllPrimitiveId(): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | ISCH_PrimitiveCircle, 	property: ISCH_PrimitiveCircleModifyOptions, ): Promise<ISCH_PrimitiveCircle | undefined>;`

---

## SCH_PrimitiveComponent

Schematic &amp; symbol / device primitive class

```typescript
class SCH_PrimitiveComponent implements ISCH_PrimitiveAPI
```

- **create**: `function create( 	component: 		| ISCH_PrimitiveComponentDeviceRef 		| ILIB_DeviceItem 		| ILIB_DeviceSearchItem 		| ISCH_PrimitiveComponentSymbolRef 		| ILIB_SymbolItem 		| ILIB_SymbolSearchItem, 	x: number, 	y: number, 	subPartName?: string, 	rotation?: number, 	mirror?: boolean, 	addIntoBom?: boolean, 	addIntoPcb?: boolean, ): Promise<ISCH_PrimitiveComponent | undefined>;`
- **createcbbsymbol**: `function createCbbSymbol( 	cbbSymbol: ISCH_CbbSymbolRef, 	x: number, 	y: number, 	rotation?: number, 	mirror?: boolean, ): Promise<ISCH_PrimitiveCbbSymbolComponent | undefined>;`
- **createnetflag**: `function createNetFlag( 	identification: 'Power' | 'Ground' | 'AnalogGround' | 'ProtectGround', 	net: string, 	x: number, 	y: number, 	rotation?: number, 	mirror?: boolean, ): Promise<ISCH_PrimitiveComponent | undefined>;`
- **createnetport**: `function createNetPort( 	direction: 'IN' | 'OUT' | 'BI', 	net: string, 	x: number, 	y: number, 	rotation?: number, 	mirror?: boolean, ): Promise<ISCH_PrimitiveComponent | undefined>;`
- **createshortcircuitflag**: `function createShortCircuitFlag( 	x: number, 	y: number, 	rotation?: number, 	mirror?: boolean, ): Promise<ISCH_PrimitiveComponent | undefined>;`
- **delete**: `function delete(primitiveIds: string | ISCH_PrimitiveComponent | Array<string> | Array<ISCH_PrimitiveComponent>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<ISCH_PrimitiveComponent | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<ISCH_PrimitiveComponent>>;`
- **getall**: `function getAll( 	componentType?: ESCH_PrimitiveComponentType, 	allSchematicPages?: boolean, ): Promise<Array<ISCH_PrimitiveComponent>>;`
- **getallpinsbyprimitiveid**: `function getAllPinsByPrimitiveId( 	primitiveId: string, ): Promise<Array<ISCH_PrimitiveComponentPin> | undefined>;`
- **getallprimitiveid**: `function getAllPrimitiveId( 	componentType?: ESCH_PrimitiveComponentType, 	allSchematicPages?: boolean, ): Promise<Array<string>>;`
- **getallpropertynames**: `function getAllPropertyNames(): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | ISCH_PrimitiveComponent, 	property: ISCH_PrimitiveComponentModifyOptions, ): Promise<ISCH_PrimitiveComponent | undefined>;`
- **placecbbschematicpage**: `function placeCbbSchematicPage( 	cbbSchematicPage: ISCH_CbbSchematicPageRef, 	x: number, 	y: number, 	props?: ISCH_CbbSchematicPagePlaceOptions, ): Promise<boolean>;`
- **placecomponentwithmouse**: `function placeComponentWithMouse( 	component: ISCH_PrimitiveComponentRef | ILIB_DeviceItem | ILIB_DeviceSearchItem, 	subPartName?: string, ): Promise<boolean>;`
- **placesymbolwithmouse**: `function placeSymbolWithMouse( 	symbol: ISCH_PrimitiveComponentRef | ILIB_SymbolItem | ILIB_SymbolSearchItem, 	subPartName?: string, 	properties?: Record<string, boolean | number | string | undefined>, ): Promise<boolean>;`
- **setnetflagcomponentuuid_analogground**: `function setNetFlagComponentUuid_AnalogGround( 	component: ISCH_PrimitiveComponentRef | ILIB_DeviceItem | ILIB_DeviceSearchItem, ): Promise<boolean>;`
- **setnetflagcomponentuuid_ground**: `function setNetFlagComponentUuid_Ground( 	component: ISCH_PrimitiveComponentRef | ILIB_DeviceItem | ILIB_DeviceSearchItem, ): Promise<boolean>;`
- **setnetflagcomponentuuid_power**: `function setNetFlagComponentUuid_Power( 	component: ISCH_PrimitiveComponentRef | ILIB_DeviceItem | ILIB_DeviceSearchItem, ): Promise<boolean>;`
- **setnetflagcomponentuuid_protectground**: `function setNetFlagComponentUuid_ProtectGround( 	component: ISCH_PrimitiveComponentRef | ILIB_DeviceItem | ILIB_DeviceSearchItem, ): Promise<boolean>;`
- **setnetportcomponentuuid_bi**: `function setNetPortComponentUuid_BI( 	component: ISCH_PrimitiveComponentRef | ILIB_DeviceItem | ILIB_DeviceSearchItem, ): Promise<boolean>;`
- **setnetportcomponentuuid_in**: `function setNetPortComponentUuid_IN( 	component: ISCH_PrimitiveComponentRef | ILIB_DeviceItem | ILIB_DeviceSearchItem, ): Promise<boolean>;`
- **setnetportcomponentuuid_out**: `function setNetPortComponentUuid_OUT( 	component: ISCH_PrimitiveComponentRef | ILIB_DeviceItem | ILIB_DeviceSearchItem, ): Promise<boolean>;`

---

## SCH_PrimitiveGenericPort

原理图 &amp; 符号 / 网络端口图元类

```typescript
class SCH_PrimitiveGenericPort implements ISCH_PrimitiveAPI
```

- **create**: *(signature too long, see the detailed docs)*
- **delete**: `function delete(primitiveIds: string | ISCH_PrimitiveGenericPort | Array<string> | Array<ISCH_PrimitiveGenericPort>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<ISCH_PrimitiveGenericPort | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<ISCH_PrimitiveGenericPort>>;`
- **getall**: `function getAll(): Promise<Array<ISCH_PrimitiveGenericPort>>;`
- **getallprimitiveid**: `function getAllPrimitiveId(): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | ISCH_PrimitiveGenericPort, 	property: ISCH_PrimitiveGenericPortProps, ): Promise<ISCH_PrimitiveGenericPort | undefined>;`

---

## SCH_PrimitiveObject

Schematic &amp; symbol / binary embedded object primitive class

```typescript
class SCH_PrimitiveObject implements ISCH_PrimitiveAPI
```

- **create**: `function create( 	content: File | string, 	startX: number, 	startY: number, 	width?: number, 	height?: number, 	rotation?: number, 	mirror?: boolean, 	fileName?: string, ): Promise<ISCH_PrimitiveObject | undefined>;`
- **delete**: `function delete(primitiveIds: string | ISCH_PrimitiveObject | Array<string> | Array<ISCH_PrimitiveObject>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<ISCH_PrimitiveObject | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<ISCH_PrimitiveObject>>;`
- **getall**: `function getAll(): Promise<Array<ISCH_PrimitiveObject>>;`
- **getallprimitiveid**: `function getAllPrimitiveId(): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | ISCH_PrimitiveObject, 	property: ISCH_PrimitiveObjectModifyOptions, ): Promise<ISCH_PrimitiveObject | undefined>;`

---

## SCH_PrimitivePin

Schematic &amp; symbol / pin primitive class

> Pin primitives are only available in the symbol editor. In a schematic sheet, the pin associated with a symbol is called [a device pin primitive](classes/ISCH_PrimitiveComponentPin.md)

```typescript
class SCH_PrimitivePin implements ISCH_PrimitiveAPI
```

- **create**: `function create( 	x: number, 	y: number, 	pinNumber: string, 	pinName?: string, 	rotation?: number, 	pinLength?: number, 	pinColor?: string | null, 	pinShape?: ESCH_PrimitivePinShape, 	pinType?: ESCH_PrimitivePinType, ): Promise<ISCH_PrimitivePin | undefined>;`
- **delete**: `function delete(primitiveIds: string | ISCH_PrimitivePin | Array<string> | Array<ISCH_PrimitivePin>): Promise<boolean>;`
- **get**: `function get( 	primitiveIds: string, ): Promise<ISCH_PrimitivePin | ISCH_PrimitiveComponentPin | undefined>;`
- **get_1**: `function get( 	primitiveIds: Array<string>, ): Promise<Array<ISCH_PrimitivePin | ISCH_PrimitiveComponentPin>>;`
- **getall**: `function getAll(): Promise<Array<ISCH_PrimitivePin>>;`
- **getallprimitiveid**: `function getAllPrimitiveId(): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | ISCH_PrimitivePin | ISCH_PrimitiveComponentPin, 	property: ISCH_PrimitivePinModifyOptions, ): Promise<ISCH_PrimitivePin | ISCH_PrimitiveComponentPin | undefined>;`

---

## SCH_PrimitivePolygon

Schematic &amp; symbol / polygon (polyline) primitive class

```typescript
class SCH_PrimitivePolygon implements ISCH_PrimitiveAPI
```

- **create**: `function create( 	line: Array<number>, 	color?: string | null, 	fillColor?: string | null, 	lineWidth?: number | null, 	lineType?: ESCH_PrimitiveLineType | null, ): Promise<ISCH_PrimitivePolygon | undefined>;`
- **delete**: `function delete(primitiveIds: string | ISCH_PrimitivePolygon | Array<string> | Array<ISCH_PrimitivePolygon>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<ISCH_PrimitivePolygon | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<ISCH_PrimitivePolygon>>;`
- **getall**: `function getAll(): Promise<Array<ISCH_PrimitivePolygon>>;`
- **getallprimitiveid**: `function getAllPrimitiveId(): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | ISCH_PrimitivePolygon, 	property: ISCH_PrimitivePolygonModifyOptions, ): Promise<ISCH_PrimitivePolygon | undefined>;`

---

## SCH_PrimitiveRectangle

Schematic &amp; symbol / rectangle primitive class

```typescript
class SCH_PrimitiveRectangle implements ISCH_PrimitiveAPI
```

- **create**: `function create( 	topLeftX: number, 	topLeftY: number, 	width: number, 	height: number, 	cornerRadius?: number, 	rotation?: number, 	color?: string | null, 	fillColor?: string | null, 	lineWidth?: number | null, 	lineType?: ESCH_PrimitiveLineType | null, 	fillStyle?: ESCH_PrimitiveFillStyle | null, 	bindSchematicPageUuid?: string | null, ): Promise<ISCH_PrimitiveRectangle | undefined>;`
- **delete**: `function delete(primitiveIds: string | ISCH_PrimitiveRectangle | Array<string> | Array<ISCH_PrimitiveRectangle>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<ISCH_PrimitiveRectangle | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<ISCH_PrimitiveRectangle>>;`
- **getall**: `function getAll(): Promise<Array<ISCH_PrimitiveRectangle>>;`
- **getallprimitiveid**: `function getAllPrimitiveId(): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | ISCH_PrimitiveRectangle, 	property: ISCH_PrimitiveRectangleModifyOptions, ): Promise<ISCH_PrimitiveRectangle | undefined>;`

---

## SCH_PrimitiveText

Schematic &amp; symbol / text primitive class

```typescript
class SCH_PrimitiveText implements ISCH_PrimitiveAPI
```

- **create**: `function create( 	x: number, 	y: number, 	content: string, 	rotation?: number, 	textColor?: string | null, 	fontName?: string | null, 	fontSize?: number | null, 	bold?: boolean, 	italic?: boolean, 	underLine?: boolean, 	alignMode?: ESCH_PrimitiveTextAlignMode, ): Promise<ISCH_PrimitiveText | undefined>;`
- **delete**: `function delete(primitiveIds: string | ISCH_PrimitiveText | Array<string> | Array<ISCH_PrimitiveText>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<ISCH_PrimitiveText | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<ISCH_PrimitiveText>>;`
- **getall**: `function getAll(): Promise<Array<ISCH_PrimitiveText>>;`
- **getallprimitiveid**: `function getAllPrimitiveId(): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | ISCH_PrimitiveText, 	property: ISCH_PrimitiveTextModifyOptions, ): Promise<ISCH_PrimitiveText | undefined>;`

---

## SCH_PrimitiveWire

Schematic &amp; symbol / wire primitive class

> \*\*业务关联\*\*：一根导线在文件中不是单个图元，而是三件记录的组合 - \*\*WIRE 组\*\*（`WIRE` 记录）：一个连通分量，等价于「同一个网络」 - \*\*线段\*\*（`LINE` 记录，`lineGroup` 指向所属 WIRE 组）：组内的实际几何，恒为水平或垂直 - \*\*组级网络名\*\*（`ATTR { key: "NET" }`，`parentId` 为 WIRE 组 ID）：画在导线上的网络名 与其它网络类图元的对应关系 - \*\*网络标签\*\*：`NETLABEL` 图元，由 [addNetLabel](classes/SCH_SourcePrimitiveAttribute.md) 或 [createNetLabel](classes/SCH_PrimitiveAttribute.md) 创建；锚点落在导线上即把名字赋予该 WIRE 组 - \*\*网络符号 / 端口\*\*：特殊符号器件，由 [addNetFlag](classes/SCH_SourcePrimitiveComponent.md) 创建 （`Power` / `Ground` / `AnalogGround` / `ProtectGround`）；引脚落在导线上即把名字赋予该 WIRE 组 - \*\*网络标识符（组级网络名）\*\*：[create](classes/SCH_PrimitiveWire.md) 的 `net` 入参、 [getState\_Net](classes/ISCH_PrimitiveWire.md) 读写；名字落在 WIRE 组包围盒中心投影到宿主线段上的最近点，竖线段旋转 90° \*\*组 ID 由编辑器维护\*\*：`WIRE.groupId` 恒为空串，组归属只由 `LINE.lineGroup` 表达， 调用方无法读取也无法传入组 ID。[add](classes/SCH_SourcePrimitiveWire.md) 返回的 `primitiveId` 是\*\*宿主组\*\* ID， T 型并入既有组时返回该既有组，而非新分配的 ID \*\*连通性判据\*\*：电气是否连通只取决于是否落在同一个 WIRE 组，与几何是否相交无关 - 一段的\*\*端点\*\*落在另一段上（端点重合、T 型、端点命中长段中段）：并入同一组，\*\*连通\*\* - 两条正交线段的\*\*中段十字交叉\*\*（两端点均未落在对方线段上）：分属两个组，\*\*不连通\*\*，该设计允许导线交叉而不相连 - 同一组内\*\*共线相邻\*\*的线段会合并为一段，`[[0,0,100,0],[100,0,200,0]]` 简化为 `[[0,0,200,0]]` 坐标容差为 `0.25` 个源码单位（即 `2.5 mil`），距离小于该值的点视为同一点 \*\*junction（结点圆点）的生成规则\*\*：junction 不是可创建的图元，文件中没有对应记录， `ESCH_PrimitiveType` 与 `ESCH_SourceElementType` 均不含 Junction 成员，它只是由连通图\*\*派生\*\*的渲染标记， 因此不存在创建 junction 的接口。某点渲染 junction 的条件为： - 该点\*\*没有引脚\*\*：该点是 \*\*≥ 3 条\*\* `LINE` 线段的端点 - 该点\*\*有 1 个引脚\*\*：该点是 \*\*≥ 2 条\*\*线段的端点 - 该点\*\*有 ≥ 2 个引脚\*\*：该点是 ≥ 1 条线段的端点，且引脚数 ≥ 3 或该点没有零长度线段 由此可知，一条横线与一条竖线的端点落在横线中段时，该点只有 1 条线段端点，电气上连通但不渲染 junction， 并显示为灰色未连接点（`r = 1`），DRC 可能报 `SHOWFLOATING` / `SHOWDANDLING`；此时使该点成为\*\*多条线段的端点\*\* 才会渲染 junction：须把横线在该点拆成两条，且\*\*两段分两次调用\*\*，因为同一输入折线内的共线相邻段会合并回一条， 写在一次调用里无法形成两条独立线段；[create](classes/SCH_PrimitiveWire.md) 会在落点处自动打断既有线段， 是唯一的例外，[add](classes/SCH_SourcePrimitiveWire.md) 不会自动打断，须由调用方分次给出 \*\*T 型连接的最小正确写法\*\* ```javascript // 目标：A 点为 T 型交点（横线穿过 + 竖线端点），必须出现 junction // 关键：横线在 A 点拆成左右两段，且分两次 create 调用；同一次调用内的共线相邻段会被合并 const [ax, ay] = [1000, 1000]; const L = 200; // 1. 横线左段：端点落在 A 点 const g1 = await eda.sch_PrimitiveWire.create([ax - L, ay, ax, ay], 'SIG'); // 2. 横线右段：单独一次调用，保证 A 点是两段各自的端点 const g2 = await eda.sch_PrimitiveWire.create([ax, ay, ax + L, ay], 'SIG'); // 3. 竖线段：端点同样落在 A 点 const g3 = await eda.sch_PrimitiveWire.create([ax, ay, ax, ay + L], 'SIG'); // 4. 三次调用并入同一个 WIRE 组，返回的 primitiveId 完全一致 console.log('same wire group:', new Set([g1, g2, g3].map(w => w.getState_PrimitiveId())).size === 1); // 5. 组级网络名：net 只是「追加候选名」，并入既有组时返回宿主已有的名字 console.log('group net:', g1.getState_Net()); // 6. A 点此时是 3 条线段端点 → 渲染出 junction；没有查询接口，需要时用 // eda.sch_Document.renderRegion({ ..., format: 'svg' }) 渲染后核对 ``` \*\*约束与后果\*\* - \*\*拆段须分次调用\*\*：写入同一次 `create` / `add` 调用的共线相邻段会被合并，拆段随之失效， 交叉处不连通、T 型不渲染 junction - \*\*连通须依赖端点而非几何相交\*\*：十字交叉不连通属既定设计，需要连通时须让端点落在对方线段上 - \*\*T 型两侧不传不同网络名\*\*：新线并入同一 WIRE 组后，组上会同时存在两个 `NET` 名，DRC 报 `ONENETNAME` （一个网络多个名称），网表将两段并成同一个网络，相当于短接两个网络 - \*\*不同网络的走线不得几何重叠（共线重叠）\*\*：重叠段会被并入同一分量并\*\*静默\*\*短接，返回值仍为 `ok: true`； 布局侧须自行避免重叠，不能依赖接口报错 - \*\*`net` 表示追加候选名，而非重命名\*\*：返回值可能仍是宿主的既有名称 - \*\*junction 只能间接得到\*\*：不存在创建或读取 junction 的接口，须让该点成为多条线段的端点， 或用 [renderRegion](classes/SCH_Document.md) 渲染 SVG 后核对 ``

```typescript
class SCH_PrimitiveWire implements ISCH_PrimitiveAPI
```

- **create**: `function create( 	line: Array<number> | Array<Array<number>>, 	net?: string, 	color?: string | null, 	lineWidth?: number | null, 	lineType?: ESCH_PrimitiveLineType | null, ): Promise<ISCH_PrimitiveWire | undefined>;`
- **delete**: `function delete(primitiveIds: string | ISCH_PrimitiveWire | Array<string> | Array<ISCH_PrimitiveWire>): Promise<boolean>;`
- **get**: `function get(primitiveIds: string): Promise<ISCH_PrimitiveWire | undefined>;`
- **get_1**: `function get(primitiveIds: Array<string>): Promise<Array<ISCH_PrimitiveWire>>;`
- **getall**: `function getAll(net?: string | Array<string>): Promise<Array<ISCH_PrimitiveWire>>;`
- **getallprimitiveid**: `function getAllPrimitiveId(net?: string | Array<string>): Promise<Array<string>>;`
- **modify**: `function modify( 	primitiveId: string | ISCH_PrimitiveWire, 	property: ISCH_PrimitiveWireModifyOptions, ): Promise<ISCH_PrimitiveWire | undefined>;`

---

## SCH_RightClickMenu

原理图 / 右键菜单类

> 用于在原理图画布的各处右键菜单中插入、修改、删除菜单项 本类只能操作原理图画布内的右键菜单；EDA 框架自身的右键菜单请使用 `eda.sys_RightClickMenu`，PCB 画布请使用 `eda.pcb_RightClickMenu` 菜单项结构复用 [ISYS\_RightClickMenuItem](interfaces/ISYS_RightClickMenuItem.md)，三处右键菜单语义一致 所有方法均需要使用者启用扩展的外部交互权限，如若未启用将始终 `throw Error`

```typescript
class SCH_RightClickMenu
```

- **getmenu**: `function getMenu(target: ESCH_RightClickMenuTarget): Promise<Array<ISYS_RightClickMenuItem | null>>;`
- **insertmenuitem**: `function insertMenuItem( 	target: ESCH_RightClickMenuTarget, 	menuItem: ISYS_RightClickMenuItem, 	position: ISYS_RightClickMenuItemPosition, ): Promise<boolean>;`
- **removemenuitem**: `function removeMenuItem(target: ESCH_RightClickMenuTarget, menuItemId: string): Promise<boolean>;`
- **replacemenu**: `function replaceMenu( 	target: ESCH_RightClickMenuTarget, 	menuItems: Array<ISYS_RightClickMenuItem | null>, ): Promise<boolean>;`
- **resetmenu**: `function resetMenu(target: ESCH_RightClickMenuTarget): Promise<boolean>;`
- **updatemenuitem**: `function updateMenuItem( 	target: ESCH_RightClickMenuTarget, 	menuItemId: string, 	patch: Partial<Omit<ISYS_RightClickMenuItem, 'id'>>, ): Promise<boolean>;`

---

## SCH_SelectControl

Schematic &amp; symbol / selection control class

> Get or operate the selected elements

```typescript
class SCH_SelectControl
```

- **clearselected**: `function clearSelected(): boolean;`
- **docrossprobeselect**: `function doCrossProbeSelect( 	components?: Array<string>, 	pins?: Array<string>, 	nets?: Array<string>, 	highlight?: boolean, 	select?: boolean, ): boolean;`
- **doselectprimitives**: `function doSelectPrimitives(primitiveIds: string | Array<string>): Promise<boolean>;`
- **getallselectedprimitives**: `function getAllSelectedPrimitives(): Promise<Array<ISCH_Primitive>>;`
- **getallselectedprimitives_primitiveid**: `function getAllSelectedPrimitives_PrimitiveId(): Promise<Array<string>>;`
- **getcurrentmouseposition**: `function getCurrentMousePosition(): Promise<ISCH_CanvasPoint | undefined>;`
- **getselectedprimitives**: `function getSelectedPrimitives(): Promise<Array<object>>;`
- **getselectedprimitives_primitiveid**: `function getSelectedPrimitives_PrimitiveId(): Promise<Array<string>>;`

---

## SCH_SimulationEngine

Schematic &amp; symbol / simulation engine class

> Controls the docking and interaction of the simulation engine

```typescript
class SCH_SimulationEngine
```

- **pushdata**: `function pushData( 	eventType: ESCH_DynamicSimulationEnginePushEventType | ESCH_SpiceSimulationEnginePushEventType, 	props: Record<string, any>, ): void;`

---

## SCH_SourceDocument

原理图 &amp; 符号 / 源数据文档类

> 直接操作工程源数据的图页级接口，按数据标识寻址，不依赖当前打开的图页 本类接口是\*\*强制异步落盘\*\*的：调用返回 `ok` 只表示改动已进入落盘队列，数据可能还没写到磁盘； 紧接着调用其它接口（尤其是读取类）可能拿到尚未更新的数据 \*\*依赖磁盘文件时\*\*（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件），写完之后必须用 [SCH\_SourceDocument.waitForPersistReady](classes/SCH_SourceDocument.md) 等到真正落盘； 只想查当前是否还在落盘，用 [SCH\_SourceDocument.getPersistState](classes/SCH_SourceDocument.md) \*\*落盘与画布计算是两条独立链路，各有一个等待接口\*\*： - 需要磁盘文件为最新（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件）→ [waitForPersistReady](classes/SCH_SourceDocument.md) - 需要画布重建到最新（读网表 / DRC / 区域查询 / 飞线等依赖画布计算的接口）→ [waitForAllDocsConsistent](classes/SCH_Document.md) 后者等待文档创建、初始化、实时同步批次与源码应用全部落定，并强制一轮拉取校验。写完 Source 后先调用它，可避免读到尚未重建的旧数据

```typescript
class SCH_SourceDocument
```

- **getfunctiongroups**: `function getFunctionGroups( 	options: ISCH_SourceIdentity, ): Promise<TSCH_SourceResult<Array<ISCH_SourceDocumentFunctionGroup>>>;`
- **getpersiststate**: `function getPersistState( 	options: ISCH_SourceIdentity, ): Promise<TSCH_SourceResult<ISCH_SourceDocumentPersistState>>;`
- **removefunctiongroup**: `function removeFunctionGroup( 	options: ISCH_SourceDocumentRemoveFunctionGroupOptions, ): Promise<TSCH_SourceResult<ISCH_SourceDocumentRemoveFunctionGroupResult>>;`
- **transformfunctiongroup**: `function transformFunctionGroup( 	options: ISCH_SourceDocumentTransformFunctionGroupOptions, ): Promise<TSCH_SourceResult<ISCH_SourceDocumentTransformFunctionGroupResult>>;`
- **waitforpersistready**: `function waitForPersistReady( 	options: ISCH_SourceIdentity & ISCH_SourceDocumentWaitPersistOptions, ): Promise< 	TSCH_SourceResult< 		{ waitedMs: number; pendingDocs: Array<string> } | { notApplicable: true; waitedMs: number } 	> >;`

---

## SCH_SourceDrc

原理图 &amp; 符号 / 源数据 DRC 类

> 提供源数据层的业务规则检查，判定阈值属内部逻辑，不进参数、不返回差值 \*\*当前为占位实现\*\*：所有方法均返回 [NOT\_IMPLEMENTED](enums/ESCH_SourceErrorCode.md)； 方法 JSDoc 中列出的业务错误码是未来实现目标，当前不会返回 本类接口是强制异步落盘的：调用返回并不表示数据已落盘生效， 紧接着调用其它接口（尤其是读取类）可能拿到尚未更新的数据

```typescript
class SCH_SourceDrc
```


---

## SCH_SourceNet

原理图 &amp; 符号 / 源数据网络类

> 提供源数据层的网络与连接关系查询，按数据标识寻址，不依赖当前打开的图页 \*\*当前为占位实现\*\*：所有方法均返回 [NOT\_IMPLEMENTED](enums/ESCH_SourceErrorCode.md)； 方法 JSDoc 中列出的业务错误码是未来实现目标，当前不会返回 本类接口是强制异步落盘的：调用返回并不表示数据已落盘生效， 紧接着调用其它接口（尤其是读取类）可能拿到尚未更新的数据

```typescript
class SCH_SourceNet
```


---

## SCH_SourceNetlist

原理图 &amp; 符号 / 源数据网表类

> 提供源数据层的网表查询，按数据标识寻址，不依赖当前打开的图页 \*\*当前为占位实现\*\*：所有方法均返回 [NOT\_IMPLEMENTED](enums/ESCH_SourceErrorCode.md)； 方法 JSDoc 中列出的业务错误码是未来实现目标，当前不会返回 本类接口是强制异步落盘的：调用返回并不表示数据已落盘生效， 紧接着调用其它接口（尤其是读取类）可能拿到尚未更新的数据

```typescript
class SCH_SourceNetlist
```


---

## SCH_SourcePin

原理图 &amp; 符号 / 源数据引脚类

> 提供源数据层的引脚几何查询与引脚属性设置，按数据标识寻址，不依赖当前打开的图页 本类接口是\*\*强制异步落盘\*\*的：调用返回 `ok` 只表示改动已进入落盘队列，数据可能还没写到磁盘； 紧接着调用其它接口（尤其是读取类）可能拿到尚未更新的数据 \*\*依赖磁盘文件时\*\*（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件），写完之后必须用 [SCH\_SourceDocument.waitForPersistReady](classes/SCH_SourceDocument.md) 等到真正落盘； 只想查当前是否还在落盘，用 [SCH\_SourceDocument.getPersistState](classes/SCH_SourceDocument.md) \*\*落盘与画布计算是两条独立链路，各有一个等待接口\*\*： - 需要磁盘文件为最新（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件）→ [waitForPersistReady](classes/SCH_SourceDocument.md) - 需要画布重建到最新（读网表 / DRC / 区域查询 / 飞线等依赖画布计算的接口）→ [waitForAllDocsConsistent](classes/SCH_Document.md) 后者等待文档创建、初始化、实时同步批次与源码应用全部落定，并强制一轮拉取校验。写完 Source 后先调用它，可避免读到尚未重建的旧数据

```typescript
class SCH_SourcePin
```

- **getgeometry**: `function getGeometry( 	options: ISCH_SourcePinGetGeometryOptions, ): Promise<TSCH_SourceResult<Array<ISCH_SourcePinGeometryItem>>>;`
- **setnoconnect**: `function setNoConnect( 	options: ISCH_SourcePinNoConnectOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePinNoConnectResult>>;`

---

## SCH_SourcePrimitiveArc

原理图 &amp; 符号 / 源数据圆弧类

> 直接操作工程源数据的圆弧接口，按数据标识寻址，不依赖当前打开的图页 本类接口是\*\*强制异步落盘\*\*的：调用返回 `ok` 只表示改动已进入落盘队列，数据可能还没写到磁盘； 紧接着调用其它接口（尤其是读取类）可能拿到尚未更新的数据 \*\*依赖磁盘文件时\*\*（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件），写完之后必须用 [SCH\_SourceDocument.waitForPersistReady](classes/SCH_SourceDocument.md) 等到真正落盘； 只想查当前是否还在落盘，用 [SCH\_SourceDocument.getPersistState](classes/SCH_SourceDocument.md) \*\*落盘与画布计算是两条独立链路，各有一个等待接口\*\*： - 需要磁盘文件为最新（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件）→ [waitForPersistReady](classes/SCH_SourceDocument.md) - 需要画布重建到最新（读网表 / DRC / 区域查询 / 飞线等依赖画布计算的接口）→ [waitForAllDocsConsistent](classes/SCH_Document.md) 后者等待文档创建、初始化、实时同步批次与源码应用全部落定，并强制一轮拉取校验。写完 Source 后先调用它，可避免读到尚未重建的旧数据

```typescript
class SCH_SourcePrimitiveArc
```

- **add**: `function add( 	options: ISCH_SourcePrimitiveArcAddOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveResult>>;`
- **remove**: `function remove( 	options: ISCH_SourcePrimitiveIdOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveResult>>;`

---

## SCH_SourcePrimitiveAttribute

原理图 &amp; 符号 / 源数据属性类

> 直接操作工程源数据的属性接口，按数据标识寻址，不依赖当前打开的图页； 网络标签在源数据层归属本类，不在文本类下 本类接口是\*\*强制异步落盘\*\*的：调用返回 `ok` 只表示改动已进入落盘队列，数据可能还没写到磁盘； 紧接着调用其它接口（尤其是读取类）可能拿到尚未更新的数据 \*\*依赖磁盘文件时\*\*（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件），写完之后必须用 [SCH\_SourceDocument.waitForPersistReady](classes/SCH_SourceDocument.md) 等到真正落盘； 只想查当前是否还在落盘，用 [SCH\_SourceDocument.getPersistState](classes/SCH_SourceDocument.md) \*\*落盘与画布计算是两条独立链路，各有一个等待接口\*\*： - 需要磁盘文件为最新（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件）→ [waitForPersistReady](classes/SCH_SourceDocument.md) - 需要画布重建到最新（读网表 / DRC / 区域查询 / 飞线等依赖画布计算的接口）→ [waitForAllDocsConsistent](classes/SCH_Document.md) 后者等待文档创建、初始化、实时同步批次与源码应用全部落定，并强制一轮拉取校验。写完 Source 后先调用它，可避免读到尚未重建的旧数据

```typescript
class SCH_SourcePrimitiveAttribute
```

- **addnetlabel**: `function addNetLabel( 	options: ISCH_SourcePrimitiveAttributeAddNetLabelOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveAttributeNetLabelResult>>;`
- **removenetlabel**: `function removeNetLabel( 	options: ISCH_SourcePrimitiveAttributeUpdateNetLabelOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveAttributeNetLabelResult>>;`
- **updatenetlabel**: `function updateNetLabel( 	options: ISCH_SourcePrimitiveAttributeUpdateNetLabelOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveAttributeNetLabelResult>>;`

---

## SCH_SourcePrimitiveCircle

原理图 &amp; 符号 / 源数据圆形类

> 直接操作工程源数据的圆形接口，按数据标识寻址，不依赖当前打开的图页 本类接口是\*\*强制异步落盘\*\*的：调用返回 `ok` 只表示改动已进入落盘队列，数据可能还没写到磁盘； 紧接着调用其它接口（尤其是读取类）可能拿到尚未更新的数据 \*\*依赖磁盘文件时\*\*（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件），写完之后必须用 [SCH\_SourceDocument.waitForPersistReady](classes/SCH_SourceDocument.md) 等到真正落盘； 只想查当前是否还在落盘，用 [SCH\_SourceDocument.getPersistState](classes/SCH_SourceDocument.md) \*\*落盘与画布计算是两条独立链路，各有一个等待接口\*\*： - 需要磁盘文件为最新（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件）→ [waitForPersistReady](classes/SCH_SourceDocument.md) - 需要画布重建到最新（读网表 / DRC / 区域查询 / 飞线等依赖画布计算的接口）→ [waitForAllDocsConsistent](classes/SCH_Document.md) 后者等待文档创建、初始化、实时同步批次与源码应用全部落定，并强制一轮拉取校验。写完 Source 后先调用它，可避免读到尚未重建的旧数据

```typescript
class SCH_SourcePrimitiveCircle
```

- **add**: `function add( 	options: ISCH_SourcePrimitiveCircleAddOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveResult>>;`
- **remove**: `function remove( 	options: ISCH_SourcePrimitiveIdOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveResult>>;`

---

## SCH_SourcePrimitiveComponent

原理图 &amp; 符号 / 源数据器件类

> 直接操作工程源数据的器件接口，按数据标识寻址，不依赖当前打开的图页；入参仅保留业务必要属性 本类接口是\*\*强制异步落盘\*\*的：调用返回 `ok` 只表示改动已进入落盘队列，数据可能还没写到磁盘； 紧接着调用其它接口（尤其是读取类）可能拿到尚未更新的数据 \*\*依赖磁盘文件时\*\*（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件），写完之后必须用 [SCH\_SourceDocument.waitForPersistReady](classes/SCH_SourceDocument.md) 等到真正落盘； 只想查当前是否还在落盘，用 [SCH\_SourceDocument.getPersistState](classes/SCH_SourceDocument.md) \*\*落盘与画布计算是两条独立链路，各有一个等待接口\*\*： - 需要磁盘文件为最新（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件）→ [waitForPersistReady](classes/SCH_SourceDocument.md) - 需要画布重建到最新（读网表 / DRC / 区域查询 / 飞线等依赖画布计算的接口）→ [waitForAllDocsConsistent](classes/SCH_Document.md) 后者等待文档创建、初始化、实时同步批次与源码应用全部落定，并强制一轮拉取校验。写完 Source 后先调用它，可避免读到尚未重建的旧数据

```typescript
class SCH_SourcePrimitiveComponent
```

- **add**: `function add( 	options: ISCH_SourcePrimitiveComponentAddOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveComponentAddResult>>;`
- **addnetflag**: `function addNetFlag( 	options: ISCH_SourcePrimitiveComponentAddNetFlagOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveResult>>;`
- **get**: `function get( 	options: ISCH_SourcePrimitiveComponentGetOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveComponentDetail>>;`
- **remove**: `function remove( 	options: ISCH_SourcePrimitiveComponentRemoveOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveComponentRemoveResult>>;`
- **removenetflag**: `function removeNetFlag( 	options: ISCH_SourcePrimitiveIdOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveResult>>;`
- **replace**: `function replace( 	options: ISCH_SourcePrimitiveComponentReplaceOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveComponentAddResult>>;`
- **update**: `function update( 	options: ISCH_SourcePrimitiveComponentUpdateOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveComponentAddResult>>;`
- **updateattribute**: `function updateAttribute( 	options: ISCH_SourcePrimitiveComponentUpdateAttributeOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveComponentUpdateAttributeResult>>;`

---

## SCH_SourcePrimitivePolygon

原理图 &amp; 符号 / 源数据多边形类

> 直接操作工程源数据的多边形接口，按数据标识寻址，不依赖当前打开的图页 本类接口是\*\*强制异步落盘\*\*的：调用返回 `ok` 只表示改动已进入落盘队列，数据可能还没写到磁盘； 紧接着调用其它接口（尤其是读取类）可能拿到尚未更新的数据 \*\*依赖磁盘文件时\*\*（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件），写完之后必须用 [SCH\_SourceDocument.waitForPersistReady](classes/SCH_SourceDocument.md) 等到真正落盘； 只想查当前是否还在落盘，用 [SCH\_SourceDocument.getPersistState](classes/SCH_SourceDocument.md) \*\*落盘与画布计算是两条独立链路，各有一个等待接口\*\*： - 需要磁盘文件为最新（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件）→ [waitForPersistReady](classes/SCH_SourceDocument.md) - 需要画布重建到最新（读网表 / DRC / 区域查询 / 飞线等依赖画布计算的接口）→ [waitForAllDocsConsistent](classes/SCH_Document.md) 后者等待文档创建、初始化、实时同步批次与源码应用全部落定，并强制一轮拉取校验。写完 Source 后先调用它，可避免读到尚未重建的旧数据

```typescript
class SCH_SourcePrimitivePolygon
```

- **add**: `function add( 	options: ISCH_SourcePrimitivePolygonAddOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveResult>>;`
- **remove**: `function remove( 	options: ISCH_SourcePrimitiveIdOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveResult>>;`

---

## SCH_SourcePrimitiveRectangle

原理图 &amp; 符号 / 源数据矩形类

> 直接操作工程源数据的矩形接口，按数据标识寻址，不依赖当前打开的图页 本类接口是\*\*强制异步落盘\*\*的：调用返回 `ok` 只表示改动已进入落盘队列，数据可能还没写到磁盘； 紧接着调用其它接口（尤其是读取类）可能拿到尚未更新的数据 \*\*依赖磁盘文件时\*\*（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件），写完之后必须用 [SCH\_SourceDocument.waitForPersistReady](classes/SCH_SourceDocument.md) 等到真正落盘； 只想查当前是否还在落盘，用 [SCH\_SourceDocument.getPersistState](classes/SCH_SourceDocument.md) \*\*落盘与画布计算是两条独立链路，各有一个等待接口\*\*： - 需要磁盘文件为最新（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件）→ [waitForPersistReady](classes/SCH_SourceDocument.md) - 需要画布重建到最新（读网表 / DRC / 区域查询 / 飞线等依赖画布计算的接口）→ [waitForAllDocsConsistent](classes/SCH_Document.md) 后者等待文档创建、初始化、实时同步批次与源码应用全部落定，并强制一轮拉取校验。写完 Source 后先调用它，可避免读到尚未重建的旧数据

```typescript
class SCH_SourcePrimitiveRectangle
```

- **add**: `function add( 	options: ISCH_SourcePrimitiveRectangleAddOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveResult>>;`
- **remove**: `function remove( 	options: ISCH_SourcePrimitiveIdOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveResult>>;`

---

## SCH_SourcePrimitiveText

原理图 &amp; 符号 / 源数据文本类

> 直接操作工程源数据的文本接口，按数据标识寻址，不依赖当前打开的图页 \*\*样式参数\*\* - 本接口\*\*故意不提供\*\*字体、字号、颜色、对齐等样式参数 - Source API 以极简、可被 AI 稳定调用为设计目标，只保留定位文本所需的最小字段 - 文本样式由内部默认规则决定 - 需要精细排版时，使用旧图元 API 或编辑器界面 \*\*写入时序\*\* 本类接口是\*\*强制异步落盘\*\*的：调用返回 `ok` 只表示改动已进入落盘队列，数据可能还没写到磁盘； 紧接着调用其它接口（尤其是读取类）可能拿到尚未更新的数据 \*\*依赖磁盘文件时\*\*（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件），写完之后必须用 [SCH\_SourceDocument.waitForPersistReady](classes/SCH_SourceDocument.md) 等到真正落盘； 只想查当前是否还在落盘，用 [SCH\_SourceDocument.getPersistState](classes/SCH_SourceDocument.md) \*\*落盘与画布计算是两条独立链路，各有一个等待接口\*\*： - 需要磁盘文件为最新（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件）→ [waitForPersistReady](classes/SCH_SourceDocument.md) - 需要画布重建到最新（读网表 / DRC / 区域查询 / 飞线等依赖画布计算的接口）→ [waitForAllDocsConsistent](classes/SCH_Document.md) 后者等待文档创建、初始化、实时同步批次与源码应用全部落定，并强制一轮拉取校验。写完 Source 后先调用它，可避免读到尚未重建的旧数据

```typescript
class SCH_SourcePrimitiveText
```

- **add**: `function add( 	options: ISCH_SourcePrimitiveTextAddOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveResult>>;`
- **remove**: `function remove( 	options: ISCH_SourcePrimitiveIdOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveResult>>;`

---

## SCH_SourcePrimitiveWire

原理图 &amp; 符号 / 源数据导线类

> 直接操作工程源数据的导线接口，按数据标识寻址，不依赖当前打开的图页 本类接口是\*\*强制异步落盘\*\*的：调用返回 `ok` 只表示改动已进入落盘队列，数据可能还没写到磁盘； 紧接着调用其它接口（尤其是读取类）可能拿到尚未更新的数据 \*\*依赖磁盘文件时\*\*（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件），写完之后必须用 [SCH\_SourceDocument.waitForPersistReady](classes/SCH_SourceDocument.md) 等到真正落盘； 只想查当前是否还在落盘，用 [SCH\_SourceDocument.getPersistState](classes/SCH_SourceDocument.md) \*\*落盘与画布计算是两条独立链路，各有一个等待接口\*\*： - 需要磁盘文件为最新（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件）→ [waitForPersistReady](classes/SCH_SourceDocument.md) - 需要画布重建到最新（读网表 / DRC / 区域查询 / 飞线等依赖画布计算的接口）→ [waitForAllDocsConsistent](classes/SCH_Document.md) 后者等待文档创建、初始化、实时同步批次与源码应用全部落定，并强制一轮拉取校验。写完 Source 后先调用它，可避免读到尚未重建的旧数据

```typescript
class SCH_SourcePrimitiveWire
```

- **add**: `function add( 	options: ISCH_SourcePrimitiveWireAddOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveWireAddResult>>;`
- **remove**: `function remove( 	options: ISCH_SourcePrimitiveIdOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveResult>>;`
- **removepinwires**: `function removePinWires( 	options: ISCH_SourcePrimitiveWireRemovePinWiresOptions, ): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveWireRemovePinWiresResult>>;`

---

## SCH_Utils

Schematic &amp; symbol / utility class

```typescript
class SCH_Utils
```

- **splitlines**: `function splitLines( 	lines: Array<number | Array<number>>, ): Array<Array<number | Array<number>>> | undefined;`

---

## SYS_ApiError

扩展 API 错误

> 未实现、不支持或执行失败的接口统一抛出该错误，调用方可通过 `error instanceof SYS_ApiError && error.code === ESYS_ApiErrorCode.XXX` 精确判别

```typescript
class SYS_ApiError extends Error
```

- **_constructor_**: `function constructor(code: ESYS_ApiErrorCode, message?: string, details?: Record<string, unknown>);`
- **code**: `function readonly code: ESYS_ApiErrorCode;`
- **details**: `function readonly details?: Record<string, unknown>;`

---

## SYS_ClientUrl

System / external request class

> Make secure cURL requests to external servers

```typescript
class SYS_ClientUrl
```

- **request**: `function request( 	url: string, 	method?: 'GET' | 'POST' | 'HEAD' | 'PUT' | 'DELETE' | 'PATCH', 	data?: string | Blob | FormData | URLSearchParams, 	options?: ISYS_ClientUrlRequestOptions, 	succeedCallFn?: (data: Response) => void | Promise<void>, ): Promise<Response>;`

---

## SYS_Dialog

System / dialog class

> Generate dialog windows

```typescript
class SYS_Dialog
```

- **createdesignportal**: `function createDesignPortal(): IDesignPortal;`
- **showconfirmationmessage**: `function showConfirmationMessage( 	content: string, 	title?: string, 	mainButtonTitle?: string, 	buttonTitle?: string, 	callbackFn?: (mainButtonClicked: boolean) => void, ): void;`
- **showinformationmessage**: `function showInformationMessage(content: string, title?: string, buttonTitle?: string): void;`
- **showinputdialog**: `function showInputDialog( 	beforeContent?: string, 	afterContent?: string, 	title?: string, 	type?: 		| 'color' 		| 'date' 		| 'datetime-local' 		| 'email' 		| 'mouth' 		| 'number' 		| 'password' 		| 'tel' 		| 'text' 		| 'time' 		| 'url' 		| 'week', 	value?: string | number, 	otherProperty?: ISYS_DialogShowInputOptions, 	callbackFn?: (value: any) => void, ): void;`
- **showselectdialog**: `function showSelectDialog( 	options: Array<string> | Array<ISYS_DialogSelectOption>, 	beforeContent?: string, 	afterContent?: string, 	title?: string, 	defaultOption?: string, 	multiple?: false, 	callbackFn?: (value: string) => void | Promise<void>, ): void;`
- **showselectdialog_1**: `function showSelectDialog( 	options: Array<string> | Array<ISYS_DialogSelectOption>, 	beforeContent?: string, 	afterContent?: string, 	title?: string, 	defaultOption?: Array<string>, 	multiple?: true, 	callbackFn?: (value: Array<string>) => void | Promise<void>, ): void;`

---

## SYS_Environment

System / runtime environment class

> Get the runtime environment parameters of EasyEDA Pro

```typescript
class SYS_Environment
```

- **geteditorcomplieddate**: `function getEditorCompliedDate(): string;`
- **geteditorcurrentversion**: `function getEditorCurrentVersion(onlySemantic?: boolean): string;`
- **getuserinfo**: `function getUserInfo(): ISYS_UserInfo;`
- **isclient**: `function isClient(): boolean;`
- **iseasyedaproedition**: `function isEasyEDAProEdition(): boolean;`
- **iseditorcurrentversiongreaterthanorequal**: `function isEditorCurrentVersionGreaterThanOrEqual(version: string): boolean;`
- **iseditorcurrentversionlessthanorequal**: `function isEditorCurrentVersionLessThanOrEqual(version: string): boolean;`
- **ishalfofflinemode**: `function isHalfOfflineMode(): boolean;`
- **isjlcedaproedition**: `function isJLCEDAProEdition(): boolean;`
- **isofflinemode**: `function isOfflineMode(): boolean;`
- **isonlinemode**: `function isOnlineMode(): boolean;`
- **isproprivateedition**: `function isProPrivateEdition(): boolean;`
- **isweb**: `function isWeb(): boolean;`

---

## SYS_Event

系统 / 事件类

> 注册系统级事件回调

```typescript
class SYS_Event
```

- **addprogressbareventlistener**: `function addProgressBarEventListener( 	id: string, 	callFn: (props: ISYS_ProgressBarEventProps) => void | Promise<void>, 	onlyOnce?: boolean, 	actions?: ESYS_ProgressBarAction[], ): void;`
- **iseventlisteneralreadyexist**: `function isEventListenerAlreadyExist(id: string): boolean;`
- **removeeventlistener**: `function removeEventListener(id: string): boolean;`

---

## SYS_ExternalApi

外部接口注入管理类

> 提供扩展注入自己开发的上层接口的能力，供其他扩展、独立脚本与 runApi 调用； - 支持命名冲突检测：多个扩展注册同名接口时，输出冲突警告日志，调用时默认走最早注册的那个； - 支持生命周期管理：扩展卸载时自动注销其注册的接口，其他扩展再次调用该接口将报错； - 支持注入 Help 元数据：注册时附带说明、参数、返回值、示例，供 [SYS\_Help](classes/SYS_Help.md) 渐进式披露 调用入口为沙盒内的 `external` 对象（Proxy 动态调用），注册 / 注销统一通过本类的 `register` / `unregister`

```typescript
class SYS_ExternalApi
```

- **register**: `function register( 	namespace: string, 	apiName: string, 	callFn: (...args: any[]) => any | Promise<any>, 	help?: ISYS_ExternalApiHelp, ): void;`
- **unregister**: `function unregister(namespace: string, apiName: string): boolean;`

---

## SYS_FileManager

System / file manager class

```typescript
class SYS_FileManager
```

- **extractlibinfo**: `function extractLibInfo(data: File | Array<File>): Promise<any>;`
- **extractprojectinfo**: `function extractProjectInfo(data: File): Promise<any>;`
- **getcbbfilebycbbuuid**: `function getCbbFileByCbbUuid( 	cbbUuid: string, 	libraryUuid?: string, 	props?: ISYS_FileManagerCbbFileOptions, ): Promise<File | undefined>;`
- **getdevicefilebydeviceuuid**: `function getDeviceFileByDeviceUuid( 	deviceUuid: string | Array<string>, 	libraryUuid?: string, 	fileType?: 'elibz' | 'elibz2', ): Promise<File | undefined>;`
- **getdocumentfile**: `function getDocumentFile( 	fileName?: string, 	password?: string, 	fileType?: 'epro' | 'epro2', ): Promise<File | undefined>;`
- **getdocumentfootprintsources**: `function getDocumentFootprintSources(): Promise<Array<ISYS_FileManagerDocumentFootprintSourceItem>>;`
- **getdocumentsource**: `function getDocumentSource(): Promise<string | undefined>;`
- **getfootprintfilebyfootprintuuid**: `function getFootprintFileByFootprintUuid( 	footprintUuid: string | Array<string>, 	libraryUuid?: string, 	fileType?: 'elibz' | 'elibz2', ): Promise<File | undefined>;`
- **getpanellibraryfilebypanellibraryuuid**: `function getPanelLibraryFileByPanelLibraryUuid( 	panelLibraryUuid: string | Array<string>, 	libraryUuid?: string, 	fileType?: 'elibz' | 'elibz2', ): Promise<File | undefined>;`
- **getprojectfile**: `function getProjectFile( 	fileName?: string, 	password?: string, 	fileType?: 'epro' | 'epro2', ): Promise<File | undefined>;`
- **getprojectfilebyprojectuuid**: `function getProjectFileByProjectUuid( 	projectUuid: string, 	fileName?: string, 	password?: string, 	fileType?: 'epro' | 'epro2', ): Promise<File | undefined>;`
- **getschematicfile**: `function getSchematicFile( 	fileName?: string, 	password?: string, 	fileType?: 'epro' | 'epro2', ): Promise<File | undefined>;`
- **getsymbolfilebysymboluuid**: `function getSymbolFileBySymbolUuid( 	symbolUuid: string | Array<string>, 	libraryUuid?: string, 	fileType?: 'elibz' | 'elibz2', ): Promise<File | undefined>;`
- **importlibrary**: `function importLibrary( 	libraryUuid: string, 	libraryFile: File, ): Promise<ILIB_LibraryFileImportResult | undefined>;`
- **importprojectbyprojectfile**: `function importProjectByProjectFile( 	projectFile: File, 	fileType?: 		| 'JLCEDA' 		| 'JLCEDA Pro' 		| 'EasyEDA' 		| 'EasyEDA Pro' 		| 'Allegro' 		| 'OrCAD' 		| 'EAGLE' 		| 'KiCad' 		| 'PADS' 		| 'LTspice', 	props?: ISYS_FileManagerImportProjectOptions, 	saveTo?: TSYS_FileManagerImportProjectSaveTo, 	librariesImportSetting?: ISYS_FileManagerLibrariesImportOptions, ): Promise<IDMT_BriefProjectItem | undefined>;`
- **importprojectbyprojectfile_1**: `function importProjectByProjectFile( 	projectFile: File, 	fileType?: 'Altium Designer' | 'Protel', 	props?: ISYS_FileManagerImportProjectOptions, 	saveTo?: TSYS_FileManagerImportProjectSaveTo, 	librariesImportSetting?: ISYS_FileManagerLibrariesImportOptions, ): Promise<IDMT_BriefProjectItem | undefined>;`
- **setdocumentsource**: `function setDocumentSource(source: string): Promise<boolean>;`

---

## SYS_FileSystem

System / file system interaction class

```typescript
class SYS_FileSystem
```

- **createdirectoryinfilesystem**: `function createDirectoryInFileSystem(folderPath: string): Promise<boolean>;`
- **createobjecturl**: `function createObjectURL(blob: Blob | File): string;`
- **deletefileinfilesystem**: `function deleteFileInFileSystem(uri: string, force?: boolean): Promise<boolean>;`
- **existspathinfilesystem**: `function existsPathInFileSystem(uri: string): Promise<boolean>;`
- **getdocumentspath**: `function getDocumentsPath(): Promise<string>;`
- **getedapath**: `function getEdaPath(): Promise<string>;`
- **getextensionfile**: `function getExtensionFile(uri: string): Promise<File | undefined>;`
- **getlibrariespaths**: `function getLibrariesPaths(): Promise<Array<string>>;`
- **getprojectspaths**: `function getProjectsPaths(): Promise<Array<string>>;`
- **listfilesoffilesystem**: `function listFilesOfFileSystem( 	folderPath: string, 	recursive?: boolean, ): Promise<Array<ISYS_FileSystemFileList>>;`
- **openreadfiledialog**: `function openReadFileDialog( 	filenameExtensions?: string | Array<string>, 	multiFiles?: true, ): Promise<Array<File> | undefined>;`
- **openreadfiledialog_1**: `function openReadFileDialog( 	filenameExtensions?: string | Array<string>, 	multiFiles?: false, ): Promise<File | undefined>;`
- **openreadfilepathdialog**: `function openReadFilePathDialog( 	filenameExtensions?: string | Array<string>, 	multiFiles?: true, ): Promise<Array<string>>;`
- **openreadfilepathdialog_1**: `function openReadFilePathDialog( 	filenameExtensions?: string | Array<string>, 	multiFiles?: false, ): Promise<string | undefined>;`
- **openreadfolderdialog**: `function openReadFolderDialog(): Promise<Array<ISYS_FileSystemFolderFileItem>>;`
- **openreadfolderpathdialog**: `function openReadFolderPathDialog(): Promise<string | undefined>;`
- **readfilefromfilesystem**: `function readFileFromFileSystem(uri: string): Promise<File | undefined>;`
- **revokeobjecturl**: `function revokeObjectURL(url: string): void;`
- **savefile**: `function saveFile(fileData: File | Blob, fileName?: string): Promise<void>;`
- **savefiletofilesystem**: `function saveFileToFileSystem( 	uri: string, 	fileData: File | Blob, 	fileName?: string, ): Promise<boolean>;`

---

## SYS_FontManager

System / font manager class

> Configure the list of system fonts that EasyEDA Pro is allowed to use

```typescript
class SYS_FontManager
```

- **addfont**: `function addFont(fontName: string): Promise<boolean>;`
- **deletefont**: `function deleteFont(fontName: string): Promise<boolean>;`
- **getfontslist**: `function getFontsList(): Promise<Array<string>>;`

---

## SYS_FormatConversion

System / format conversion (Chameleon) class

> Perform cross file format conversion with other board-level EDA software

```typescript
class SYS_FormatConversion
```

- **convertaltiumdesignerlibrariestoeasyedamultifiles**: `function convertAltiumDesignerLibrariesToEasyEDAMultiFiles( 	file: File | Array<File>, ): Promise<Array<File>>;`
- **convertaltiumdesignerlibrariestoeasyedasinglefile**: `function convertAltiumDesignerLibrariesToEasyEDASingleFile( 	file: File | Array<File>, ): Promise<File | undefined>;`
- **convertdisalibrariestoeasyedamultifiles**: `function convertDisaLibrariesToEasyEDAMultiFiles(file: File | Array<File>): Promise<Array<File>>;`
- **convertdisalibrariestoeasyedasinglefile**: `function convertDisaLibrariesToEasyEDASingleFile( 	file: File | Array<File>, ): Promise<File | undefined>;`

---

## SYS_HeaderMenu

System / header menu class

```typescript
class SYS_HeaderMenu
```

- **insertheadermenus**: `function insertHeaderMenus(headerMenus: ISYS_HeaderMenus): Promise<void>;`
- **insertsystemheadermenuitem**: `function insertSystemHeaderMenuItem( 	env: ESYS_HeaderMenuEnvironment, 	id: Array<string>, 	props: ISYS_HeaderMenuInsertSystemMenuItemOptions, ): Promise<string | undefined>;`
- **removeheadermenus**: `function removeHeaderMenus(): void;`
- **removesystemheadermenuitem**: `function removeSystemHeaderMenuItem( 	id: Array<string>, 	props?: ISYS_HeaderMenuRemoveSystemMenuItemOptions, ): Promise<boolean>;`
- **replaceheadermenus**: `function replaceHeaderMenus(headerMenus: ISYS_HeaderMenus): Promise<void>;`

---

## SYS_Help

Help 渐进式披露类

> 用于渐进式披露外部 API（`eda`）、lc-protocol 格式类型（`format`）与扩展注入接口（`external`）的信息； AI 可先获取 API 总览（各命名空间下全部类型条目 `{ name, comment }`）， 再按需查询单个命名空间、单个类 / 类型、单个方法的详细用法（入参、出参、返回值）， 无需翻阅大量外部文档

```typescript
class SYS_Help
```

- **help**: `function help( 	namespace?: string, 	className?: string, 	methodName?: string, ): Promise<ISYS_HelpData | Record<string, any> | ISYS_HelpClassSummary | ISYS_HelpMethodDetail>;`

---

## SYS_I18n

System / multilingual class

> Use the multilingual system to display multilingual text

```typescript
class SYS_I18n
```

- **addlanguagechangedeventlistener**: `function addLanguageChangedEventListener( 	id: string, 	callFn: (newLanguage: string, lastLanguage: string) => void | Promise<void>, 	onlyOnce: boolean, ): void;`
- **getallsupportedlanguages**: `function getAllSupportedLanguages(): Array<string>;`
- **getcurrentlanguage**: `function getCurrentLanguage(): Promise<string>;`
- **importmultilingual**: `function importMultilingual(language: string, source: TSYS_LanguageKeyValuePairs): boolean;`
- **importmultilinguallanguage**: `function importMultilingualLanguage( 	namespace: string, 	language: string, 	source: TSYS_LanguageKeyValuePairs, ): boolean;`
- **importmultilingualnamespace**: `function importMultilingualNamespace( 	namespace: string, 	source: ISYS_MultilingualLanguagesData, ): boolean;`
- **iseventlisteneralreadyexist**: `function isEventListenerAlreadyExist(id: string): boolean;`
- **islanguagesupported**: `function isLanguageSupported(language: string): boolean;`
- **removeeventlistener**: `function removeEventListener(id: string): boolean;`
- **text**: `function text(tag: string, namespace?: string, language?: string, ...args: Array<any>): string;`

---

## SYS_IFrame

System / iframe window class

```typescript
class SYS_IFrame
```

- **closeiframe**: `function closeIFrame(id?: string): Promise<boolean>;`
- **hideiframe**: `function hideIFrame(id?: string): Promise<boolean>;`
- **isiframealreadyexist**: `function isIFrameAlreadyExist(id: string): Promise<boolean>;`
- **modifyiframe**: `function modifyIFrame( 	id: string, 	props: { 		title?: string; 		width?: number; 		height?: number; 		x?: number; 		y?: number; 	}, ): Promise<boolean>;`
- **openiframe**: `function openIFrame( 	htmlFileName: string, 	width?: number, 	height?: number, 	id?: string, 	props?: ISYS_IFrameOpenOptions, ): Promise<boolean>;`
- **showiframe**: `function showIFrame(id?: string): Promise<boolean>;`

---

## SYS_LoadingAndProgressBar

System / loading and progress bar class

```typescript
class SYS_LoadingAndProgressBar
```

- **destroyloading**: `function destroyLoading(): void;`
- **destroyprogressbar**: `function destroyProgressBar(): void;`
- **showloading**: `function showLoading(): void;`
- **showprogressbar**: `function showProgressBar(progress?: number, title?: string): void;`

---

## SYS_Log

System / log class

```typescript
class SYS_Log
```

- **add**: `function add(message: string, type?: ESYS_LogType): void;`
- **clear**: `function clear(): void;`
- **export**: `function export(types?: ESYS_LogType | Array<ESYS_LogType>): void;`
- **find**: `function find( 	message: string | Array<string | ISYS_LogFindCondition>, 	types?: ESYS_LogType | Array<ESYS_LogType>, ): Promise<Array<ISYS_LogLine>>;`
- **sort**: `function sort(types?: ESYS_LogType | Array<ESYS_LogType>): Promise<Array<ISYS_LogLine>>;`

---

## SYS_Math

System / math class

> Provides polygon geometry calculation methods, supporting discrete point coordinates and [TPCB\_PolygonSourceArray](types/TPCB_PolygonSourceArray.md) polygon data

```typescript
class SYS_Math
```

- **bboxintersects**: `function bboxIntersects(bbox1: ISYS_MathBBox, bbox2: ISYS_MathBBox): boolean;`
- **calculatearea**: `function calculateArea(polygon: TSYS_MathPolygonInput): number;`
- **calculateperimeter**: `function calculatePerimeter(polygon: TSYS_MathPolygonInput): number;`
- **contains**: `function contains(polygon1: TSYS_MathPolygonInput, polygon2: TSYS_MathPolygonInput): boolean;`
- **containspoint**: `function containsPoint(polygon: TSYS_MathPolygonInput, point: ISYS_MathPoint): boolean;`
- **distancetopoint**: `function distanceToPoint(polygon: TSYS_MathPolygonInput, point: ISYS_MathPoint): number;`
- **getbbox**: `function getBBox(polygon: TSYS_MathPolygonInput): ISYS_MathBBox;`
- **getcentroid**: `function getCentroid(polygon: TSYS_MathPolygonInput): ISYS_MathPoint;`
- **intersection**: `function intersection( 	polygon1: TSYS_MathPolygonInput, 	polygon2: TSYS_MathPolygonInput, ): TSYS_MathPolygonGroup;`
- **intersects**: `function intersects(polygon1: TSYS_MathPolygonInput, polygon2: TSYS_MathPolygonInput): boolean;`
- **rotate**: `function rotate( 	polygon: TSYS_MathPolygonInput, 	angle: number, 	centerX?: number, 	centerY?: number, ): Array<ISYS_MathPoint>;`
- **scale**: `function scale( 	polygon: TSYS_MathPolygonInput, 	scaleX: number, 	scaleY?: number, 	centerX?: number, 	centerY?: number, ): Array<ISYS_MathPoint>;`
- **subtract**: `function subtract( 	polygon1: TSYS_MathPolygonInput, 	polygon2: TSYS_MathPolygonInput, ): TSYS_MathPolygonGroup;`
- **translate**: `function translate(polygon: TSYS_MathPolygonInput, dx: number, dy: number): Array<ISYS_MathPoint>;`
- **union**: `function union( 	polygon1: TSYS_MathPolygonInput, 	polygon2: TSYS_MathPolygonInput, ): TSYS_MathPolygonGroup;`
- **xor**: `function xor( 	polygon1: TSYS_MathPolygonInput, 	polygon2: TSYS_MathPolygonInput, ): TSYS_MathPolygonGroup;`

---

## SYS_Message

System / message notification class

> Generate various non-intrusive reminders for users

```typescript
class SYS_Message
```

- **closetoastmessage**: `function closeToastMessage(id: string): void;`
- **removefollowmousetip**: `function removeFollowMouseTip(tip?: string): Promise<void>;`
- **showfollowmousetip**: `function showFollowMouseTip(tip: string, msTimeout?: number): Promise<void>;`
- **showtoastmessage**: `function showToastMessage( 	message: string, 	messageType?: ESYS_ToastMessageType, 	timer?: number, 	bottomPanel?: ESYS_BottomPanelTab, 	buttonTitle?: string, 	buttonCallbackFn?: string, 	id?: string, ): void;`
- **updatetoastmessage**: `function updateToastMessage(id: string, message: string): void;`

---

## SYS_MessageBox

System / message box class

> Generate message boxes

```typescript
class SYS_MessageBox
```

- **showconfirmationmessage**: `function showConfirmationMessage( 	content: string, 	title?: string, 	mainButtonTitle?: string, 	buttonTitle?: string, 	callbackFn?: (mainButtonClicked: boolean) => void, ): void;`
- **showinformationmessage**: `function showInformationMessage(content: string, title?: string, buttonTitle?: string): void;`

---

## SYS_MessageBus

System / message bus class

```typescript
class SYS_MessageBus
```

- **createprivatemessagebus**: `function createPrivateMessageBus(): void;`
- **publish**: `function publish(topic: string, message: any): void;`
- **publishpublic**: `function publishPublic(topic: string, message: any): void;`
- **pull**: `function pull(topic: string, callbackFn: (message: any) => void): ISYS_MessageBusTask;`
- **pullasync**: `function pullAsync(topic: string): Promise<any>;`
- **pullasyncpublic**: `function pullAsyncPublic(topic: string): Promise<any>;`
- **pullpublic**: `function pullPublic(topic: string, callbackFn: (message: any) => void): ISYS_MessageBusTask;`
- **push**: `function push(topic: string, message: any): void;`
- **pushpublic**: `function pushPublic(topic: string, message: any): void;`
- **removeprivatemessagebus**: `function removePrivateMessageBus(): void;`
- **rpccall**: `function rpcCall(topic: string, message?: any, timeout?: number): Promise<any>;`
- **rpccallpublic**: `function rpcCallPublic(topic: string, message?: any, timeout?: number): Promise<any>;`
- **rpcservice**: `function rpcService(topic: string, callbackFn: (...args: Array<any>) => any | Promise<any>): void;`
- **rpcservicepublic**: `function rpcServicePublic( 	topic: string, 	callbackFn: (...args: Array<any>) => any | Promise<any>, ): void;`
- **subscribe**: `function subscribe(topic: string, callbackFn: (message: any) => void): ISYS_MessageBusTask;`
- **subscribeonce**: `function subscribeOnce(topic: string, callbackFn: (message: any) => void): ISYS_MessageBusTask;`
- **subscribeoncepublic**: `function subscribeOncePublic( 	topic: string, 	callbackFn: (message: any) => void, ): ISYS_MessageBusTask;`
- **subscribepublic**: `function subscribePublic(topic: string, callbackFn: (message: any) => void): ISYS_MessageBusTask;`

---

## SYS_PanelControl

System / panel control class

```typescript
class SYS_PanelControl
```

- **closebottompanel**: `function closeBottomPanel(): void;`
- **closeleftpanel**: `function closeLeftPanel(): void;`
- **closerightpanel**: `function closeRightPanel(): void;`
- **isbottompanellocked**: `function isBottomPanelLocked(): Promise<boolean>;`
- **isleftpanellocked**: `function isLeftPanelLocked(): Promise<boolean>;`
- **isrightpanellocked**: `function isRightPanelLocked(): Promise<boolean>;`
- **openbottompanel**: `function openBottomPanel(tab?: ESYS_BottomPanelTab): void;`
- **openleftpanel**: `function openLeftPanel(tab?: ESYS_LeftPanelTab): void;`
- **openrightpanel**: `function openRightPanel(tab?: ESYS_RightPanelTab): void;`
- **togglebottompanellockstate**: `function toggleBottomPanelLockState(state?: boolean): void;`
- **toggleleftpanellockstate**: `function toggleLeftPanelLockState(state?: boolean): void;`
- **togglerightpanellockstate**: `function toggleRightPanelLockState(state?: boolean): void;`

---

## SYS_RightClickMenu

System / right-click menu class

```typescript
class SYS_RightClickMenu
```

- **changemenu**: `function changeMenu( 	menuId: string, 	menuItems: Array<ISYS_RightClickMenuItem | null>, ): Promise<void>;`
- **getmenu**: `function getMenu(target: ESYS_RightClickMenuTarget): Promise<Array<ISYS_RightClickMenuItem | null>>;`
- **insertmenuitem**: `function insertMenuItem( 	target: ESYS_RightClickMenuTarget, 	menuItem: ISYS_RightClickMenuItem, 	position: ISYS_RightClickMenuItemPosition, ): Promise<boolean>;`
- **removemenuitem**: `function removeMenuItem(target: ESYS_RightClickMenuTarget, menuItemId: string): Promise<boolean>;`
- **replacemenu**: `function replaceMenu( 	target: ESYS_RightClickMenuTarget, 	menuItems: Array<ISYS_RightClickMenuItem | null>, ): Promise<boolean>;`
- **resetmenu**: `function resetMenu(target: ESYS_RightClickMenuTarget): Promise<boolean>;`
- **updatemenuitem**: `function updateMenuItem( 	target: ESYS_RightClickMenuTarget, 	menuItemId: string, 	patch: Partial<Omit<ISYS_RightClickMenuItem, 'id'>>, ): Promise<boolean>;`

---

## SYS_Setting

System / settings class

```typescript
class SYS_Setting
```

- **getjlccolorsilkenabled**: `function getJLCColorSilkEnabled(): Promise<boolean>;`
- **restoredefault**: `function restoreDefault(): Promise<boolean>;`

---

## SYS_ShortcutKey

System / shortcut key class

> Register and manage system shortcut keys

```typescript
class SYS_ShortcutKey
```

- **get**: `function get(id: string): ISYS_ShortcutKeyDataWithUserDefinedShortcutKey | undefined;`
- **getall**: `function getAll(): Record<string, ISYS_ShortcutKeyDataWithUserDefinedShortcutKey>;`
- **getshortcutkeys**: `function getShortcutKeys(includeSystem?: boolean): Promise<Array<ISYS_ShortcutKeyItem>>;`
- **register**: `function register(id: string, props: ISYS_ShortcutKeyDataWithCallFn): boolean;`
- **registershortcutkey**: `function registerShortcutKey( 	shortcutKey: TSYS_ShortcutKeys, 	title: string, 	callbackFn: (shortcutKey: TSYS_ShortcutKeys) => void | Promise<void>, 	documentType?: Array<ESYS_ShortcutKeyEffectiveEditorRange>, 	scene?: Array<ESYS_ShortcutKeyEffectiveEditorScene>, ): Promise<boolean>;`
- **unregister**: `function unregister(id: string): boolean;`
- **unregistershortcutkey**: `function unregisterShortcutKey(shortcutKey: TSYS_ShortcutKeys): Promise<boolean>;`

---

## SYS_Storage

System / storage class

> APIs that can perform extension user configuration storage and browser local storage operations

```typescript
class SYS_Storage
```

- **clearextensionalluserconfigs**: `function clearExtensionAllUserConfigs(): Promise<boolean>;`
- **deleteextensionuserconfig**: `function deleteExtensionUserConfig(key: string): Promise<boolean>;`
- **getextensionalluserconfigs**: `function getExtensionAllUserConfigs(): Record<string, any>;`
- **getextensionuserconfig**: `function getExtensionUserConfig(key: string): any | undefined;`
- **setextensionalluserconfigs**: `function setExtensionAllUserConfigs(configs: Record<string, any>): Promise<boolean>;`
- **setextensionuserconfig**: `function setExtensionUserConfig(key: string, value: any): Promise<boolean>;`

---

## SYS_Timer

System / timer class

> Set Timer

```typescript
class SYS_Timer
```

- **clearintervaltimer**: `function clearIntervalTimer(id: string): boolean;`
- **cleartimeouttimer**: `function clearTimeoutTimer(id: string): boolean;`
- **setintervaltimer**: `function setIntervalTimer( 	id: string, 	timeout: number, 	callFn: (...args: any) => void, 	...args: any ): boolean;`
- **settimeouttimer**: `function setTimeoutTimer( 	id: string, 	timeout: number, 	callFn: (...args: any) => void, 	...args: any ): boolean;`

---

## SYS_ToastMessage

System / toast message class

> Pops up a brief message notification at the edge of the screen, which will automatically disappear after a certain period of time

```typescript
class SYS_ToastMessage
```

- **showmessage**: `function showMessage( 	message: string, 	messageType?: ESYS_ToastMessageType, 	timer?: number, 	bottomPanel?: ESYS_BottomPanelTab, 	buttonTitle?: string, 	buttonCallbackFn?: string, ): void;`

---

## SYS_Tool

System / tool class

```typescript
class SYS_Tool
```

- **netlistcomparison**: `function netlistComparison( 	netlist1: string | ISYS_ToolNetlistSource | File, 	netlist2: string | ISYS_ToolNetlistSource | File, ): Promise<Array<ISYS_ToolNetlistComparisonItem>>;`
- **pcbcomparison**: `function pcbComparison( 	pcb1: string | ISYS_ToolPcbSource | File, 	pcb2: string | ISYS_ToolPcbSource | File, 	options?: ISYS_ToolPcbComparisonOptions, ): Promise<ISYS_ComparisonResponse>;`
- **schematiccomparison**: `function schematicComparison( 	schematicUuid1: string, 	schematicUuid2: string, ): Promise<ISYS_ComparisonResponse>;`

---

## SYS_Unit

System / unit class

> Controls the system data units and unit conversion basic functions. Currently, the schematic data unit span is equivalent to `10mil` or `0.01inch`, and the PCB data unit span is equivalent to `mil`

```typescript
class SYS_Unit
```

- **getfrontenddataunit**: `function getFrontendDataUnit(): Promise<ESYS_Unit | undefined>;`
- **inchtomil**: `function inchToMil(inch: number, numberOfDecimals?: number): number;`
- **inchtomm**: `function inchToMm(inch: number, numberOfDecimals?: number): number;`
- **miltoinch**: `function milToInch(mil: number, numberOfDecimals?: number): number;`
- **miltomm**: `function milToMm(mil: number, numberOfDecimals?: number): number;`
- **mmtoinch**: `function mmToInch(mm: number, numberOfDecimals?: number): number;`
- **mmtomil**: `function mmToMil(mm: number, numberOfDecimals?: number): number;`

---

## SYS_WebSocket

System / WebSocket class

> Interact with the WebSocket server

```typescript
class SYS_WebSocket
```

- **close**: `function close(id: string, code?: number, reason?: string, extensionUuid?: string): void;`
- **register**: `function register( 	id: string, 	serviceUri: string, 	receiveMessageCallFn?: (event: MessageEvent<any>) => void | Promise<void>, 	connectedCallFn?: () => void | Promise<void>, 	protocols?: string | Array<string>, ): void;`
- **send**: `function send(id: string, data: string | Blob | BufferSource, extensionUuid?: string): void;`

---

## SYS_Window

System / window class

> For security, only limited window navigation and listening support is provided. For more operations, use the iframe window [SYS\_IFrame](classes/SYS_IFrame.md)

```typescript
class SYS_Window
```

- **addeventlistener**: `function addEventListener( 	type: ESYS_WindowEventType, 	listener: (ev: any) => any, 	options?: ISYS_WindowAddEventListenerOptions, ): ISYS_WindowEventListenerRemovableObject | undefined;`
- **getcurrenttheme**: `function getCurrentTheme(): Promise<ESYS_Theme>;`
- **geturlanchor**: `function getUrlAnchor(): string;`
- **geturlparam**: `function getUrlParam(key: string): string | null;`
- **getviewportsize**: `function getViewportSize(): ISYS_ViewportSize;`
- **hidestartpagequickstartitems**: `function hideStartPageQuickStartItems(items: Array<ESYS_StartPageQuickStartItem>): Promise<boolean>;`
- **hidestartpagesupportfloatbaritems**: `function hideStartPageSupportFloatBarItems(): Promise<boolean>;`
- **open**: `function open(url: string, target?: ESYS_WindowOpenTarget): void;`
- **openui**: `function openUI(uiName: string, args?: Record<string, any>): Promise<void>;`
- **removeeventlistener**: `function removeEventListener(removableObject: ISYS_WindowEventListenerRemovableObject): void;`
- **urlpushstate**: `function urlPushState(url: string): void;`
- **urlreplacestate**: `function urlReplaceState(url: string): void;`

---

