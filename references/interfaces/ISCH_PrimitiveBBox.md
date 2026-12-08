# ISCH\_PrimitiveBBox interface

图元包围盒

## Signature

```typescript
interface ISCH_PrimitiveBBox
```

## Remarks

坐标系为笛卡尔坐标系（右上角为 XY 正方向），坐标单位为 \*\*0.01inch\*\*（即 10mil，与原理图图元坐标一致）

与图页的 [ISCH\_DocumentBBox](./ISCH_DocumentBBox.md) 结构相同但语义不同（后者描述整个图页的包围盒），两者不可混用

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

[maxX](./ISCH_PrimitiveBBox.md)

</td><td>

</td><td>

number

</td><td>

右边界 X 坐标

</td></tr>
<tr><td>

[maxY](./ISCH_PrimitiveBBox.md)

</td><td>

</td><td>

number

</td><td>

上边界 Y 坐标

</td></tr>
<tr><td>

[minX](./ISCH_PrimitiveBBox.md)

</td><td>

</td><td>

number

</td><td>

左边界 X 坐标

</td></tr>
<tr><td>

[minY](./ISCH_PrimitiveBBox.md)

</td><td>

</td><td>

number

</td><td>

下边界 Y 坐标

</td></tr>
</tbody></table>

---

## Property Details

### maxx

# ISCH\_PrimitiveBBox.maxX property

右边界 X 坐标

## Signature

```typescript
maxX: number;
```

### maxy

# ISCH\_PrimitiveBBox.maxY property

上边界 Y 坐标

## Signature

```typescript
maxY: number;
```

### minx

# ISCH\_PrimitiveBBox.minX property

左边界 X 坐标

## Signature

```typescript
minX: number;
```

### miny

# ISCH\_PrimitiveBBox.minY property

下边界 Y 坐标

## Signature

```typescript
minY: number;
```
