# ISCH\_PrimitiveCircleModifyOptions interface

圆图元修改参数

## Signature

```typescript
interface ISCH_PrimitiveCircleModifyOptions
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

[centerX?](./ISCH_PrimitiveCircleModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 圆心 X 坐标（画布单位 10mil）

</td></tr>
<tr><td>

[centerY?](./ISCH_PrimitiveCircleModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 圆心 Y 坐标（画布单位 10mil）

</td></tr>
<tr><td>

[color?](./ISCH_PrimitiveCircleModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 颜色，`null` 表示默认

</td></tr>
<tr><td>

[fillColor?](./ISCH_PrimitiveCircleModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 填充颜色，`none` 表示无填充，`null` 表示默认

</td></tr>
<tr><td>

[fillStyle?](./ISCH_PrimitiveCircleModifyOptions.md)

</td><td>

</td><td>

[ESCH\_PrimitiveFillStyle](../enums/ESCH_PrimitiveFillStyle.md) \| null

</td><td>

_(Optional)_ 填充样式，`null` 表示默认

</td></tr>
<tr><td>

[lineType?](./ISCH_PrimitiveCircleModifyOptions.md)

</td><td>

</td><td>

[ESCH\_PrimitiveLineType](../enums/ESCH_PrimitiveLineType.md) \| null

</td><td>

_(Optional)_ 线型，`null` 表示默认

</td></tr>
<tr><td>

[lineWidth?](./ISCH_PrimitiveCircleModifyOptions.md)

</td><td>

</td><td>

number \| null

</td><td>

_(Optional)_ 线宽，范围 `1-10`<!-- -->，`null` 表示默认

</td></tr>
<tr><td>

[radius?](./ISCH_PrimitiveCircleModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 半径（画布单位 10mil）

</td></tr>
</tbody></table>

---

## Property Details

### centerx

# ISCH\_PrimitiveCircleModifyOptions.centerX property

圆心 X 坐标（画布单位 10mil）

## Signature

```typescript
centerX?: number;
```

### centery

# ISCH\_PrimitiveCircleModifyOptions.centerY property

圆心 Y 坐标（画布单位 10mil）

## Signature

```typescript
centerY?: number;
```

### color

# ISCH\_PrimitiveCircleModifyOptions.color property

颜色，`null` 表示默认

## Signature

```typescript
color?: string | null;
```

### fillcolor

# ISCH\_PrimitiveCircleModifyOptions.fillColor property

填充颜色，`none` 表示无填充，`null` 表示默认

## Signature

```typescript
fillColor?: string | null;
```

### fillstyle

# ISCH\_PrimitiveCircleModifyOptions.fillStyle property

填充样式，`null` 表示默认

## Signature

```typescript
fillStyle?: ESCH_PrimitiveFillStyle | null;
```

### linetype

# ISCH\_PrimitiveCircleModifyOptions.lineType property

线型，`null` 表示默认

## Signature

```typescript
lineType?: ESCH_PrimitiveLineType | null;
```

### linewidth

# ISCH\_PrimitiveCircleModifyOptions.lineWidth property

线宽，范围 `1-10`<!-- -->，`null` 表示默认

## Signature

```typescript
lineWidth?: number | null;
```

### radius

# ISCH\_PrimitiveCircleModifyOptions.radius property

半径（画布单位 10mil）

## Signature

```typescript
radius?: number;
```
