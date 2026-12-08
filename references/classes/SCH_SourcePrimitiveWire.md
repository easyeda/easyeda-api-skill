# SCH\_SourcePrimitiveWire class

原理图 &amp; 符号 / 源数据导线类

## Signature

```typescript
class SCH_SourcePrimitiveWire
```

## Remarks

直接操作工程源数据的导线接口，按数据标识寻址，不依赖当前打开的图页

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

[add(options)](./SCH_SourcePrimitiveWire.md)

</td><td>

</td><td>

创建导线

 cli - 本接口直接操作工程源数据，无需前端已打开对应图页；连通关系由调用方自行保证

</td></tr>
<tr><td>

[remove(options)](./SCH_SourcePrimitiveWire.md)

</td><td>

</td><td>

删除导线

</td></tr>
<tr><td>

[removePinWires(options)](./SCH_SourcePrimitiveWire.md)

</td><td>

</td><td>

删除指定引脚上的走线

</td></tr>
</tbody></table>

---

## Method Details

### add

# SCH\_SourcePrimitiveWire.add() method

创建导线

 cli - 本接口直接操作工程源数据，无需前端已打开对应图页；连通关系由调用方自行保证

## Signature

```typescript
function add(
	options: ISCH_SourcePrimitiveWireAddOptions,
): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveWireAddResult>>;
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

[ISCH\_SourcePrimitiveWireAddOptions](../interfaces/ISCH_SourcePrimitiveWireAddOptions.md)

</td><td>

导线创建选项

</td></tr>
</tbody></table>

## Returns

Promise&lt;[TSCH\_SourceResult](../types/TSCH_SourceResult.md)<!-- -->&lt;[ISCH\_SourcePrimitiveWireAddResult](../interfaces/ISCH_SourcePrimitiveWireAddResult.md)<!-- -->&gt;&gt;

新建导线组 ID 与写入的网络名称，失败时通过 `error.code` 返回错误码

## Remarks

按传入折线\*\*逐段原样写入\*\*，不会合并、吸附或改写页面上已有的任何导线与图元。

\*\*写入规则\*\*

- 每条线段按入参坐标写入（仅做 API 与源码之间的 Y 轴方向换算）；折线的每个顶点都会保留， 包括共线的中间顶点；长度为 0 的线段会被跳过；

- 每次调用创建一个\*\*新的导线组\*\*，返回的  即该组 ID；

- 传入 [net](../interfaces/ISCH_SourcePrimitiveWireAddOptions.md) 时，网络名写入该组 （位置取首段中点；竖直导线的网络名旋转 90°；按画布默认设置自动转大写），返回值的 `net` 即写入的名称。

\*\*连通关系由调用方保证\*\*

- 需要与已有导线相连时，\*\*端点坐标必须完全一致\*\*；接口不做吸附——画布上的吸附是鼠标绘制时的交互， 打开文件时也不会补做；

- 需要 T 型连接时，先在该点把原有导线拆成两段，再让新导线的端点与拆分点重合（两段可一次传入，也可分两次 add）； - 需要连接器件引脚或连接点时，必须让它作为线段\*\*端点\*\*；导线从连接点上穿过不会连通； - 两条导线交叉处默认不连通。

\*\*junction（结点圆点）\*\*：junction 不是可保存的图元（文件中没有对应记录， `ESCH_PrimitiveType` / `ESCH_SourceElementType` 均不含 Junction），而是由连通图派生的渲染标记； 某点渲染 junction 的条件为：该点无引脚时需是 \*\*≥ 3 条 `LINE` 线段的端点\*\*， 有 1 个引脚时需 ≥ 2 条，有 ≥ 2 个引脚时需 ≥ 1 条。因此一条横线与一条竖线的端点落在横线中段时， 该点电气上连通但不渲染 junction，并显示为灰色未连接点（`r = 1`<!-- -->）， DRC 可能判为 `SHOWFLOATING` / `SHOWDANDLING`<!-- -->。完整判定规则与 T 型连接的最小正确写法见 [SCH\_PrimitiveWire](./SCH_PrimitiveWire.md) 的类注释。

\*\*几何校验\*\*：相邻两点必须水平或垂直（不接受斜线段），几何非法时通过 [WIRE\_GEOMETRY\_INVALID](../enums/ESCH_SourceErrorCode.md) 返回。

\*\*写入异步生效\*\*：本接口返回 `ok` 仅表示已写入 Source 数据；网表 / DRC / 区域查询等接口异步刷新， 通常需等待约 1 秒才能读到本次改动；写后立即验证须使用 Source 的 `get` / `getGeometry`<!-- -->， 或等待约 1 秒后重试；紧随其后的旧快照不代表写入失败 ADD since EDA v4.1.83

### remove

# SCH\_SourcePrimitiveWire.remove() method

删除导线

## Signature

```typescript
function remove(
	options: ISCH_SourcePrimitiveIdOptions,
): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveResult>>;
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

[ISCH\_SourcePrimitiveIdOptions](../interfaces/ISCH_SourcePrimitiveIdOptions.md)

</td><td>

目标标识与导线图元 ID

</td></tr>
</tbody></table>

## Returns

Promise&lt;[TSCH\_SourceResult](../types/TSCH_SourceResult.md)<!-- -->&lt;[ISCH\_SourcePrimitiveResult](../interfaces/ISCH_SourcePrimitiveResult.md)<!-- -->&gt;&gt;

导线图元 ID，失败时通过 `error.code` 返回错误码

## Remarks

\*\*写入异步生效\*\*：本接口返回 `ok` 仅表示已写入 Source 数据；网表 / DRC / 区域查询等接口异步刷新， 通常需等待约 1 秒才能读到本次改动；写后立即验证须使用 Source 的 `get` / `getGeometry`<!-- -->， 或等待约 1 秒后重试；紧随其后的旧快照不代表写入失败 ADD since EDA v4.1.83  cli - 本接口直接操作工程源数据，无需前端已打开对应图页

### removepinwires

# SCH\_SourcePrimitiveWire.removePinWires() method

删除指定引脚上的走线

## Signature

```typescript
function removePinWires(
	options: ISCH_SourcePrimitiveWireRemovePinWiresOptions,
): Promise<TSCH_SourceResult<ISCH_SourcePrimitiveWireRemovePinWiresResult>>;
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

[ISCH\_SourcePrimitiveWireRemovePinWiresOptions](../interfaces/ISCH_SourcePrimitiveWireRemovePinWiresOptions.md)

</td><td>

引脚走线删除选项

</td></tr>
</tbody></table>

## Returns

Promise&lt;[TSCH\_SourceResult](../types/TSCH_SourceResult.md)<!-- -->&lt;[ISCH\_SourcePrimitiveWireRemovePinWiresResult](../interfaces/ISCH_SourcePrimitiveWireRemovePinWiresResult.md)<!-- -->&gt;&gt;

引脚 ID 与删除的走线数量，失败时通过 `error.code` 返回错误码

## Remarks

\*\*写入异步生效\*\*：本接口返回 `ok` 仅表示已写入 Source 数据；网表 / DRC / 区域查询等接口异步刷新， 通常需等待约 1 秒才能读到本次改动；写后立即验证须使用 Source 的 `get` / `getGeometry`<!-- -->， 或等待约 1 秒后重试；紧随其后的旧快照不代表写入失败 ADD since EDA v4.1.83  cli - 本接口直接操作工程源数据，无需前端已打开对应图页
