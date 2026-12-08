# PNL\_PrimitiveDimension class

面板 / 尺寸标注图元类

## Signature

```typescript
class PNL_PrimitiveDimension implements IPNL_PrimitiveAPI
```
**Implements:** [IPNL\_PrimitiveAPI](../interfaces/IPNL_PrimitiveAPI.md)

## Remarks

尺寸标注图元的增删改查；标注值随被测对象变化，单位为画布像素，毫米显示值由编辑器按文档单位换算；坐标为画布坐标（px、Y 轴向上为正） 图元 ID（`primitiveId`<!-- -->）为稳定标识，对应数据模型 `gId`<!-- -->，会话内不变、跨保存有效；编辑器展示编号（`id`<!-- -->，形如 `e` + 序号）由编译器重排下发、会变化，不作为图元标识。

## Methods

<table><thead><tr><th>

Method

</th><th>

Modifiers

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

[create(dimensionType, coordinateSet, primitiveLock, layer)](./PNL_PrimitiveDimension.md)

</td><td>

</td><td>

**_(BETA)_** 创建尺寸标注图元

</td></tr>
<tr><td>

[delete(primitiveIds)](./PNL_PrimitiveDimension.md)

</td><td>

</td><td>

**_(BETA)_** 删除尺寸标注图元

</td></tr>
<tr><td>

[get(primitiveIds)](./PNL_PrimitiveDimension.md)

</td><td>

</td><td>

**_(BETA)_** 获取尺寸标注图元（重载：单个 ID）

</td></tr>
<tr><td>

[get(primitiveIds)](./PNL_PrimitiveDimension.md)

</td><td>

</td><td>

**_(BETA)_** 获取尺寸标注图元（重载：ID 数组）

</td></tr>
<tr><td>

[getAll(layer, primitiveLock)](./PNL_PrimitiveDimension.md)

</td><td>

</td><td>

**_(BETA)_** 获取全部尺寸标注图元

</td></tr>
<tr><td>

[getAllPrimitiveId()](./PNL_PrimitiveDimension.md)

</td><td>

</td><td>

**_(BETA)_** 获取全部尺寸标注图元的 ID

</td></tr>
<tr><td>

[modify(primitiveId, property)](./PNL_PrimitiveDimension.md)

</td><td>

</td><td>

**_(BETA)_** 修改尺寸标注图元属性

</td></tr>
</tbody></table>

---

## Method Details

### create

# PNL\_PrimitiveDimension.create() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

创建尺寸标注图元

## Signature

```typescript
function create(
	dimensionType: EPNL_PrimitiveDimensionType,
	coordinateSet: TPNL_PrimitiveDimensionCoordinateSet,
	primitiveLock?: boolean,
	layer?: EPNL_LayerId,
): Promise<IPNL_PrimitiveDimension | undefined>;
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

dimensionType

</td><td>

[EPNL\_PrimitiveDimensionType](../enums/EPNL_PrimitiveDimensionType.md)

</td><td>

标注类型（长度 / 角度 / 半径 / 智能尺寸）

</td></tr>
<tr><td>

coordinateSet

</td><td>

[TPNL\_PrimitiveDimensionCoordinateSet](../types/TPNL_PrimitiveDimensionCoordinateSet.md)

</td><td>

坐标集，结构须与 `dimensionType` 匹配：长度 / 角度 / 半径 / 智能尺寸分别对应 [IPNL\_PrimitiveDimensionLengthCoordinateSet](../interfaces/IPNL_PrimitiveDimensionLengthCoordinateSet.md) / [IPNL\_PrimitiveDimensionAngleCoordinateSet](../interfaces/IPNL_PrimitiveDimensionAngleCoordinateSet.md) / [IPNL\_PrimitiveDimensionRadiusCoordinateSet](../interfaces/IPNL_PrimitiveDimensionRadiusCoordinateSet.md) / [IPNL\_PrimitiveDimensionSmartCoordinateSet](../interfaces/IPNL_PrimitiveDimensionSmartCoordinateSet.md)

</td></tr>
<tr><td>

primitiveLock

</td><td>

boolean

</td><td>

_(Optional)_ 是否锁定，不传为不锁定

</td></tr>
<tr><td>

layer

</td><td>

[EPNL\_LayerId](../enums/EPNL_LayerId.md)

</td><td>

_(Optional)_ 目标图层，只接受辅助绘图层，传其他图层创建失败

</td></tr>
</tbody></table>

## Returns

Promise&lt;[IPNL\_PrimitiveDimension](./IPNL_PrimitiveDimension.md) \| undefined&gt;

创建的尺寸标注图元对象，创建失败抛出中文错误

## Remarks

面板标注没有单位、线宽、精度、字号这些参数：标注值跟随被测对象，小数位固定两位，文字样式由编辑器统一控制，图层固定落在辅助层 ADD since EDA v4.1.124

### delete

# PNL\_PrimitiveDimension.delete() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

删除尺寸标注图元

## Signature

```typescript
function delete(primitiveIds: string | IPNL_PrimitiveDimension | Array<string> | Array<IPNL_PrimitiveDimension>): Promise<boolean>;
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

primitiveIds

</td><td>

string \| [IPNL\_PrimitiveDimension](./IPNL_PrimitiveDimension.md) \| Array&lt;string&gt; \| Array&lt;[IPNL\_PrimitiveDimension](./IPNL_PrimitiveDimension.md)<!-- -->&gt;

</td><td>

图元 ID、图元对象或它们的数组

</td></tr>
</tbody></table>

## Returns

Promise&lt;boolean&gt;

删除是否成功，任一图元不存在或执行失败返回 `false`

## Remarks

ADD since EDA v4.1.124

### get

# PNL\_PrimitiveDimension.get() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

获取尺寸标注图元（重载：单个 ID）

## Signature

```typescript
function get(primitiveIds: string): Promise<IPNL_PrimitiveDimension | undefined>;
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

primitiveIds

</td><td>

string

</td><td>

图元 ID

</td></tr>
</tbody></table>

## Returns

Promise&lt;[IPNL\_PrimitiveDimension](./IPNL_PrimitiveDimension.md) \| undefined&gt;

图元对象，不存在或执行失败返回 `undefined`

## Remarks

ADD since EDA v4.1.124

### get_1

# PNL\_PrimitiveDimension.get() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

获取尺寸标注图元（重载：ID 数组）

## Signature

```typescript
function get(primitiveIds: Array<string>): Promise<Array<IPNL_PrimitiveDimension>>;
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

primitiveIds

</td><td>

Array&lt;string&gt;

</td><td>

图元 ID 数组

</td></tr>
</tbody></table>

## Returns

Promise&lt;Array&lt;[IPNL\_PrimitiveDimension](./IPNL_PrimitiveDimension.md)<!-- -->&gt;&gt;

图元对象数组，任一图元不存在或执行失败返回空数组

## Remarks

ADD since EDA v4.1.124

### getall

# PNL\_PrimitiveDimension.getAll() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

获取全部尺寸标注图元

## Signature

```typescript
function getAll(
	layer?: EPNL_LayerId,
	primitiveLock?: boolean,
): Promise<Array<IPNL_PrimitiveDimension>>;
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

layer

</td><td>

[EPNL\_LayerId](../enums/EPNL_LayerId.md)

</td><td>

_(Optional)_ 按图层过滤，不传不过滤

</td></tr>
<tr><td>

primitiveLock

</td><td>

boolean

</td><td>

_(Optional)_ 按锁定状态过滤，不传不过滤

</td></tr>
</tbody></table>

## Returns

Promise&lt;Array&lt;[IPNL\_PrimitiveDimension](./IPNL_PrimitiveDimension.md)<!-- -->&gt;&gt;

图元对象数组，无图元或执行失败返回空数组

## Remarks

ADD since EDA v4.1.124

### getallprimitiveid

# PNL\_PrimitiveDimension.getAllPrimitiveId() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

获取全部尺寸标注图元的 ID

## Signature

```typescript
function getAllPrimitiveId(): Promise<Array<string>>;
```

## Returns

Promise&lt;Array&lt;string&gt;&gt;

全部尺寸标注图元 ID 数组，无图元或执行失败返回空数组

## Remarks

ADD since EDA v4.1.124

### modify

# PNL\_PrimitiveDimension.modify() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

修改尺寸标注图元属性

## Signature

```typescript
function modify(
	primitiveId: string | IPNL_PrimitiveDimension,
	property: {
		dimensionType?: EPNL_PrimitiveDimensionType;
		coordinateSet?: TPNL_PrimitiveDimensionCoordinateSet;
		primitiveLock?: boolean;
		layer?: EPNL_LayerId;
	},
): Promise<IPNL_PrimitiveDimension | undefined>;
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

primitiveId

</td><td>

string \| [IPNL\_PrimitiveDimension](./IPNL_PrimitiveDimension.md)

</td><td>

图元 ID 或图元对象

</td></tr>
<tr><td>

property

</td><td>

{ dimensionType?: [EPNL\_PrimitiveDimensionType](../enums/EPNL_PrimitiveDimensionType.md)<!-- -->; coordinateSet?: [TPNL\_PrimitiveDimensionCoordinateSet](../types/TPNL_PrimitiveDimensionCoordinateSet.md)<!-- -->; primitiveLock?: boolean; layer?: [EPNL\_LayerId](../enums/EPNL_LayerId.md) }

</td><td>

待更新的属性（传需要修改的字段即可）

</td></tr>
</tbody></table>

## Returns

Promise&lt;[IPNL\_PrimitiveDimension](./IPNL_PrimitiveDimension.md) \| undefined&gt;

修改后的图元对象，图元不存在或执行失败返回 `undefined`

## Remarks

部分更新语义：仅覆盖传入的字段，未传入字段保持原值；图层同样只接受辅助绘图层

`dimensionType` 与 `coordinateSet` 结构强耦合（四类标注的坐标集字段完全不同），更换标注类型时须同时传入新类型的坐标集；单独更换 `dimensionType` 会失败 ADD since EDA v4.1.124
