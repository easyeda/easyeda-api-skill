# IPCB\_PrimitivePadModifyOptions interface

焊盘图元修改参数

## Signature

```typescript
interface IPCB_PrimitivePadModifyOptions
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

[heatWelding?](./IPCB_PrimitivePadModifyOptions.md)

</td><td>

</td><td>

[IPCB\_PrimitivePadHeatWelding](./IPCB_PrimitivePadHeatWelding.md) \| null

</td><td>

_(Optional)_ 热焊优化参数

</td></tr>
<tr><td>

[hole?](./IPCB_PrimitivePadModifyOptions.md)

</td><td>

</td><td>

[TPCB\_PrimitivePadHole](../types/TPCB_PrimitivePadHole.md) \| null

</td><td>

_(Optional)_ 孔，`null` 表示无孔

</td></tr>
<tr><td>

[holeOffsetX?](./IPCB_PrimitivePadModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 孔偏移 X

</td></tr>
<tr><td>

[holeOffsetY?](./IPCB_PrimitivePadModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 孔偏移 Y

</td></tr>
<tr><td>

[holeRotation?](./IPCB_PrimitivePadModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 孔相对于焊盘的旋转角度

</td></tr>
<tr><td>

[layer?](./IPCB_PrimitivePadModifyOptions.md)

</td><td>

</td><td>

[TPCB\_LayersOfPad](../types/TPCB_LayersOfPad.md)

</td><td>

_(Optional)_ 层

</td></tr>
<tr><td>

[metallization?](./IPCB_PrimitivePadModifyOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否金属化孔壁

</td></tr>
<tr><td>

[net?](./IPCB_PrimitivePadModifyOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 网络名称

</td></tr>
<tr><td>

[pad?](./IPCB_PrimitivePadModifyOptions.md)

</td><td>

</td><td>

[TPCB\_PrimitivePadShape](../types/TPCB_PrimitivePadShape.md)

</td><td>

_(Optional)_ 焊盘外形

</td></tr>
<tr><td>

[padNumber?](./IPCB_PrimitivePadModifyOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 焊盘编号

</td></tr>
<tr><td>

[primitiveLock?](./IPCB_PrimitivePadModifyOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否锁定

</td></tr>
<tr><td>

[rotation?](./IPCB_PrimitivePadModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 旋转角度

</td></tr>
<tr><td>

[solderMaskAndPasteMaskExpansion?](./IPCB_PrimitivePadModifyOptions.md)

</td><td>

</td><td>

[IPCB\_PrimitiveSolderMaskAndPasteMaskExpansion](./IPCB_PrimitiveSolderMaskAndPasteMaskExpansion.md) \| null

</td><td>

_(Optional)_ 阻焊/助焊扩展，`null` 表示遵循规则

</td></tr>
<tr><td>

[specialPad?](./IPCB_PrimitivePadModifyOptions.md)

</td><td>

</td><td>

[TPCB\_PrimitiveSpecialPadShape](../types/TPCB_PrimitiveSpecialPadShape.md)

</td><td>

_(Optional)_ 特殊焊盘外形，当前暂未实现，请勿使用

</td></tr>
<tr><td>

[x?](./IPCB_PrimitivePadModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 位置 X

</td></tr>
<tr><td>

[y?](./IPCB_PrimitivePadModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 位置 Y

</td></tr>
</tbody></table>

---

## Property Details

### heatwelding

# IPCB\_PrimitivePadModifyOptions.heatWelding property

热焊优化参数

## Signature

```typescript
heatWelding?: IPCB_PrimitivePadHeatWelding | null;
```

### hole

# IPCB\_PrimitivePadModifyOptions.hole property

孔，`null` 表示无孔

## Signature

```typescript
hole?: TPCB_PrimitivePadHole | null;
```

### holeoffsetx

# IPCB\_PrimitivePadModifyOptions.holeOffsetX property

孔偏移 X

## Signature

```typescript
holeOffsetX?: number;
```

### holeoffsety

# IPCB\_PrimitivePadModifyOptions.holeOffsetY property

孔偏移 Y

## Signature

```typescript
holeOffsetY?: number;
```

### holerotation

# IPCB\_PrimitivePadModifyOptions.holeRotation property

孔相对于焊盘的旋转角度

## Signature

```typescript
holeRotation?: number;
```

### layer

# IPCB\_PrimitivePadModifyOptions.layer property

层

## Signature

```typescript
layer?: TPCB_LayersOfPad;
```

### metallization

# IPCB\_PrimitivePadModifyOptions.metallization property

是否金属化孔壁

## Signature

```typescript
metallization?: boolean;
```

### net

# IPCB\_PrimitivePadModifyOptions.net property

网络名称

## Signature

```typescript
net?: string;
```

### pad

# IPCB\_PrimitivePadModifyOptions.pad property

焊盘外形

## Signature

```typescript
pad?: TPCB_PrimitivePadShape;
```

### padnumber

# IPCB\_PrimitivePadModifyOptions.padNumber property

焊盘编号

## Signature

```typescript
padNumber?: string;
```

### primitivelock

# IPCB\_PrimitivePadModifyOptions.primitiveLock property

是否锁定

## Signature

```typescript
primitiveLock?: boolean;
```

### rotation

# IPCB\_PrimitivePadModifyOptions.rotation property

旋转角度

## Signature

```typescript
rotation?: number;
```

### soldermaskandpastemaskexpansion

# IPCB\_PrimitivePadModifyOptions.solderMaskAndPasteMaskExpansion property

阻焊/助焊扩展，`null` 表示遵循规则

## Signature

```typescript
solderMaskAndPasteMaskExpansion?: IPCB_PrimitiveSolderMaskAndPasteMaskExpansion | null;
```

### specialpad

# IPCB\_PrimitivePadModifyOptions.specialPad property

特殊焊盘外形，当前暂未实现，请勿使用

## Signature

```typescript
specialPad?: TPCB_PrimitiveSpecialPadShape;
```

### x

# IPCB\_PrimitivePadModifyOptions.x property

位置 X

## Signature

```typescript
x?: number;
```

### y

# IPCB\_PrimitivePadModifyOptions.y property

位置 Y

## Signature

```typescript
y?: number;
```
