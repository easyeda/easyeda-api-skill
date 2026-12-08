# IPNL\_EllipseCreateParameters interface

椭圆图元创建参数

## Signature

```typescript
interface IPNL_EllipseCreateParameters extends IPNL_PrimitiveStyleParameters
```
**Extends:** [IPNL\_PrimitiveStyleParameters](./IPNL_PrimitiveStyleParameters.md)

## Remarks

坐标为笛卡尔坐标系（Y 轴向上为正），单位与画布一致（px）

`centerX` / `centerY` 为椭圆心坐标，`radiusX` / `radiusY` 为长短半径，与参考点无关；两者相等即为正圆

`rotation` 绕椭圆心逆时针旋转（度），旋转时椭圆心保持不动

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

[centerX](./IPNL_EllipseCreateParameters.md)

</td><td>

</td><td>

number

</td><td>

椭圆心 X 坐标

</td></tr>
<tr><td>

[centerY](./IPNL_EllipseCreateParameters.md)

</td><td>

</td><td>

number

</td><td>

椭圆心 Y 坐标（笛卡尔向上为正）

</td></tr>
<tr><td>

[radiusX](./IPNL_EllipseCreateParameters.md)

</td><td>

</td><td>

number

</td><td>

X 轴半径（px）

</td></tr>
<tr><td>

[radiusY](./IPNL_EllipseCreateParameters.md)

</td><td>

</td><td>

number

</td><td>

Y 轴半径（px），与 radiusX 相等即为正圆

</td></tr>
</tbody></table>

---

## Property Details

### centerx

# IPNL\_EllipseCreateParameters.centerX property

椭圆心 X 坐标

## Signature

```typescript
centerX: number;
```

### centery

# IPNL\_EllipseCreateParameters.centerY property

椭圆心 Y 坐标（笛卡尔向上为正）

## Signature

```typescript
centerY: number;
```

### radiusx

# IPNL\_EllipseCreateParameters.radiusX property

X 轴半径（px）

## Signature

```typescript
radiusX: number;
```

### radiusy

# IPNL\_EllipseCreateParameters.radiusY property

Y 轴半径（px），与 radiusX 相等即为正圆

## Signature

```typescript
radiusY: number;
```
