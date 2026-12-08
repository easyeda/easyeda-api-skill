# IPNL\_ImageModifyParameters interface

图片图元修改参数

## Signature

```typescript
interface IPNL_ImageModifyParameters extends IPNL_PrimitiveCommonParameters
```
**Extends:** [IPNL\_PrimitiveCommonParameters](./IPNL_PrimitiveCommonParameters.md)

## Remarks

部分更新语义：仅覆盖传入的字段，未传入字段保持原值；`rotation` 绕底座中心逆时针旋转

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

[height?](./IPNL_ImageModifyParameters.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 未旋转底座高度（px）

</td></tr>
<tr><td>

[source?](./IPNL_ImageModifyParameters.md)

</td><td>

</td><td>

File \| Blob \| string

</td><td>

_(Optional)_ 图片来源：`File` / `Blob` 对象（实现层读取为 data URL 后传输）或 data URL 字符串（png / gif / jpeg / webp）；传入时替换图片内容

</td></tr>
<tr><td>

[width?](./IPNL_ImageModifyParameters.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 未旋转底座宽度（px）

</td></tr>
<tr><td>

[x?](./IPNL_ImageModifyParameters.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 未旋转底座左上角 X 坐标

</td></tr>
<tr><td>

[y?](./IPNL_ImageModifyParameters.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 未旋转底座左上角 Y 坐标（笛卡尔向上为正）

</td></tr>
</tbody></table>

---

## Property Details

### height

# IPNL\_ImageModifyParameters.height property

未旋转底座高度（px）

## Signature

```typescript
height?: number;
```

### source

# IPNL\_ImageModifyParameters.source property

图片来源：`File` / `Blob` 对象（实现层读取为 data URL 后传输）或 data URL 字符串（png / gif / jpeg / webp）；传入时替换图片内容

## Signature

```typescript
source?: File | Blob | string;
```

### width

# IPNL\_ImageModifyParameters.width property

未旋转底座宽度（px）

## Signature

```typescript
width?: number;
```

### x

# IPNL\_ImageModifyParameters.x property

未旋转底座左上角 X 坐标

## Signature

```typescript
x?: number;
```

### y

# IPNL\_ImageModifyParameters.y property

未旋转底座左上角 Y 坐标（笛卡尔向上为正）

## Signature

```typescript
y?: number;
```
