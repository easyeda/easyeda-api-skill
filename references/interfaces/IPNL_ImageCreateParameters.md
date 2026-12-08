# IPNL\_ImageCreateParameters interface

图片图元创建参数

## Signature

```typescript
interface IPNL_ImageCreateParameters extends IPNL_PrimitiveCommonParameters
```
**Extends:** [IPNL\_PrimitiveCommonParameters](./IPNL_PrimitiveCommonParameters.md)

## Remarks

坐标为\*\*笛卡尔坐标系（Y 轴向上为正）\*\*，`x` / `y` / `width` / `height` / `rotation` 统一为\*\*未旋转底座语义\*\*：`x` / `y` 为未旋转底座左上角坐标、`width` / `height` 为未旋转底座尺寸、`rotation` 绕底座中心逆时针旋转——读写同向，旋转后可见包围盒可由四字段 + `rotation` 推得；图片无描边 / 填充属性，公共参数仅继承 `layer` / `rotation` / `primitiveLock`

坐标和长度的单位都是像素（px）

`source` 为图片来源（`File` / `Blob` 对象或 data URL 字符串，支持 png / gif / jpeg / webp），必填；SDK 实现层将 `File` / `Blob` 读取为 data URL 后经 RPC 写入画布，不会原样传对象

## Properties

<table><thead><tr><th>

Property

</th><th>

Modifiers

</th><th>

Type

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

[height](./IPNL_ImageCreateParameters.md)

</td><td>

</td><td>

number

</td><td>

未旋转底座高度（px）

</td></tr>
<tr><td>

[source](./IPNL_ImageCreateParameters.md)

</td><td>

</td><td>

File \| Blob \| string

</td><td>

图片来源：`File` / `Blob` 对象（实现层读取为 data URL 后传输）或 data URL 字符串（png / gif / jpeg / webp）

</td></tr>
<tr><td>

[width](./IPNL_ImageCreateParameters.md)

</td><td>

</td><td>

number

</td><td>

未旋转底座宽度（px）

</td></tr>
<tr><td>

[x](./IPNL_ImageCreateParameters.md)

</td><td>

</td><td>

number

</td><td>

未旋转底座左上角 X 坐标

</td></tr>
<tr><td>

[y](./IPNL_ImageCreateParameters.md)

</td><td>

</td><td>

number

</td><td>

未旋转底座左上角 Y 坐标（笛卡尔向上为正）

</td></tr>
</tbody></table>

---

## Property Details

### height

# IPNL\_ImageCreateParameters.height property

未旋转底座高度（px）

## Signature

```typescript
height: number;
```

### source

# IPNL\_ImageCreateParameters.source property

图片来源：`File` / `Blob` 对象（实现层读取为 data URL 后传输）或 data URL 字符串（png / gif / jpeg / webp）

## Signature

```typescript
source: File | Blob | string;
```

### width

# IPNL\_ImageCreateParameters.width property

未旋转底座宽度（px）

## Signature

```typescript
width: number;
```

### x

# IPNL\_ImageCreateParameters.x property

未旋转底座左上角 X 坐标

## Signature

```typescript
x: number;
```

### y

# IPNL\_ImageCreateParameters.y property

未旋转底座左上角 Y 坐标（笛卡尔向上为正）

## Signature

```typescript
y: number;
```
