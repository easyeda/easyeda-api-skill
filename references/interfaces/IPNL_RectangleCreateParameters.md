# IPNL\_RectangleCreateParameters interface

矩形图元创建参数

## Signature

```typescript
interface IPNL_RectangleCreateParameters extends IPNL_PrimitiveStyleParameters
```
**Extends:** [IPNL\_PrimitiveStyleParameters](./IPNL_PrimitiveStyleParameters.md)

## Remarks

`x`<!-- -->、`y`<!-- -->、`width`<!-- -->、`height` 为必填项，其余参数可选

坐标为笛卡尔坐标系（Y 轴向上为正），单位与画布一致（px）

`x` / `y` 为矩形参考点位置，参考点取编辑器属性面板的当前全局设置，缺省为左下角；`rotation` 绕参考点逆时针旋转，旋转时参考点保持不动

例：`{ x: 0, y: 150, width: 180, height: 90 }` 表示左下角在原点上方 150、左上角在原点上方 240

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

[height](./IPNL_RectangleCreateParameters.md)

</td><td>

</td><td>

number

</td><td>

高度

</td></tr>
<tr><td>

[rx?](./IPNL_RectangleCreateParameters.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 圆角 X 半径，不传为直角

</td></tr>
<tr><td>

[ry?](./IPNL_RectangleCreateParameters.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 圆角 Y 半径，不传为直角

</td></tr>
<tr><td>

[width](./IPNL_RectangleCreateParameters.md)

</td><td>

</td><td>

number

</td><td>

宽度

</td></tr>
<tr><td>

[x](./IPNL_RectangleCreateParameters.md)

</td><td>

</td><td>

number

</td><td>

参考点 X 坐标（缺省参考点为左下角，rotation=0 时即包围盒左下角）

</td></tr>
<tr><td>

[y](./IPNL_RectangleCreateParameters.md)

</td><td>

</td><td>

number

</td><td>

参考点 Y 坐标（笛卡尔向上为正；rotation=0 时即包围盒左下角 Y）

</td></tr>
</tbody></table>

---

## Property Details

### height

# IPNL\_RectangleCreateParameters.height property

高度

## Signature

```typescript
height: number;
```

### rx

# IPNL\_RectangleCreateParameters.rx property

圆角 X 半径，不传为直角

## Signature

```typescript
rx?: number;
```

### ry

# IPNL\_RectangleCreateParameters.ry property

圆角 Y 半径，不传为直角

## Signature

```typescript
ry?: number;
```

### width

# IPNL\_RectangleCreateParameters.width property

宽度

## Signature

```typescript
width: number;
```

### x

# IPNL\_RectangleCreateParameters.x property

参考点 X 坐标（缺省参考点为左下角，rotation=0 时即包围盒左下角）

## Signature

```typescript
x: number;
```

### y

# IPNL\_RectangleCreateParameters.y property

参考点 Y 坐标（笛卡尔向上为正；rotation=0 时即包围盒左下角 Y）

## Signature

```typescript
y: number;
```
