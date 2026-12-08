# PNL\_Document class

Panel / document operation class

## Signature

```typescript
class PNL_Document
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

[applyFilterConfiguration(name)](./PNL_Document.md)

</td><td>

</td><td>

**_(BETA)_** 应用过滤方案

</td></tr>
<tr><td>

[getCanvasOrigin()](./PNL_Document.md)

</td><td>

</td><td>

**_(BETA)_** 获取画布原点

</td></tr>
<tr><td>

[getCurrentFilterConfiguration()](./PNL_Document.md)

</td><td>

</td><td>

**_(BETA)_** 获取当前生效的过滤方案

</td></tr>
<tr><td>

[getDocumentInfo()](./PNL_Document.md)

</td><td>

</td><td>

**_(BETA)_** 获取文档头属性

</td></tr>
<tr><td>

[getDocumentStatus()](./PNL_Document.md)

</td><td>

</td><td>

**_(BETA)_** 获取文档状态快照

</td></tr>
<tr><td>

[getFilterConfigurations()](./PNL_Document.md)

</td><td>

</td><td>

**_(BETA)_** 获取全部过滤方案

</td></tr>
<tr><td>

[getGridSetting()](./PNL_Document.md)

</td><td>

</td><td>

**_(BETA)_** 获取栅格设置

</td></tr>
<tr><td>

[getPrimitiveAtPoint(x, y)](./PNL_Document.md)

</td><td>

</td><td>

**_(BETA)_** 获取坐标点上的图元

</td></tr>
<tr><td>

[getPrimitivesInRegion(left, right, top, bottom)](./PNL_Document.md)

</td><td>

</td><td>

**_(BETA)_** 获取矩形区域内的图元

</td></tr>
<tr><td>

[getProductSize()](./PNL_Document.md)

</td><td>

</td><td>

**_(BETA)_** 获取产品尺寸

</td></tr>
<tr><td>

[mmToPixel(mm)](./PNL_Document.md)

</td><td>

</td><td>

**_(BETA)_** 毫米转像素

</td></tr>
<tr><td>

[modifyDocumentInfo(property)](./PNL_Document.md)

</td><td>

</td><td>

**_(BETA)_** 修改文档头属性

</td></tr>
<tr><td>

[navigateToCoordinates(x, y)](./PNL_Document.md)

</td><td>

</td><td>

**_(BETA)_** 定位到指定坐标点

</td></tr>
<tr><td>

[navigateToRegion(left, right, top, bottom)](./PNL_Document.md)

</td><td>

</td><td>

**_(BETA)_** 定位到指定矩形区域

</td></tr>
<tr><td>

[pixelToMm(pixel)](./PNL_Document.md)

</td><td>

</td><td>

**_(BETA)_** 像素转毫米

</td></tr>
<tr><td>

[redo()](./PNL_Document.md)

</td><td>

</td><td>

**_(BETA)_** 重做一步

</td></tr>
<tr><td>

[save()](./PNL_Document.md)

</td><td>

</td><td>

**_(BETA)_** Save Document

</td></tr>
<tr><td>

[setCanvasOrigin(x, y)](./PNL_Document.md)

</td><td>

</td><td>

**_(BETA)_** 设置画布原点

</td></tr>
<tr><td>

[setGridSetting(property)](./PNL_Document.md)

</td><td>

</td><td>

**_(BETA)_** 修改栅格设置

</td></tr>
<tr><td>

[setOriginByCenter()](./PNL_Document.md)

</td><td>

</td><td>

**_(BETA)_** 以板框中心作为画布原点

</td></tr>
<tr><td>

[undo()](./PNL_Document.md)

</td><td>

</td><td>

**_(BETA)_** 撤销一步

</td></tr>
<tr><td>

[undoDraw()](./PNL_Document.md)

</td><td>

</td><td>

**_(BETA)_** 回退一次绘制

</td></tr>
</tbody></table>

---

## Method Details

### applyfilterconfiguration

# PNL\_Document.applyFilterConfiguration() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

应用过滤方案

## Signature

```typescript
function applyFilterConfiguration(name: string): Promise<boolean>;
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

name

</td><td>

string

</td><td>

方案名称

</td></tr>
</tbody></table>

## Returns

Promise&lt;boolean&gt;

应用是否成功，方案不存在或执行失败返回 `false`

## Remarks

按名称整套切换过滤方案，名称从全部方案接口里取。 切换后原本选中、但新方案里已不可选的对象会被取消选中，扩展自己维护的选中列表要重新读一次。 ADD since EDA v4.1.124

### getcanvasorigin

# PNL\_Document.getCanvasOrigin() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

获取画布原点

## Signature

```typescript
function getCanvasOrigin(): Promise<{ x: number; y: number } | undefined>;
```

## Returns

Promise&lt;{ x: number; y: number } \| undefined&gt;

原点坐标，文档未打开或执行失败返回 `undefined`

## Remarks

画布原点决定所有图元坐标的参考位置（对应文档头 `originX / originY`<!-- -->）；单位为画布像素，默认在画布左上角 ADD since EDA v4.1.124

### getcurrentfilterconfiguration

# PNL\_Document.getCurrentFilterConfiguration() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

获取当前生效的过滤方案

## Signature

```typescript
function getCurrentFilterConfiguration(): Promise<IPNL_FilterConfiguration | undefined>;
```

## Returns

Promise&lt;[IPNL\_FilterConfiguration](../interfaces/IPNL_FilterConfiguration.md) \| undefined&gt;

当前过滤方案，未启用过滤或执行失败返回 `undefined`

## Remarks

读当前正在起作用的那套过滤方案，从里面能看出每类对象现在能不能被选中、显不显示。 扩展想确认「我要选的对象会不会被过滤掉」时先读它，比直接去选再失败省事。 ADD since EDA v4.1.124

### getdocumentinfo

# PNL\_Document.getDocumentInfo() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

获取文档头属性

## Signature

```typescript
function getDocumentInfo(): Promise<IPNL_DocumentInfo | undefined>;
```

## Returns

Promise&lt;[IPNL\_DocumentInfo](../interfaces/IPNL_DocumentInfo.md) \| undefined&gt;

文档头属性，文档未打开或执行失败返回 `undefined`

## Remarks

返回当前面板文档的产品属性（名称、尺寸、材质、厚度、工艺等）；

本接口与 `eda.dmt_Panel.getPanelInfo` 的区别：本接口读取已打开文档的文档头（需先打开面板文档，属性随编辑实时变化），后者读取面板工程条目的元信息（无需打开文档，不随编辑变化） ADD since EDA v4.1.124

### getdocumentstatus

# PNL\_Document.getDocumentStatus() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

获取文档状态快照

## Signature

```typescript
function getDocumentStatus(): Promise<IPNL_DocumentStatus | undefined>;
```

## Returns

Promise&lt;[IPNL\_DocumentStatus](../interfaces/IPNL_DocumentStatus.md) \| undefined&gt;

文档状态快照，文档未打开或执行失败返回 `undefined`

## Remarks

一次调用返回扩展常用的编辑器状态（能否撤销 / 重做、缩放、框选模式、选中数量、各类命令是否可用等）， 免去扩展零散调多个查询接口去推测状态；读到的是一次性快照，做过画布操作要重新读。 ADD since EDA v4.1.124

### getfilterconfigurations

# PNL\_Document.getFilterConfigurations() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

获取全部过滤方案

## Signature

```typescript
function getFilterConfigurations(): Promise<Array<IPNL_FilterConfiguration>>;
```

## Returns

Promise&lt;Array&lt;[IPNL\_FilterConfiguration](../interfaces/IPNL_FilterConfiguration.md)<!-- -->&gt;&gt;

过滤方案数组，无方案或执行失败返回空数组

## Remarks

读面板的全部选择过滤器方案（含面板自带的方案）。 方案决定哪些类型的图元能被选中、哪些在画布上显示；拿到名字后可以整套切换。 ADD since EDA v4.1.124

### getgridsetting

# PNL\_Document.getGridSetting() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

获取栅格设置

## Signature

```typescript
function getGridSetting(): Promise<IPNL_GridSetting | undefined>;
```

## Returns

Promise&lt;[IPNL\_GridSetting](../interfaces/IPNL_GridSetting.md) \| undefined&gt;

栅格设置，文档未打开或执行失败返回 `undefined`

## Remarks

读画布上网格的间距、样式，以及绘制时是否吸附到网格。 网格只是对齐辅助，不参与导出和生成。 ADD since EDA v4.1.124

### getprimitiveatpoint

# PNL\_Document.getPrimitiveAtPoint() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

获取坐标点上的图元

## Signature

```typescript
function getPrimitiveAtPoint(x: number, y: number): Promise<IPNL_Primitive | undefined>;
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

坐标点 X（px）

</td></tr>
<tr><td>

y

</td><td>

number

</td><td>

坐标点 Y（px，向上为正）

</td></tr>
</tbody></table>

## Returns

Promise&lt;[IPNL\_Primitive](../interfaces/IPNL_Primitive.md) \| undefined&gt;

坐标点上的图元，坐标点无法命中图元或执行失败返回 `undefined`

## Remarks

本操作和前端鼠标点击操作类似，将会获取指定坐标点上的图元；

返回的引用只提供图元类型和 ID。需要几何数据时，请按图元类型和 ID 调用对应的查询接口 ADD since EDA v4.1.124

### getprimitivesinregion

# PNL\_Document.getPrimitivesInRegion() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

获取矩形区域内的图元

## Signature

```typescript
function getPrimitivesInRegion(
	left: number,
	right: number,
	top: number,
	bottom: number,
): Promise<Array<IPNL_Primitive>>;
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

矩形框第一 X 坐标（px）

</td></tr>
<tr><td>

right

</td><td>

number

</td><td>

矩形框第二 X 坐标（px）

</td></tr>
<tr><td>

top

</td><td>

number

</td><td>

矩形框第一 Y 坐标（px，向上为正）

</td></tr>
<tr><td>

bottom

</td><td>

number

</td><td>

矩形框第二 Y 坐标（px，向上为正）

</td></tr>
</tbody></table>

## Returns

Promise&lt;Array&lt;[IPNL\_Primitive](../interfaces/IPNL_Primitive.md)<!-- -->&gt;&gt;

区域内的图元数组，区域无图元或执行失败返回空数组

## Remarks

获取与指定矩形区域存在相交的图元集合；

返回的引用只提供图元类型和 ID。需要几何数据时，请按图元类型和 ID 调用对应的查询接口 ADD since EDA v4.1.124

### getproductsize

# PNL\_Document.getProductSize() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

获取产品尺寸

## Signature

```typescript
function getProductSize(): Promise<{ width: string; height: string } | undefined>;
```

## Returns

Promise&lt;{ width: string; height: string } \| undefined&gt;

产品宽高（带单位字符串），无板框轮廓或执行失败返回 `undefined`

## Remarks

取板框层轮廓的实际生产尺寸，宽高为带单位字符串（如 `'393mm'`<!-- -->），由实现层在内部完成像素到毫米的换算 ADD since EDA v4.1.124

### mmtopixel

# PNL\_Document.mmToPixel() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

毫米转像素

## Signature

```typescript
function mmToPixel(mm: number): number;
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

mm

</td><td>

number

</td><td>

毫米值

</td></tr>
</tbody></table>

## Returns

number

对应的像素值（不做取整，与业务换算保持同一精度），非法入参返回 `0`

## Remarks

按 100 DPI 换算，1 px = 0.254 mm，结果不取整 ADD since EDA v4.1.124

### modifydocumentinfo

# PNL\_Document.modifyDocumentInfo() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

修改文档头属性

## Signature

```typescript
function modifyDocumentInfo(
	property: Partial<Omit<IPNL_DocumentInfo, 'docType'>>,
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

property

</td><td>

Partial&lt;Omit&lt;[IPNL\_DocumentInfo](../interfaces/IPNL_DocumentInfo.md)<!-- -->, 'docType'&gt;&gt;

</td><td>

待更新的文档头属性（传需要修改的字段即可）

</td></tr>
</tbody></table>

## Returns

Promise&lt;boolean&gt;

修改是否成功，执行失败返回 `false`

## Remarks

部分更新语义：通常只修改传入的字段，材质变更时的联动规则见下文

不支持修改文档类型 `docType`

材质决定可用的厚度、表面工艺和遮盖颜色。传入不支持的值时，使用对应列表中的首个值。 仅修改 `material` 时，厚度和表面工艺使用新材质的默认值 ADD since EDA v4.1.124

### navigatetocoordinates

# PNL\_Document.navigateToCoordinates() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

定位到指定坐标点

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

中心点 X 坐标（px）

</td></tr>
<tr><td>

y

</td><td>

number

</td><td>

中心点 Y 坐标（px，向上为正）

</td></tr>
</tbody></table>

## Returns

Promise&lt;boolean&gt;

操作是否成功，执行失败返回 `false`

## Remarks

本接口在画布上定位到以传入坐标为中心的视野； ADD since EDA v4.1.124

### navigatetoregion

# PNL\_Document.navigateToRegion() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

定位到指定矩形区域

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

矩形框第一 X 坐标（px）

</td></tr>
<tr><td>

right

</td><td>

number

</td><td>

矩形框第二 X 坐标（px）

</td></tr>
<tr><td>

top

</td><td>

number

</td><td>

矩形框第一 Y 坐标（px，向上为正）

</td></tr>
<tr><td>

bottom

</td><td>

number

</td><td>

矩形框第二 Y 坐标（px，向上为正）

</td></tr>
</tbody></table>

## Returns

Promise&lt;boolean&gt;

操作是否成功，执行失败返回 `false`

## Remarks

本接口在前端画布上定位到指定的区域，区域数据为相对于画布原点的偏移；

例如：传入数据为 `{left: 0, right: 60, top: 100, bottom: -20}` =<!-- -->&gt; `navigateToRegion(0, 60, 100, -20)`<!-- -->， 则画布将会定位到以 `[30, 40]` 为中心的，`x` 轴方向长度为 `60`<!-- -->，`y` 轴方向长度为 `120` 的矩形范围；

本接口不进行缩放操作，但会生成指示定位中心及表示区域范围的矩形框； ADD since EDA v4.1.124

### pixeltomm

# PNL\_Document.pixelToMm() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

像素转毫米

## Signature

```typescript
function pixelToMm(pixel: number): number;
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

pixel

</td><td>

number

</td><td>

像素值

</td></tr>
</tbody></table>

## Returns

number

对应的毫米值，非法入参返回 `0`

## Remarks

按 100 DPI 换算，1 px = 0.254 mm，结果不取整 ADD since EDA v4.1.124

### redo

# PNL\_Document.redo() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

重做一步

## Signature

```typescript
function redo(): Promise<boolean>;
```

## Returns

Promise&lt;boolean&gt;

是否实际执行了重做，无可重做内容或执行失败返回 `false`

## Remarks

重做最近一次被撤销的记录；执行新的写操作会清空可重做历史 ADD since EDA v4.1.124

### save

# PNL\_Document.save() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Save Document

## Signature

```typescript
function save(): Promise<boolean>;
```

## Returns

Promise&lt;boolean&gt;

Whether the save operation was successful. Errors such as save failure and upload failure all return `false`

## Example

```javascript
// 1. 创建测试面板并打开（save 只对已打开的面板生效）
const panelUuid = await eda.dmt_Panel.createPanel();
await new Promise(r => setTimeout(r, 1500));
await eda.dmt_EditorControl.openDocument(panelUuid);
await new Promise(r => setTimeout(r, 1000));

// 2. 保存面板文档
const saved = await eda.pnl_Document.save();
console.log('saved:', saved);

// 3. 删除本例创建的测试面板，保持工程整洁
const deleted = await eda.dmt_Panel.deletePanel(panelUuid);
console.log('deleted:', deleted);
```

### setcanvasorigin

# PNL\_Document.setCanvasOrigin() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

设置画布原点

## Signature

```typescript
function setCanvasOrigin(x: number, y: number): Promise<boolean>;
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

原点 X 坐标（px）

</td></tr>
<tr><td>

y

</td><td>

number

</td><td>

原点 Y 坐标（px，向上为正）

</td></tr>
</tbody></table>

## Returns

Promise&lt;boolean&gt;

设置是否成功，执行失败返回 `false`

## Remarks

修改后所有图元坐标的参考位置随之改变，但图元在画布上的实际位置不变；坐标为画布像素 ADD since EDA v4.1.124

### setgridsetting

# PNL\_Document.setGridSetting() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

修改栅格设置

## Signature

```typescript
function setGridSetting(property: Partial<IPNL_GridSetting>): Promise<boolean>;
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

property

</td><td>

Partial&lt;[IPNL\_GridSetting](../interfaces/IPNL_GridSetting.md)<!-- -->&gt;

</td><td>

待更新的栅格字段

</td></tr>
</tbody></table>

## Returns

Promise&lt;boolean&gt;

修改是否成功，执行失败返回 `false`

## Remarks

只改传入的字段，没传的保持原值；间距单位是画布像素。 ADD since EDA v4.1.124

### setoriginbycenter

# PNL\_Document.setOriginByCenter() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

以板框中心作为画布原点

## Signature

```typescript
function setOriginByCenter(): Promise<boolean>;
```

## Returns

Promise&lt;boolean&gt;

设置是否成功，无板框或执行失败返回 `false`

## Remarks

对应编辑器命令「原点设为板框中心」，常用于按中心对称布局的场景 ADD since EDA v4.1.124

### undo

# PNL\_Document.undo() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

撤销一步

## Signature

```typescript
function undo(): Promise<boolean>;
```

## Returns

Promise&lt;boolean&gt;

是否实际执行了撤销，无可撤销内容或执行失败返回 `false`

## Remarks

与编辑器菜单上的「撤销」是同一个操作：回退最近一步修改，没有可回退内容时什么也不做并返回 `false`<!-- -->。 扩展调一次写类接口（创建、修改、删除图元等）就算一步，不管这一次实际改了几个图元，都只撤一次。 ADD since EDA v4.1.124

### undodraw

# PNL\_Document.undoDraw() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

回退一次绘制

## Signature

```typescript
function undoDraw(): Promise<boolean>;
```

## Returns

Promise&lt;boolean&gt;

回退是否成功，不在绘制状态或执行失败返回 `false`

## Remarks

仅用于绘制过程中回退上一个节点（与「撤销历史记录」无关）；不在绘制状态时返回 `false` ADD since EDA v4.1.124
