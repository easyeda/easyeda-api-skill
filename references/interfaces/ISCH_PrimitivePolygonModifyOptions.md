# ISCH\_PrimitivePolygonModifyOptions interface

多边形图元修改参数

## Signature

```typescript
interface ISCH_PrimitivePolygonModifyOptions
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

[color?](./ISCH_PrimitivePolygonModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 颜色，`null` 表示默认

</td></tr>
<tr><td>

[fillColor?](./ISCH_PrimitivePolygonModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 填充颜色，`none` 表示无填充，`null` 表示默认

</td></tr>
<tr><td>

[line?](./ISCH_PrimitivePolygonModifyOptions.md)

</td><td>

</td><td>

Array&lt;number&gt;

</td><td>

_(Optional)_ 坐标组（画布单位 10mil），连续的一组 `[x1, y1, x2, y2, x3, y3]` 所描述的线

</td></tr>
<tr><td>

[lineType?](./ISCH_PrimitivePolygonModifyOptions.md)

</td><td>

</td><td>

[ESCH\_PrimitiveLineType](../enums/ESCH_PrimitiveLineType.md) \| null

</td><td>

_(Optional)_ 线型，`null` 表示默认

</td></tr>
<tr><td>

[lineWidth?](./ISCH_PrimitivePolygonModifyOptions.md)

</td><td>

</td><td>

number \| null

</td><td>

_(Optional)_ 线宽，范围 `1-10`<!-- -->，`null` 表示默认

</td></tr>
</tbody></table>

---

## Property Details

### color

# ISCH\_PrimitivePolygonModifyOptions.color property

颜色，`null` 表示默认

## Signature

```typescript
color?: string | null;
```

### fillcolor

# ISCH\_PrimitivePolygonModifyOptions.fillColor property

填充颜色，`none` 表示无填充，`null` 表示默认

## Signature

```typescript
fillColor?: string | null;
```

### line

# ISCH\_PrimitivePolygonModifyOptions.line property

坐标组（画布单位 10mil），连续的一组 `[x1, y1, x2, y2, x3, y3]` 所描述的线

## Signature

```typescript
line?: Array<number>;
```

### linetype

# ISCH\_PrimitivePolygonModifyOptions.lineType property

线型，`null` 表示默认

## Signature

```typescript
lineType?: ESCH_PrimitiveLineType | null;
```

### linewidth

# ISCH\_PrimitivePolygonModifyOptions.lineWidth property

线宽，范围 `1-10`<!-- -->，`null` 表示默认

## Signature

```typescript
lineWidth?: number | null;
```
