# IPCB\_PrimitiveComponent3DModelBBox interface

器件 3D 模型 BBox

## Signature

```typescript
interface IPCB_PrimitiveComponent3DModelBBox
```

## Remarks

坐标说明（六个值均在 PCB 数据坐标系下，单位 `mil`<!-- -->）：

1. X/Y：与器件位置坐标（[IPCB\_PrimitiveComponent.getState\_X()](../classes/IPCB_PrimitiveComponent.md)<!-- -->、[IPCB\_PrimitiveComponent.getState\_Y()](../classes/IPCB_PrimitiveComponent.md)<!-- -->）同一坐标系，即笛卡尔坐标、右上为正，可直接与画布上的器件坐标叠合；换算为前端画布坐标请使用 `eda.pcb_Document.convertDataOriginToCanvasOrigin` 2. Z：垂直板面，向上为正，`0` 为顶层板面，整块板体在负 Z 一侧 3. 顶层器件：模型底面在 `0`<!-- -->，占据 Z ≥ 0 4. 底层器件：模型绕 Y 轴翻转 180 度后占据 Z ≤ 0，翻转面仍为 `0`<!-- -->，未扣除板厚；按真实板底面排列器件时，需自行将底层的 Z 减去板厚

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

[maxX](./IPCB_PrimitiveComponent3DModelBBox.md)

</td><td>

</td><td>

number

</td><td>

最大 X 坐标

</td></tr>
<tr><td>

[maxY](./IPCB_PrimitiveComponent3DModelBBox.md)

</td><td>

</td><td>

number

</td><td>

最大 Y 坐标

</td></tr>
<tr><td>

[maxZ](./IPCB_PrimitiveComponent3DModelBBox.md)

</td><td>

</td><td>

number

</td><td>

最大 Z 坐标

</td></tr>
<tr><td>

[minX](./IPCB_PrimitiveComponent3DModelBBox.md)

</td><td>

</td><td>

number

</td><td>

最小 X 坐标

</td></tr>
<tr><td>

[minY](./IPCB_PrimitiveComponent3DModelBBox.md)

</td><td>

</td><td>

number

</td><td>

最小 Y 坐标

</td></tr>
<tr><td>

[minZ](./IPCB_PrimitiveComponent3DModelBBox.md)

</td><td>

</td><td>

number

</td><td>

最小 Z 坐标

</td></tr>
<tr><td>

[model3D](./IPCB_PrimitiveComponent3DModelBBox.md)

</td><td>

</td><td>

\{ libraryUuid: string; uuid: string; name: string \}

</td><td>

器件绑定的 3D 模型，与 [IPCB\_PrimitiveComponent.getState\_Model3D()](../classes/IPCB_PrimitiveComponent.md) 同构

</td></tr>
<tr><td>

[primitiveId](./IPCB_PrimitiveComponent3DModelBBox.md)

</td><td>

</td><td>

string

</td><td>

器件图元 ID

</td></tr>
</tbody></table>

---

## Property Details

### maxx

# IPCB\_PrimitiveComponent3DModelBBox.maxX property

最大 X 坐标

## Signature

```typescript
maxX: number;
```

### maxy

# IPCB\_PrimitiveComponent3DModelBBox.maxY property

最大 Y 坐标

## Signature

```typescript
maxY: number;
```

### maxz

# IPCB\_PrimitiveComponent3DModelBBox.maxZ property

最大 Z 坐标

## Signature

```typescript
maxZ: number;
```

### minx

# IPCB\_PrimitiveComponent3DModelBBox.minX property

最小 X 坐标

## Signature

```typescript
minX: number;
```

### miny

# IPCB\_PrimitiveComponent3DModelBBox.minY property

最小 Y 坐标

## Signature

```typescript
minY: number;
```

### minz

# IPCB\_PrimitiveComponent3DModelBBox.minZ property

最小 Z 坐标

## Signature

```typescript
minZ: number;
```

### model3d

# IPCB\_PrimitiveComponent3DModelBBox.model3D property

器件绑定的 3D 模型，与 [IPCB\_PrimitiveComponent.getState\_Model3D()](../classes/IPCB_PrimitiveComponent.md) 同构

## Signature

```typescript
model3D: {
	libraryUuid: string;
	uuid: string;
	name: string;
}
```

## Remarks

模型 UUID 只在所属库内唯一，单看 `uuid` 无法定位模型，必须与 `libraryUuid` 组合使用

### primitiveid

# IPCB\_PrimitiveComponent3DModelBBox.primitiveId property

器件图元 ID

## Signature

```typescript
primitiveId: string;
```
