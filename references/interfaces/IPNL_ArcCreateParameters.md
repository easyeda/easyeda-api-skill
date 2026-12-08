# IPNL\_ArcCreateParameters interface

圆弧图元创建参数

## Signature

```typescript
interface IPNL_ArcCreateParameters extends IPNL_PrimitiveStyleParameters
```
**Extends:** [IPNL\_PrimitiveStyleParameters](./IPNL_PrimitiveStyleParameters.md)

## Remarks

本地声明而非外部 import：.d.ts 聚合产物无法解析外部模块类型（bundleDts 语义错误）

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

[angle?](./IPNL_ArcCreateParameters.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 椭圆弧的 x 轴旋转角（度），对应 SVG 椭圆弧的 x-axis-rotation；注意不是圆心角 / 弧角，不传为 0

</td></tr>
<tr><td>

[arcType?](./IPNL_ArcCreateParameters.md)

</td><td>

</td><td>

[EPNL\_ArcType](../enums/EPNL_ArcType.md)

</td><td>

_(Optional)_ 绘制方式，不传按两点式处理（[EPNL\_ArcType.TWO\_POINT](../enums/EPNL_ArcType.md)<!-- -->）；圆心式仅影响编辑器控制点语义，不影响几何字段

</td></tr>
<tr><td>

[endX](./IPNL_ArcCreateParameters.md)

</td><td>

</td><td>

number

</td><td>

终点 X 坐标

</td></tr>
<tr><td>

[endY](./IPNL_ArcCreateParameters.md)

</td><td>

</td><td>

number

</td><td>

终点 Y 坐标（笛卡尔向上为正）

</td></tr>
<tr><td>

[large?](./IPNL_ArcCreateParameters.md)

</td><td>

</td><td>

[EPNL\_ArcLarge](../enums/EPNL_ArcLarge.md)

</td><td>

_(Optional)_ 优弧 / 劣弧，不传为优弧（[EPNL\_ArcLarge.LARGE](../enums/EPNL_ArcLarge.md)<!-- -->）

</td></tr>
<tr><td>

[radiusX](./IPNL_ArcCreateParameters.md)

</td><td>

</td><td>

number

</td><td>

X 轴半径（px）

</td></tr>
<tr><td>

[radiusY](./IPNL_ArcCreateParameters.md)

</td><td>

</td><td>

number

</td><td>

Y 轴半径（px）

</td></tr>
<tr><td>

[startX](./IPNL_ArcCreateParameters.md)

</td><td>

</td><td>

number

</td><td>

起点 X 坐标

</td></tr>
<tr><td>

[startY](./IPNL_ArcCreateParameters.md)

</td><td>

</td><td>

number

</td><td>

起点 Y 坐标（笛卡尔向上为正）

</td></tr>
<tr><td>

[sweep?](./IPNL_ArcCreateParameters.md)

</td><td>

</td><td>

[EPNL\_ArcSweep](../enums/EPNL_ArcSweep.md)

</td><td>

_(Optional)_ 圆弧方向，不传为顺时针（[EPNL\_ArcSweep.CW](../enums/EPNL_ArcSweep.md)<!-- -->）

</td></tr>
</tbody></table>

---

## Property Details

### angle

# IPNL\_ArcCreateParameters.angle property

椭圆弧的 x 轴旋转角（度），对应 SVG 椭圆弧的 x-axis-rotation；注意不是圆心角 / 弧角，不传为 0

## Signature

```typescript
angle?: number;
```

### arctype

# IPNL\_ArcCreateParameters.arcType property

绘制方式，不传按两点式处理（[EPNL\_ArcType.TWO\_POINT](../enums/EPNL_ArcType.md)<!-- -->）；圆心式仅影响编辑器控制点语义，不影响几何字段

## Signature

```typescript
arcType?: EPNL_ArcType;
```

### endx

# IPNL\_ArcCreateParameters.endX property

终点 X 坐标

## Signature

```typescript
endX: number;
```

### endy

# IPNL\_ArcCreateParameters.endY property

终点 Y 坐标（笛卡尔向上为正）

## Signature

```typescript
endY: number;
```

### large

# IPNL\_ArcCreateParameters.large property

优弧 / 劣弧，不传为优弧（[EPNL\_ArcLarge.LARGE](../enums/EPNL_ArcLarge.md)<!-- -->）

## Signature

```typescript
large?: EPNL_ArcLarge;
```

### radiusx

# IPNL\_ArcCreateParameters.radiusX property

X 轴半径（px）

## Signature

```typescript
radiusX: number;
```

### radiusy

# IPNL\_ArcCreateParameters.radiusY property

Y 轴半径（px）

## Signature

```typescript
radiusY: number;
```

### startx

# IPNL\_ArcCreateParameters.startX property

起点 X 坐标

## Signature

```typescript
startX: number;
```

### starty

# IPNL\_ArcCreateParameters.startY property

起点 Y 坐标（笛卡尔向上为正）

## Signature

```typescript
startY: number;
```

### sweep

# IPNL\_ArcCreateParameters.sweep property

圆弧方向，不传为顺时针（[EPNL\_ArcSweep.CW](../enums/EPNL_ArcSweep.md)<!-- -->）

## Signature

```typescript
sweep?: EPNL_ArcSweep;
```
