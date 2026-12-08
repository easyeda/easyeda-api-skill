# IPNL\_ArcModifyParameters interface

圆弧图元修改参数

## Signature

```typescript
interface IPNL_ArcModifyParameters extends IPNL_PrimitiveStyleParameters
```
**Extends:** [IPNL\_PrimitiveStyleParameters](./IPNL_PrimitiveStyleParameters.md)

## Remarks

部分更新语义：仅覆盖传入的字段；rotation 绕包围盒中心逆时针旋转（与 `angle` 叠加）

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

[angle?](./IPNL_ArcModifyParameters.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_

</td></tr>
<tr><td>

[arcType?](./IPNL_ArcModifyParameters.md)

</td><td>

</td><td>

[EPNL\_ArcType](../enums/EPNL_ArcType.md)

</td><td>

_(Optional)_

</td></tr>
<tr><td>

[endX?](./IPNL_ArcModifyParameters.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_

</td></tr>
<tr><td>

[endY?](./IPNL_ArcModifyParameters.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_

</td></tr>
<tr><td>

[large?](./IPNL_ArcModifyParameters.md)

</td><td>

</td><td>

[EPNL\_ArcLarge](../enums/EPNL_ArcLarge.md)

</td><td>

_(Optional)_

</td></tr>
<tr><td>

[radiusX?](./IPNL_ArcModifyParameters.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_

</td></tr>
<tr><td>

[radiusY?](./IPNL_ArcModifyParameters.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_

</td></tr>
<tr><td>

[startX?](./IPNL_ArcModifyParameters.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_

</td></tr>
<tr><td>

[startY?](./IPNL_ArcModifyParameters.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_

</td></tr>
<tr><td>

[sweep?](./IPNL_ArcModifyParameters.md)

</td><td>

</td><td>

[EPNL\_ArcSweep](../enums/EPNL_ArcSweep.md)

</td><td>

_(Optional)_

</td></tr>
</tbody></table>

---

## Property Details

### angle

# IPNL\_ArcModifyParameters.angle property

## Signature

```typescript
angle?: number;
```

### arctype

# IPNL\_ArcModifyParameters.arcType property

## Signature

```typescript
arcType?: EPNL_ArcType;
```

### endx

# IPNL\_ArcModifyParameters.endX property

## Signature

```typescript
endX?: number;
```

### endy

# IPNL\_ArcModifyParameters.endY property

## Signature

```typescript
endY?: number;
```

### large

# IPNL\_ArcModifyParameters.large property

## Signature

```typescript
large?: EPNL_ArcLarge;
```

### radiusx

# IPNL\_ArcModifyParameters.radiusX property

## Signature

```typescript
radiusX?: number;
```

### radiusy

# IPNL\_ArcModifyParameters.radiusY property

## Signature

```typescript
radiusY?: number;
```

### startx

# IPNL\_ArcModifyParameters.startX property

## Signature

```typescript
startX?: number;
```

### starty

# IPNL\_ArcModifyParameters.startY property

## Signature

```typescript
startY?: number;
```

### sweep

# IPNL\_ArcModifyParameters.sweep property

## Signature

```typescript
sweep?: EPNL_ArcSweep;
```
