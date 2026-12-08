# PNL\_PrimitiveImage class

面板 / 图片图元类

## Signature

```typescript
class PNL_PrimitiveImage implements IPNL_PrimitiveAPI
```
**Implements:** [IPNL\_PrimitiveAPI](../interfaces/IPNL_PrimitiveAPI.md)

## Remarks

图片图元的增删改查；坐标为画布坐标（px、Y 轴向上为正），`x` / `y` / `width` / `height` / `rotation` 统一为\*\*未旋转底座语义\*\*，与创建 / 修改入参同向；异形轮廓图片属后续扩展形状能力，首版仅支持矩形

图元 ID（`primitiveId`<!-- -->）为稳定标识，对应数据模型 `gId`<!-- -->，会话内不变、跨保存有效；编辑器展示编号（`id`<!-- -->，形如 `e` + 序号）由编译器重排下发、会变化，不作为图元标识。

## Methods

<table><thead><tr><th>

Method

</th><th>

Modifiers

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

[create(params)](./PNL_PrimitiveImage.md)

</td><td>

</td><td>

**_(BETA)_** 创建图片图元

</td></tr>
<tr><td>

[delete(primitiveIds)](./PNL_PrimitiveImage.md)

</td><td>

</td><td>

**_(BETA)_** 删除图片图元

</td></tr>
<tr><td>

[get(primitiveIds)](./PNL_PrimitiveImage.md)

</td><td>

</td><td>

**_(BETA)_** 获取图片图元（重载：单个 ID）

</td></tr>
<tr><td>

[get(primitiveIds)](./PNL_PrimitiveImage.md)

</td><td>

</td><td>

**_(BETA)_** 获取图片图元（重载：ID 数组）

</td></tr>
<tr><td>

[getAll(layer, primitiveLock)](./PNL_PrimitiveImage.md)

</td><td>

</td><td>

**_(BETA)_** 获取全部图片图元

</td></tr>
<tr><td>

[getAllPrimitiveId()](./PNL_PrimitiveImage.md)

</td><td>

</td><td>

**_(BETA)_** 获取全部图片图元的 ID

</td></tr>
<tr><td>

[modify(primitiveId, property)](./PNL_PrimitiveImage.md)

</td><td>

</td><td>

**_(BETA)_** 修改图片图元属性

</td></tr>
</tbody></table>

---

## Method Details

### create

# PNL\_PrimitiveImage.create() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

创建图片图元

## Signature

```typescript
function create(params: IPNL_ImageCreateParameters): Promise<IPNL_PrimitiveImage | undefined>;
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

[IPNL\_ImageCreateParameters](../interfaces/IPNL_ImageCreateParameters.md)

</td><td>

图片创建参数（`x`<!-- -->、`y`<!-- -->、`width`<!-- -->、`height` 与图片来源必填，见 [IPNL\_ImageCreateParameters](../interfaces/IPNL_ImageCreateParameters.md)<!-- -->）

</td></tr>
</tbody></table>

## Returns

Promise&lt;[IPNL\_PrimitiveImage](./IPNL_PrimitiveImage.md) \| undefined&gt;

创建的图片图元对象，创建失败抛出中文错误

## Remarks

异形轮廓图片属后续扩展形状能力，首版仅支持矩形 ADD since EDA v4.1.116

## Example

```javascript
// 1. 传 File / Blob 对象：取文件选择框中选中的图片
const file = document.querySelector('#fileInput').files[0];
const img1 = await eda.pnl_PrimitiveImage.create({
	x: 100,
	y: 100,
	width: 200,
	height: 120,
	source: file,
});

// 2. 传 data URL（png / gif / jpeg / webp），此处为 4x4 像素 PNG
const img2 = await eda.pnl_PrimitiveImage.create({
	x: 100,
	y: 100,
	width: 200,
	height: 120,
	source: 'data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAQAAAAECAIAAAAmkwkpAAAAEElEQVR4nGP4z8AARwzEcQCukw/x0F8jngAAAABJRU5ErkJggg==',
});
```

### delete

# PNL\_PrimitiveImage.delete() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

删除图片图元

## Signature

```typescript
function delete(primitiveIds: string | IPNL_PrimitiveImage | Array<string> | Array<IPNL_PrimitiveImage>): Promise<boolean>;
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

string \| [IPNL\_PrimitiveImage](./IPNL_PrimitiveImage.md) \| Array&lt;string&gt; \| Array&lt;[IPNL\_PrimitiveImage](./IPNL_PrimitiveImage.md)<!-- -->&gt;

</td><td>

图元 ID、图元对象或它们的数组

</td></tr>
</tbody></table>

## Returns

Promise&lt;boolean&gt;

删除是否成功，任一图元不存在或执行失败返回 `false`

## Remarks

ADD since EDA v4.1.116

### get

# PNL\_PrimitiveImage.get() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

获取图片图元（重载：单个 ID）

## Signature

```typescript
function get(primitiveIds: string): Promise<IPNL_PrimitiveImage | undefined>;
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

Promise&lt;[IPNL\_PrimitiveImage](./IPNL_PrimitiveImage.md) \| undefined&gt;

图元对象，不存在或执行失败返回 `undefined`

## Remarks

ADD since EDA v4.1.116

### get_1

# PNL\_PrimitiveImage.get() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

获取图片图元（重载：ID 数组）

## Signature

```typescript
function get(primitiveIds: Array<string>): Promise<Array<IPNL_PrimitiveImage>>;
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

Promise&lt;Array&lt;[IPNL\_PrimitiveImage](./IPNL_PrimitiveImage.md)<!-- -->&gt;&gt;

图元对象数组，任一图元不存在或执行失败返回空数组

## Remarks

ADD since EDA v4.1.116

### getall

# PNL\_PrimitiveImage.getAll() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

获取全部图片图元

## Signature

```typescript
function getAll(layer?: EPNL_LayerId, primitiveLock?: boolean): Promise<Array<IPNL_PrimitiveImage>>;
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

Promise&lt;Array&lt;[IPNL\_PrimitiveImage](./IPNL_PrimitiveImage.md)<!-- -->&gt;&gt;

图元对象数组，无图元或执行失败返回空数组

## Remarks

ADD since EDA v4.1.116

### getallprimitiveid

# PNL\_PrimitiveImage.getAllPrimitiveId() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

获取全部图片图元的 ID

## Signature

```typescript
function getAllPrimitiveId(): Promise<Array<string>>;
```

## Returns

Promise&lt;Array&lt;string&gt;&gt;

全部图片图元 ID 数组，无图元或执行失败返回空数组

## Remarks

ADD since EDA v4.1.116

### modify

# PNL\_PrimitiveImage.modify() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

修改图片图元属性

## Signature

```typescript
function modify(
	primitiveId: string | IPNL_PrimitiveImage,
	property: IPNL_ImageModifyParameters,
): Promise<IPNL_PrimitiveImage | undefined>;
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

string \| [IPNL\_PrimitiveImage](./IPNL_PrimitiveImage.md)

</td><td>

图元 ID 或图元对象

</td></tr>
<tr><td>

property

</td><td>

[IPNL\_ImageModifyParameters](../interfaces/IPNL_ImageModifyParameters.md)

</td><td>

待更新的属性（传需要修改的字段即可）

</td></tr>
</tbody></table>

## Returns

Promise&lt;[IPNL\_PrimitiveImage](./IPNL_PrimitiveImage.md) \| undefined&gt;

修改后的图元对象，图元不存在或执行失败返回 `undefined`

## Remarks

部分更新语义：仅覆盖传入的字段，未传入字段保持原值；`rotation` 绕底座中心逆时针旋转 ADD since EDA v4.1.116
