# IPCB\_PrimitiveDimensionModifyOptions interface

尺寸标注修改参数

## Signature

```typescript
interface IPCB_PrimitiveDimensionModifyOptions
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

[coordinateSet?](./IPCB_PrimitiveDimensionModifyOptions.md)

</td><td>

</td><td>

[TPCB\_PrimitiveDimensionCoordinateSet](../types/TPCB_PrimitiveDimensionCoordinateSet.md)

</td><td>

_(Optional)_ 坐标集，坐标定义见 [TPCB\_PrimitiveDimensionCoordinateSet](../types/TPCB_PrimitiveDimensionCoordinateSet.md)

</td></tr>
<tr><td>

[dimensionType?](./IPCB_PrimitiveDimensionModifyOptions.md)

</td><td>

</td><td>

[EPCB\_PrimitiveDimensionType](../enums/EPCB_PrimitiveDimensionType.md)

</td><td>

_(Optional)_ 尺寸标注类型

</td></tr>
<tr><td>

[layer?](./IPCB_PrimitiveDimensionModifyOptions.md)

</td><td>

</td><td>

[TPCB\_LayersOfDimension](../types/TPCB_LayersOfDimension.md)

</td><td>

_(Optional)_ 层

</td></tr>
<tr><td>

[lineWidth?](./IPCB_PrimitiveDimensionModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 线宽

</td></tr>
<tr><td>

[precision?](./IPCB_PrimitiveDimensionModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 精度

</td></tr>
<tr><td>

[primitiveLock?](./IPCB_PrimitiveDimensionModifyOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否锁定

</td></tr>
<tr><td>

[unit?](./IPCB_PrimitiveDimensionModifyOptions.md)

</td><td>

</td><td>

[ESYS\_Unit.MILLIMETER](../enums/ESYS_Unit.md) \| [ESYS\_Unit.CENTIMETER](../enums/ESYS_Unit.md) \| [ESYS\_Unit.INCH](../enums/ESYS_Unit.md) \| [ESYS\_Unit.MIL](../enums/ESYS_Unit.md)

</td><td>

_(Optional)_ 单位

</td></tr>
</tbody></table>

---

## Property Details

### coordinateset

# IPCB\_PrimitiveDimensionModifyOptions.coordinateSet property

坐标集，坐标定义见 [TPCB\_PrimitiveDimensionCoordinateSet](../types/TPCB_PrimitiveDimensionCoordinateSet.md)

## Signature

```typescript
coordinateSet?: TPCB_PrimitiveDimensionCoordinateSet;
```

### dimensiontype

# IPCB\_PrimitiveDimensionModifyOptions.dimensionType property

尺寸标注类型

## Signature

```typescript
dimensionType?: EPCB_PrimitiveDimensionType;
```

### layer

# IPCB\_PrimitiveDimensionModifyOptions.layer property

层

## Signature

```typescript
layer?: TPCB_LayersOfDimension;
```

### linewidth

# IPCB\_PrimitiveDimensionModifyOptions.lineWidth property

线宽

## Signature

```typescript
lineWidth?: number;
```

### precision

# IPCB\_PrimitiveDimensionModifyOptions.precision property

精度

## Signature

```typescript
precision?: number;
```

### primitivelock

# IPCB\_PrimitiveDimensionModifyOptions.primitiveLock property

是否锁定

## Signature

```typescript
primitiveLock?: boolean;
```

### unit

# IPCB\_PrimitiveDimensionModifyOptions.unit property

单位

## Signature

```typescript
unit?: ESYS_Unit.MILLIMETER | ESYS_Unit.CENTIMETER | ESYS_Unit.INCH | ESYS_Unit.MIL;
```
