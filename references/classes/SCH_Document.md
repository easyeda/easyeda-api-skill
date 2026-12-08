# SCH\_Document class

Schematic &amp; symbol / document operation class

## Signature

```typescript
class SCH_Document
```

## Remarks

Operations performed on the design document as a whole

## Methods

<table><thead><tr><th>

Method

</th><th>

Modifiers

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

[autoLayout(props)](./SCH_Document.md)

</td><td>

</td><td>

**_(BETA)_** Auto layout

</td></tr>
<tr><td>

[autoRouting(props)](./SCH_Document.md)

</td><td>

</td><td>

**_(BETA)_** Auto routing

</td></tr>
<tr><td>

[checkComponentOverlaps()](./SCH_Document.md)

</td><td>

</td><td>

**_(BETA)_** 检查当前原理图图页中的疑似器件重叠

 cli - 放置或移动器件后，检查整张原理图图页并定位疑似重叠的器件对

</td></tr>
<tr><td>

[getCurrentFilterConfiguration()](./SCH_Document.md)

</td><td>

</td><td>

**_(BETA)_** Get Current canvas filter configuration

</td></tr>
<tr><td>

[getElementsInRegion(options)](./SCH_Document.md)

</td><td>

</td><td>

获取区域内的元素

 cli - 一次调用取回区域内全部元素的业务属性，无需逐图元查询

</td></tr>
<tr><td>

[getPrimitiveAtPoint(x, y)](./SCH_Document.md)

</td><td>

</td><td>

**_(BETA)_** Get The primitive at the coordinate point

</td></tr>
<tr><td>

[getPrimitivesInRegion(left, right, top, bottom)](./SCH_Document.md)

</td><td>

</td><td>

**_(BETA)_** Get All primitives in the region

</td></tr>
<tr><td>

[importChanges()](./SCH_Document.md)

</td><td>

</td><td>

Import changes from the PCB

</td></tr>
<tr><td>

[navigateToCoordinates(x, y)](./SCH_Document.md)

</td><td>

</td><td>

**_(BETA)_** Locate to canvas coordinate

</td></tr>
<tr><td>

[navigateToRegion(left, right, top, bottom)](./SCH_Document.md)

</td><td>

</td><td>

**_(BETA)_** Locate to canvas region

</td></tr>
<tr><td>

[renderRegion(options)](./SCH_Document.md)

</td><td>

</td><td>

渲染区域

 cli - 一次调用取回指定区域的图像文件，无需前端截图

</td></tr>
<tr><td>

[save()](./SCH_Document.md)

</td><td>

</td><td>

Save Document

</td></tr>
<tr><td>

[waitForAllDocsConsistent(params)](./SCH_Document.md)

</td><td>

</td><td>

**_(BETA)_** 等待原理图全部文档的一致性任务完成

 cli - 写完 Source API 后要读网表 / DRC / 区域查询 / 飞线等依赖画布计算的接口时，必须先调用本接口等画布重建完成，否则会读到尚未重建的旧数据

</td></tr>
</tbody></table>

---

## Method Details

### autolayout

# SCH\_Document.autoLayout() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Auto layout

## Signature

```typescript
function autoLayout(props?: ISCH_DocumentAutoLayoutOptions): Promise<any>;
```

## Parameters

<table><thead><tr><th>

Parameter

</th><th>

Type

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

props

</td><td>

[ISCH\_DocumentAutoLayoutOptions](../interfaces/ISCH_DocumentAutoLayoutOptions.md)

</td><td>

_(Optional)_ Auto layout parameter

</td></tr>
</tbody></table>

## Returns

Promise&lt;any&gt;

Auto layout result

## Remarks

If no parameters are passed in, auto layout will be performed for all devices

## Example

```javascript
// 1. 创建测试原理图并打开（文档级 API 作用于当前激活的原理图）
const schematicUuid = await eda.dmt_Schematic.createSchematic();
await new Promise(r => setTimeout(r, 1500));
const schInfo = await eda.dmt_Schematic.getSchematicInfo(schematicUuid);
await eda.dmt_EditorControl.openDocument(schInfo.page[0].uuid);
await new Promise(r => setTimeout(r, 1000));

// 2. 对所有器件执行自动布局（空原理图无器件，立即返回结果对象）
const result = await eda.sch_Document.autoLayout();
console.log('result:', result);

// 3. 清理测试原理图
await new Promise(r => setTimeout(r, 1500));
await eda.dmt_Schematic.deleteSchematic(schematicUuid);
```

### autorouting

# SCH\_Document.autoRouting() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Auto routing

## Signature

```typescript
function autoRouting(props?: ISCH_DocumentAutoRoutingOptions): Promise<any>;
```

## Parameters

<table><thead><tr><th>

Parameter

</th><th>

Type

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

props

</td><td>

[ISCH\_DocumentAutoRoutingOptions](../interfaces/ISCH_DocumentAutoRoutingOptions.md)

</td><td>

_(Optional)_ Auto routing parameter

</td></tr>
</tbody></table>

## Returns

Promise&lt;any&gt;

Auto routing result

## Remarks

If no parameters are passed in, auto routing will be performed for all unrouted nets

注意事项： - 网表键以 `getState_UniqueId()` 为准：新建元件在 `save()` 前可能返回空串，导致与网表键对不上； 如需稳定键，请先 `save()` 或显式传入 `props.netlist` 自建网表源； - netflag / netport 图元需要零长度锚点导线才能生效（缺失时端口 / 旗标不生效），自动布线前请确保锚点导线已补齐

## Example

```javascript
// 1. 创建测试原理图并打开
const schematicUuid = await eda.dmt_Schematic.createSchematic();
await new Promise(r => setTimeout(r, 1000));
const schInfo = await eda.dmt_Schematic.getSchematicInfo(schematicUuid);
await eda.dmt_EditorControl.openDocument(schInfo.page[0].uuid);
await new Promise(r => setTimeout(r, 800));

// 2. 放置两个测试器件并取第一个引脚的坐标（关键字搜索当前版本异常，按 C 编号反查器件）
const devices = await eda.lib_Device.searchByProperties({ supplierId: 'C1523' }, undefined, undefined, undefined, 5, 1);
const sysLibUuid = await eda.lib_LibrariesList.getSystemLibraryUuid();
const device = { libraryUuid: sysLibUuid, uuid: devices[0].uuid };
const comp1 = await eda.sch_PrimitiveComponent.create(device, 800, 800);
const comp2 = await eda.sch_PrimitiveComponent.create(device, 1600, 800);
const pin1 = (await comp1.getAllPins())[0];
const pin2 = (await comp2.getAllPins())[0];

// 3. 在两个引脚上放同名接地标志，构成一个跨器件的 GND 网络
const flag1 = await eda.sch_PrimitiveComponent.createNetFlag('Ground', 'GND', pin1.getState_X(), pin1.getState_Y());
const flag2 = await eda.sch_PrimitiveComponent.createNetFlag('Ground', 'GND', pin2.getState_X(), pin2.getState_Y());
console.log('netFlagIds:', flag1.getState_PrimitiveId(), flag2.getState_PrimitiveId());

// 4. 统计布线前导线数，执行自动布线后再统计一次
const wiresBefore = (await eda.sch_PrimitiveWire.getAllPrimitiveId()).length;
const result = await eda.sch_Document.autoRouting();
const wiresAfter = (await eda.sch_PrimitiveWire.getAllPrimitiveId()).length;
console.log('result:', result);
console.log('wiresBefore:', wiresBefore, 'wiresAfter:', wiresAfter);

// 5. 清理测试原理图（器件与网络标志随文档一起删除）
await new Promise(r => setTimeout(r, 1500));
await eda.dmt_Schematic.deleteSchematic(schematicUuid);
```

### checkcomponentoverlaps

# SCH\_Document.checkComponentOverlaps() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

检查当前原理图图页中的疑似器件重叠

 cli - 放置或移动器件后，检查整张原理图图页并定位疑似重叠的器件对

## Signature

```typescript
function checkComponentOverlaps(): Promise<ISCH_DocumentComponentOverlapResult>;
```

## Returns

Promise&lt;[ISCH\_DocumentComponentOverlapResult](../interfaces/ISCH_DocumentComponentOverlapResult.md)<!-- -->&gt;

图页 UUID、已检查器件数、疑似重叠的器件对与未检查的器件，见 [ISCH\_DocumentComponentOverlapResult](../interfaces/ISCH_DocumentComponentOverlapResult.md)

## Exceptions

[SYS\_ApiError](./SYS_ApiError.md) 未激活原理图图页，或检测到检查期间切换了文档时抛出 [ESYS\_ApiErrorCode.DOCUMENT\_NOT\_ACTIVE](../enums/ESYS_ApiErrorCode.md)

## Remarks

仅比较当前已激活图页内普通器件的画布轴对齐包围盒，不比较不同图页，也不检查网络标识或导线

包围盒存在正面积交集才报告，边缘或角点接触不计入；结果用于视觉布局初筛，不等同于符号本体轮廓碰撞或 DRC 结论

部分相交时，方向由 B 相对于 A 的包围盒中心位置确定，X 向右、Y 向上

查询失败或未取得有效包围盒的器件会列入 `uncheckedComponents`<!-- -->；该列表非空时，即使 `overlaps` 为空，也不能判定整页无疑似重叠

使用 Source API 写入后，先等待写入成功，再调用 [SCH\_Document.waitForAllDocsConsistent()](./SCH_Document.md) 并确认其成功

检查期间应保持目标图页激活且不编辑图页；本接口不创建图页快照，也不保证检测到短暂切离后又切回的操作 ADD since EDA v4.1.118

## Example

```javascript
// 在目标原理图图页已激活时执行检查
const result = await eda.sch_Document.checkComponentOverlaps();
console.log('疑似重叠的器件对：', result.overlaps);
console.log('未检查的器件：', result.uncheckedComponents);
```

### getcurrentfilterconfiguration

# SCH\_Document.getCurrentFilterConfiguration() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Get Current canvas filter configuration

## Signature

```typescript
function getCurrentFilterConfiguration(): Promise<Record<string, boolean> | undefined>;
```

## Returns

Promise&lt;Record&lt;string, boolean&gt; \| undefined&gt;

Current canvas filter configuration; `undefined` indicates that the retrieval failed

## Remarks

ADD since EDA v4.2

### getelementsinregion

# SCH\_Document.getElementsInRegion() method

获取区域内的元素

 cli - 一次调用取回区域内全部元素的业务属性，无需逐图元查询

## Signature

```typescript
function getElementsInRegion(
	options: ISCH_DocumentGetElementsInRegionOptions,
): Promise<TSCH_SourceResult<Array<ISCH_DocumentRegionElement>>>;
```

## Parameters

<table><thead><tr><th>

Parameter

</th><th>

Type

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

options

</td><td>

[ISCH\_DocumentGetElementsInRegionOptions](../interfaces/ISCH_DocumentGetElementsInRegionOptions.md)

</td><td>

区域查询选项

</td></tr>
</tbody></table>

## Returns

Promise&lt;[TSCH\_SourceResult](../types/TSCH_SourceResult.md)<!-- -->&lt;Array&lt;[ISCH\_DocumentRegionElement](../interfaces/ISCH_DocumentRegionElement.md)<!-- -->&gt;&gt;&gt;

区域内的元素列表，失败时通过 `error.code` 返回错误码

## Remarks

全页唯一的区域 / 过滤入口；返回不定长集合，集合大小由区域内元素决定，与入参无关。

\*\*本接口要求工程已在前端打开\*\*：工程未打开时由原理图侧返回 [PROJECT\_NOT\_FOUND](../enums/ESCH_SourceErrorCode.md)<!-- -->；原理图编辑器 / 扩展 API 未就绪或调用超时返回 [INTERNAL\_ERROR](../enums/ESCH_SourceErrorCode.md)<!-- -->；未提供 `branchUuid` 且无法回退当前激活工程分支时返回 [PARAM\_REQUIRED](../enums/ESCH_SourceErrorCode.md)<!-- -->。 客户端会先校验区域：坐标非有限数值或 `minX >= maxX`<!-- -->、`minY >= maxY` 时直接返回 [REGION\_INVALID](../enums/ESCH_SourceErrorCode.md)<!-- -->。 返回结果中若出现未知元素类型，会跳过该元素并 `console.warn`<!-- -->，不影响其余已知元素返回。 与 `sch_SourceDocument` 下直接操作工程源数据、不依赖前端已打开图页的接口不同。 ADD since EDA v4.1.83

### getprimitiveatpoint

# SCH\_Document.getPrimitiveAtPoint() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Get The primitive at the coordinate point

## Signature

```typescript
function getPrimitiveAtPoint(x: number, y: number): Promise<ISCH_Primitive | undefined>;
```

## Parameters

<table><thead><tr><th>

Parameter

</th><th>

Type

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

x

</td><td>

number

</td><td>

Coordinate point X

</td></tr>
<tr><td>

y

</td><td>

number

</td><td>

Coordinate point Y

</td></tr>
</tbody></table>

## Returns

Promise&lt;[ISCH\_Primitive](../interfaces/ISCH_Primitive.md) \| undefined&gt;

The primitive at the coordinate point. If no primitive can be found at the coordinate point, `undefined` will be returned

## Remarks

This operation is similar to clicking with the mouse on the front end; it will get the primitive at the specified coordinate point ADD since EDA v4.2

### getprimitivesinregion

# SCH\_Document.getPrimitivesInRegion() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Get All primitives in the region

## Signature

```typescript
function getPrimitivesInRegion(
	left: number,
	right: number,
	top: number,
	bottom: number,
): Promise<Array<ISCH_Primitive>>;
```

## Parameters

<table><thead><tr><th>

Parameter

</th><th>

Type

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

left

</td><td>

number

</td><td>

First X coordinate of the rectangle

</td></tr>
<tr><td>

right

</td><td>

number

</td><td>

Second X coordinate of the rectangle

</td></tr>
<tr><td>

top

</td><td>

number

</td><td>

First Y coordinate of the rectangle

</td></tr>
<tr><td>

bottom

</td><td>

number

</td><td>

Second Y coordinate of the rectangle

</td></tr>
</tbody></table>

## Returns

Promise&lt;Array&lt;[ISCH\_Primitive](../interfaces/ISCH_Primitive.md)<!-- -->&gt;&gt;

All primitives in the region

## Remarks

This API only returns primitives that are completely contained in the region. If a primitive is partially outside the region, it will be ignored ADD since EDA v4.2

### importchanges

# SCH\_Document.importChanges() method

Import changes from the PCB

## Signature

```typescript
function importChanges(): Promise<boolean>;
```

## Returns

Promise&lt;boolean&gt;

Whether the import operation is successful, import failed or a free schematic return `false`

## Example

```javascript
// 1. 创建测试原理图和测试 PCB
const schematicUuid = await eda.dmt_Schematic.createSchematic();
await new Promise(r => setTimeout(r, 1500));
const pcbUuid = await eda.dmt_Pcb.createPcb();
await new Promise(r => setTimeout(r, 1500));

// 2. 创建板子把原理图与 PCB 关联起来（返回板子名称）
const boardName = await eda.dmt_Board.createBoard(schematicUuid, pcbUuid);
await new Promise(r => setTimeout(r, 1500));
console.log('boardName:', boardName);

// 3. 打开原理图（图页级 UUID），从关联 PCB 导入变更
const schInfo = await eda.dmt_Schematic.getSchematicInfo(schematicUuid);
await eda.dmt_EditorControl.openDocument(schInfo.page[0].uuid);
await new Promise(r => setTimeout(r, 1000));
const imported = await eda.sch_Document.importChanges();
console.log('imported:', imported);

// 4. 清理：删板子、删 PCB、删原理图
await new Promise(r => setTimeout(r, 1500));
await eda.dmt_Board.deleteBoard(boardName);
await new Promise(r => setTimeout(r, 1000));
await eda.dmt_Pcb.deletePcb(pcbUuid);
await new Promise(r => setTimeout(r, 500));
await eda.dmt_Schematic.deleteSchematic(schematicUuid);
```

### navigatetocoordinates

# SCH\_Document.navigateToCoordinates() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Locate to canvas coordinate

## Signature

```typescript
function navigateToCoordinates(x: number, y: number): Promise<boolean>;
```

## Parameters

<table><thead><tr><th>

Parameter

</th><th>

Type

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

x

</td><td>

number

</td><td>

X coordinate

</td></tr>
<tr><td>

y

</td><td>

number

</td><td>

Y coordinate

</td></tr>
</tbody></table>

## Returns

Promise&lt;boolean&gt;

Whether the operation is successful

## Remarks

This API positions on the front-end canvas to the specified coordinate;

The unit span here is 0.01inch ADD since EDA v4.2

### navigatetoregion

# SCH\_Document.navigateToRegion() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Locate to canvas region

## Signature

```typescript
function navigateToRegion(
	left: number,
	right: number,
	top: number,
	bottom: number,
): Promise<boolean>;
```

## Parameters

<table><thead><tr><th>

Parameter

</th><th>

Type

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

left

</td><td>

number

</td><td>

First X coordinate of the rectangle

</td></tr>
<tr><td>

right

</td><td>

number

</td><td>

Second X coordinate of the rectangle

</td></tr>
<tr><td>

top

</td><td>

number

</td><td>

First Y coordinate of the rectangle

</td></tr>
<tr><td>

bottom

</td><td>

number

</td><td>

Second Y coordinate of the rectangle

</td></tr>
</tbody></table>

## Returns

Promise&lt;boolean&gt;

Whether the operation is successful

## Remarks

This API positions on the front-end canvas to the specified region;

For example: the passed-in data is `{left: 0, right: 60, top: 100, bottom: -20}` =<!-- -->&gt; `navigateToRegion(0, 60, 100, -20)`<!-- -->, then the canvas will be positioned to a rectangular range centered at `[30, 40]` with a length of `60` in the x-axis direction and `120` in the y-axis direction;

This API does not perform zooming, but it will generate a rectangle frame indicating the positioning center and the region range;

The unit span here is 0.01inch ADD since EDA v4.2

### renderregion

# SCH\_Document.renderRegion() method

渲染区域

 cli - 一次调用取回指定区域的图像文件，无需前端截图

## Signature

```typescript
function renderRegion(options: ISCH_DocumentRenderRegionOptions): Promise<TSCH_SourceResult<File>>;
```

## Parameters

<table><thead><tr><th>

Parameter

</th><th>

Type

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

options

</td><td>

[ISCH\_DocumentRenderRegionOptions](../interfaces/ISCH_DocumentRenderRegionOptions.md)

</td><td>

区域渲染选项

</td></tr>
</tbody></table>

## Returns

Promise&lt;[TSCH\_SourceResult](../types/TSCH_SourceResult.md)<!-- -->&lt;File&gt;&gt;

渲染结果文件；失败时通过 `error.code` 返回 `INTERNAL_ERROR` / `PARAM_REQUIRED` / `REGION_INVALID`

## Remarks

本接口是文档级接口中唯一返回非 JSON 值的方法，也是唯一会触发渲染的方法。

\*\*本接口要求工程已在前端打开\*\*。pro-sch 的 typed 契约是 `File | undefined`<!-- -->： 成功返回 `File`<!-- -->；目标工程 / 图页不可用、参数非法或渲染失败时一律返回 `undefined` （错误细节只记录在 pro-sch 控制台，不回传业务错误码，因此没有 `PROJECT_NOT_FOUND` 等业务错误码）。 pro-api 收到 `undefined` 或通道 / 传输异常时返回 [INTERNAL\_ERROR](../enums/ESCH_SourceErrorCode.md)<!-- -->；未提供 `branchUuid` 且无法回退当前激活工程分支时返回 [PARAM\_REQUIRED](../enums/ESCH_SourceErrorCode.md)<!-- -->。 客户端会先校验区域：坐标非有限数值或 `minX >= maxX`<!-- -->、`minY >= maxY` 时直接返回 [REGION\_INVALID](../enums/ESCH_SourceErrorCode.md)<!-- -->，不会透传给原理图侧。 与 `sch_SourceDocument` 下直接操作工程源数据、不依赖前端已打开图页的接口不同。 ADD since EDA v4.1.83

### save

# SCH\_Document.save() method

Save Document

## Signature

```typescript
function save(): Promise<boolean>;
```

## Returns

Promise&lt;boolean&gt;

Whether the save operation was successful. Errors such as save failure and upload failure all return `false`

## Remarks

在 headless / 无头环境下，本接口可能返回 `true` 但实际未真正落盘（如网络 / 上传链路异常）， 对落盘结果敏感的流程应通过 [文件系统接口](./SYS_FileSystem.md) 二次核验

## Example

```javascript
// 1. 创建测试原理图并打开（保存作用于当前激活的原理图，openDocument 传图页级 UUID）
const schematicUuid = await eda.dmt_Schematic.createSchematic();
await new Promise(r => setTimeout(r, 1500));
const schInfo = await eda.dmt_Schematic.getSchematicInfo(schematicUuid);
await eda.dmt_EditorControl.openDocument(schInfo.page[0].uuid);
await new Promise(r => setTimeout(r, 1000));

// 2. 保存当前原理图
const saved = await eda.sch_Document.save();
console.log('saved:', saved);

// 3. 清理测试原理图（删除前等 1.5s 让保存变更同步落地）
await new Promise(r => setTimeout(r, 1500));
await eda.dmt_Schematic.deleteSchematic(schematicUuid);
```

### waitforalldocsconsistent

# SCH\_Document.waitForAllDocsConsistent() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

等待原理图全部文档的一致性任务完成

 cli - 写完 Source API 后要读网表 / DRC / 区域查询 / 飞线等依赖画布计算的接口时，必须先调用本接口等画布重建完成，否则会读到尚未重建的旧数据

## Signature

```typescript
function waitForAllDocsConsistent(
	params?: ISCH_DocumentWaitForAllDocsConsistentParams,
): Promise<ISCH_DocumentWaitForAllDocsConsistentResult>;
```

## Parameters

<table><thead><tr><th>

Parameter

</th><th>

Type

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

params

</td><td>

[ISCH\_DocumentWaitForAllDocsConsistentParams](../interfaces/ISCH_DocumentWaitForAllDocsConsistentParams.md)

</td><td>

_(Optional)_ 等待参数

</td></tr>
</tbody></table>

## Returns

Promise&lt;[ISCH\_DocumentWaitForAllDocsConsistentResult](../interfaces/ISCH_DocumentWaitForAllDocsConsistentResult.md)<!-- -->&gt;

等待结果，`ok` 为 `true` 时可安全读取画布与源数据

## Remarks

本接口为文档一致性屏障，调用后持续等待以下任务全部落定才返回。

- 全部文档创建（图页打开与符号打开，含一次性文档）落定 - 文档初始化完成 - 实时同步批次（远端增量应用）执行完毕 - 源码应用完成 - 等待期间动态新增的上述任务同样纳入等待 - 最后对所有已跟踪文档执行一轮拉取校验，把推送延迟转为拉取式收敛

默认只跟踪原理图图页文档，符号文档的增量不在等待范围内。

写源数据后必须先 await 写入接口返回成功，再调用本接口。屏障的拉取校验只能闭环「已提交到工程库的变更的推送延迟」，闭环不了「请求仍在传输途中」；未 await 写入即调用，可能在写入生效前就返回 `ok: true`<!-- -->。

每次等待的收尾都包含一轮对全部已打开图页的拉取校验。高频小写入配合逐次等待会放大后端压力，建议合并写入后单次等待。

仅在原理图编辑器激活时可用。原理图编辑器未加载（如当前激活的是 PCB 或面板编辑器）时该主题无响应方，本接口返回 `ok` 与 `timeout` 均为 `false`<!-- -->、耗时字段为 `0` 的结果；该组合表示接口不可用或调用失败，与「等待超时」区分。

超过 `timeoutMs` 仍未收敛时返回 `ok` 为 `false`<!-- -->、`timeout` 为 `true` 并携带 `details`<!-- -->，不抛错。`details` 中各字段含义：

- `state` 非 `initialized` 表示该文档初始化未完成 - `pendingTasks` 大于 `0` 表示任务堆积 - `lastStatus` 为 `failure` 表示同步批次失败

需要的是磁盘文件最新而非画布重建时，请改用 [waitForPersistReady](./SCH_SourceDocument.md) ADD since EDA v4.1.118

## Example

```javascript
// 1. 写源数据并 await 成功，屏障无法闭环未提交的写入
await eda.sch_PrimitiveComponent.createComponent(...);

// 2. 等待全部图页落稳
const result = await eda.sch_Document.waitForAllDocsConsistent({ timeoutMs: 60000 });

// 3. 落稳后读取画布校验
if (!result.ok) {
  console.log('耗时（毫秒）：', result.endTime - result.startTime);
  console.log('是否超时：', result.timeout);
  console.log('未稳定的文档：', result.details);
}
```
