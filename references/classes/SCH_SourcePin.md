# SCH\_SourcePin class

原理图 &amp; 符号 / 源数据引脚类

## Signature

```typescript
class SCH_SourcePin
```

## Remarks

提供源数据层的引脚几何查询与引脚属性设置，按数据标识寻址，不依赖当前打开的图页

本类接口是\*\*强制异步落盘\*\*的：调用返回 `ok` 只表示改动已进入落盘队列，数据可能还没写到磁盘； 紧接着调用其它接口（尤其是读取类）可能拿到尚未更新的数据

\*\*依赖磁盘文件时\*\*（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件），写完之后必须用 [SCH\_SourceDocument.waitForPersistReady](./SCH_SourceDocument.md) 等到真正落盘； 只想查当前是否还在落盘，用 [SCH\_SourceDocument.getPersistState](./SCH_SourceDocument.md)

\*\*落盘与画布计算是两条独立链路，各有一个等待接口\*\*：

- 需要磁盘文件为最新（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件）→ [waitForPersistReady](./SCH_SourceDocument.md) - 需要画布重建到最新（读网表 / DRC / 区域查询 / 飞线等依赖画布计算的接口）→ [waitForAllDocsConsistent](./SCH_Document.md)

后者等待文档创建、初始化、实时同步批次与源码应用全部落定，并强制一轮拉取校验。写完 Source 后先调用它，可避免读到尚未重建的旧数据

## Methods

<table><thead><tr><th>

Method

</th><th>

Modifiers

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

[getGeometry(options)](./SCH_SourcePin.md)

</td><td>

</td><td>

**_(BETA)_** 获取器件的引脚几何信息

 cli - 一次调用拿到全部引脚的连接点、所在边、方向与本体包围盒，可直接据此生成引出线

</td></tr>
<tr><td>

[setNoConnect(options)](./SCH_SourcePin.md)

</td><td>

</td><td>

**_(BETA)_** 设置 / 取消引脚 No-Connect 属性

 cli - No-Connect 是引脚属性，本接口用于显式标记未使用引脚，避免 DRC 与人工复核将“有意不接”误判为漏接

</td></tr>
</tbody></table>

---

## Method Details

### getgeometry

# SCH\_SourcePin.getGeometry() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

获取器件的引脚几何信息

 cli - 一次调用拿到全部引脚的连接点、所在边、方向与本体包围盒，可直接据此生成引出线

## Signature

```typescript
function getGeometry(
	options: ISCH_SourcePinGetGeometryOptions,
): Promise<TSCH_SourceResult<Array<ISCH_SourcePinGeometryItem>>>;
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

[ISCH\_SourcePinGetGeometryOptions](../interfaces/ISCH_SourcePinGetGeometryOptions.md)

</td><td>

引脚几何查询选项

</td></tr>
</tbody></table>

## Returns

Promise&lt;[TSCH\_SourceResult](../types/TSCH_SourceResult.md)<!-- -->&lt;Array&lt;[ISCH\_SourcePinGeometryItem](../interfaces/ISCH_SourcePinGeometryItem.md)<!-- -->&gt;&gt;&gt;

引脚几何信息列表，失败时通过 `error.code` 返回错误码

## Remarks

返回该器件\*\*全部引脚\*\*的几何信息，顺序与符号模板中的引脚定义顺序一致

与 [SCH\_SourcePrimitiveComponent.get()](./SCH_SourcePrimitiveComponent.md) 返回的 `pins` 相比，本接口额外给出调用方最需要自行推导的几项内容：

- [side](../interfaces/ISCH_SourcePinGeometryItem.md)<!-- -->：引脚从本体哪一侧引出，直接决定引出线朝向 - [length](../interfaces/ISCH_SourcePinGeometryItem.md)<!-- -->：引脚长度，用于计算本体边缘与连接点的间距 - [direction](../interfaces/ISCH_SourcePinGeometryItem.md)<!-- -->：引脚电气方向 - [bodyBBox](../interfaces/ISCH_SourcePinGeometryItem.md)<!-- -->：引脚所属部件的本体包围盒，已包含该器件的旋转与镜像

按 `side` 生成引出线可避免相邻引脚走线几何重叠而被源数据层合并为同一网络， 相关风险见 [SCH\_SourcePrimitiveWire.add()](./SCH_SourcePrimitiveWire.md)

器件不存在时返回 [PRIMITIVE\_NOT\_FOUND](../enums/ESCH_SourceErrorCode.md)<!-- -->； 目标图元存在但不是器件时返回 [PRIMITIVE\_TYPE\_MISMATCH](../enums/ESCH_SourceErrorCode.md)<!-- -->； 器件未绑定符号或符号缺少本体包围盒时返回空列表 ADD since EDA v4.1.91

### setnoconnect

# SCH\_SourcePin.setNoConnect() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

设置 / 取消引脚 No-Connect 属性

 cli - No-Connect 是引脚属性，本接口用于显式标记未使用引脚，避免 DRC 与人工复核将“有意不接”误判为漏接

## Signature

```typescript
function setNoConnect(
	options: ISCH_SourcePinNoConnectOptions,
): Promise<TSCH_SourceResult<ISCH_SourcePinNoConnectResult>>;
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

[ISCH\_SourcePinNoConnectOptions](../interfaces/ISCH_SourcePinNoConnectOptions.md)

</td><td>

No-Connect 属性设置选项

</td></tr>
</tbody></table>

## Returns

Promise&lt;[TSCH\_SourceResult](../types/TSCH_SourceResult.md)<!-- -->&lt;[ISCH\_SourcePinNoConnectResult](../interfaces/ISCH_SourcePinNoConnectResult.md)<!-- -->&gt;&gt;

`primitiveId`<!-- -->、`pinId` 与设置后的 No-Connect 状态，失败时通过 `error.code` 返回错误码

## Remarks

No-Connect 是引脚自身的 `noConnect` 属性，不是独立图元

本接口用于创建或取消引脚的 No-Connect 属性

`pinId` 已包含器件图元 ID，仍需同时传入 `primitiveId`<!-- -->，二者应保持一致

\*\*生效值语义\*\*（与原理图编辑器一致）：No-Connect 的生效状态以图页覆盖值优先，缺省回退至符号模板值。 取消（`noConnect: false`<!-- -->）时，若符号模板引脚本身带 No-Connect，会写入关闭覆盖值将其在本器件上关闭（与编辑器的删除行为一致）； 目标状态已满足时为幂等空操作，直接返回成功

\*\*写入时序\*\*：本接口返回 `ok` 只表示已写入 Source 数据；网表、DRC、区域查询等接口异步刷新，通常需要等待约 1 秒才能读到本次改动；写后立即验证应使用 [get](./SCH_SourcePrimitiveComponent.md) / [getGeometry](./SCH_SourcePin.md)<!-- -->，或等待约 1 秒后重试 ADD since EDA v4.1.116
