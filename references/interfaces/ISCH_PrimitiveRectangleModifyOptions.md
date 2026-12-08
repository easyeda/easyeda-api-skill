# ISCH\_PrimitiveRectangleModifyOptions interface

矩形图元修改参数

## Signature

```typescript
interface ISCH_PrimitiveRectangleModifyOptions
```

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

[bindSchematicPageUuid?](./ISCH_PrimitiveRectangleModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 绑定的原理图图页 UUID，`null` 表示解除绑定

</td></tr>
<tr><td>

[color?](./ISCH_PrimitiveRectangleModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 边框颜色，`null` 表示默认

</td></tr>
<tr><td>

[cornerRadius?](./ISCH_PrimitiveRectangleModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 圆角半径（画布单位 10mil）

</td></tr>
<tr><td>

[fillColor?](./ISCH_PrimitiveRectangleModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 填充颜色，`none` 表示无填充，`null` 表示默认

</td></tr>
<tr><td>

[fillStyle?](./ISCH_PrimitiveRectangleModifyOptions.md)

</td><td>

</td><td>

[ESCH\_PrimitiveFillStyle](../enums/ESCH_PrimitiveFillStyle.md) \| null

</td><td>

_(Optional)_ 填充样式，`null` 表示默认

</td></tr>
<tr><td>

[height?](./ISCH_PrimitiveRectangleModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 高（画布单位 10mil）

</td></tr>
<tr><td>

[lineType?](./ISCH_PrimitiveRectangleModifyOptions.md)

</td><td>

</td><td>

[ESCH\_PrimitiveLineType](../enums/ESCH_PrimitiveLineType.md) \| null

</td><td>

_(Optional)_ 线型，`null` 表示默认

</td></tr>
<tr><td>

[lineWidth?](./ISCH_PrimitiveRectangleModifyOptions.md)

</td><td>

</td><td>

number \| null

</td><td>

_(Optional)_ 线宽，范围 `1-10`<!-- -->，`null` 表示默认

</td></tr>
<tr><td>

[rotation?](./ISCH_PrimitiveRectangleModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 旋转角度，绕左上点旋转，可选 `0` `90` `180` `270`

</td></tr>
<tr><td>

[topLeftX?](./ISCH_PrimitiveRectangleModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 左上点 X 坐标（画布单位 10mil）

</td></tr>
<tr><td>

[topLeftY?](./ISCH_PrimitiveRectangleModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 左上点 Y 坐标（画布单位 10mil）

</td></tr>
<tr><td>

[width?](./ISCH_PrimitiveRectangleModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 宽（画布单位 10mil）

</td></tr>
</tbody></table>

---

## Property Details

### bindschematicpageuuid

# ISCH\_PrimitiveRectangleModifyOptions.bindSchematicPageUuid property

绑定的原理图图页 UUID，`null` 表示解除绑定

## Signature

```typescript
bindSchematicPageUuid?: string | null;
```

### color

# ISCH\_PrimitiveRectangleModifyOptions.color property

边框颜色，`null` 表示默认

## Signature

```typescript
color?: string | null;
```

### cornerradius

# ISCH\_PrimitiveRectangleModifyOptions.cornerRadius property

圆角半径（画布单位 10mil）

## Signature

```typescript
cornerRadius?: number;
```

### fillcolor

# ISCH\_PrimitiveRectangleModifyOptions.fillColor property

填充颜色，`none` 表示无填充，`null` 表示默认

## Signature

```typescript
fillColor?: string | null;
```

### fillstyle

# ISCH\_PrimitiveRectangleModifyOptions.fillStyle property

填充样式，`null` 表示默认

## Signature

```typescript
fillStyle?: ESCH_PrimitiveFillStyle | null;
```

### height

# ISCH\_PrimitiveRectangleModifyOptions.height property

高（画布单位 10mil）

## Signature

```typescript
height?: number;
```

### linetype

# ISCH\_PrimitiveRectangleModifyOptions.lineType property

线型，`null` 表示默认

## Signature

```typescript
lineType?: ESCH_PrimitiveLineType | null;
```

### linewidth

# ISCH\_PrimitiveRectangleModifyOptions.lineWidth property

线宽，范围 `1-10`<!-- -->，`null` 表示默认

## Signature

```typescript
lineWidth?: number | null;
```

### rotation

# ISCH\_PrimitiveRectangleModifyOptions.rotation property

旋转角度，绕左上点旋转，可选 `0` `90` `180` `270`

## Signature

```typescript
rotation?: number;
```

### topleftx

# ISCH\_PrimitiveRectangleModifyOptions.topLeftX property

左上点 X 坐标（画布单位 10mil）

## Signature

```typescript
topLeftX?: number;
```

### toplefty

# ISCH\_PrimitiveRectangleModifyOptions.topLeftY property

左上点 Y 坐标（画布单位 10mil）

## Signature

```typescript
topLeftY?: number;
```

### width

# ISCH\_PrimitiveRectangleModifyOptions.width property

宽（画布单位 10mil）

## Signature

```typescript
width?: number;
```
