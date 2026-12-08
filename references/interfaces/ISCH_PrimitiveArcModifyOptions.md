# ISCH\_PrimitiveArcModifyOptions interface

圆弧图元修改参数

## Signature

```typescript
interface ISCH_PrimitiveArcModifyOptions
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

[color?](./ISCH_PrimitiveArcModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 颜色，`null` 表示默认

</td></tr>
<tr><td>

[endX?](./ISCH_PrimitiveArcModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 终止点 X 坐标（画布单位 10mil）

</td></tr>
<tr><td>

[endY?](./ISCH_PrimitiveArcModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 终止点 Y 坐标（画布单位 10mil）

</td></tr>
<tr><td>

[fillColor?](./ISCH_PrimitiveArcModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 填充颜色，`none` 表示无填充，`null` 表示默认

</td></tr>
<tr><td>

[lineType?](./ISCH_PrimitiveArcModifyOptions.md)

</td><td>

</td><td>

[ESCH\_PrimitiveLineType](../enums/ESCH_PrimitiveLineType.md) \| null

</td><td>

_(Optional)_ 线型，`null` 表示默认

</td></tr>
<tr><td>

[lineWidth?](./ISCH_PrimitiveArcModifyOptions.md)

</td><td>

</td><td>

number \| null

</td><td>

_(Optional)_ 线宽，范围 `1-10`<!-- -->，`null` 表示默认

</td></tr>
<tr><td>

[referenceX?](./ISCH_PrimitiveArcModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 参考点 X 坐标（画布单位 10mil），参考点位置决定圆弧的弯曲程度

</td></tr>
<tr><td>

[referenceY?](./ISCH_PrimitiveArcModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 参考点 Y 坐标（画布单位 10mil），参考点位置决定圆弧的开口方向

</td></tr>
<tr><td>

[startX?](./ISCH_PrimitiveArcModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 起始点 X 坐标（画布单位 10mil）

</td></tr>
<tr><td>

[startY?](./ISCH_PrimitiveArcModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 起始点 Y 坐标（画布单位 10mil）

</td></tr>
</tbody></table>

---

## Property Details

### color

# ISCH\_PrimitiveArcModifyOptions.color property

颜色，`null` 表示默认

## Signature

```typescript
color?: string | null;
```

### endx

# ISCH\_PrimitiveArcModifyOptions.endX property

终止点 X 坐标（画布单位 10mil）

## Signature

```typescript
endX?: number;
```

### endy

# ISCH\_PrimitiveArcModifyOptions.endY property

终止点 Y 坐标（画布单位 10mil）

## Signature

```typescript
endY?: number;
```

### fillcolor

# ISCH\_PrimitiveArcModifyOptions.fillColor property

填充颜色，`none` 表示无填充，`null` 表示默认

## Signature

```typescript
fillColor?: string | null;
```

### linetype

# ISCH\_PrimitiveArcModifyOptions.lineType property

线型，`null` 表示默认

## Signature

```typescript
lineType?: ESCH_PrimitiveLineType | null;
```

### linewidth

# ISCH\_PrimitiveArcModifyOptions.lineWidth property

线宽，范围 `1-10`<!-- -->，`null` 表示默认

## Signature

```typescript
lineWidth?: number | null;
```

### referencex

# ISCH\_PrimitiveArcModifyOptions.referenceX property

参考点 X 坐标（画布单位 10mil），参考点位置决定圆弧的弯曲程度

## Signature

```typescript
referenceX?: number;
```

### referencey

# ISCH\_PrimitiveArcModifyOptions.referenceY property

参考点 Y 坐标（画布单位 10mil），参考点位置决定圆弧的开口方向

## Signature

```typescript
referenceY?: number;
```

### startx

# ISCH\_PrimitiveArcModifyOptions.startX property

起始点 X 坐标（画布单位 10mil）

## Signature

```typescript
startX?: number;
```

### starty

# ISCH\_PrimitiveArcModifyOptions.startY property

起始点 Y 坐标（画布单位 10mil）

## Signature

```typescript
startY?: number;
```
