# IPNL\_PathCreateParameters interface

复合路径图元创建参数

## Signature

```typescript
interface IPNL_PathCreateParameters extends IPNL_PrimitiveStyleParameters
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

[close?](./IPNL_PathCreateParameters.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否闭合，仅在点集数组形式生效：`true` 闭合为多边形，`false` / 不传为开放折线；SVG 路径字符串形式由 d 自身的 Z 指令表达

</td></tr>
<tr><td>

[pointsOrPathData](./IPNL_PathCreateParameters.md)

</td><td>

</td><td>

Array&lt;number&gt; \| string

</td><td>

路径来源：点坐标数组（\[x1, y1, x2, y2, ...\]，扁平存储，长度须为偶数，画布坐标）或 SVG 路径字符串（`d`<!-- -->，支持直线 / 贝塞尔 / 圆弧指令，画布坐标）

</td></tr>
</tbody></table>

---

## Property Details

### close

# IPNL\_PathCreateParameters.close property

是否闭合，仅在点集数组形式生效：`true` 闭合为多边形，`false` / 不传为开放折线；SVG 路径字符串形式由 d 自身的 Z 指令表达

## Signature

```typescript
close?: boolean;
```

### pointsorpathdata

# IPNL\_PathCreateParameters.pointsOrPathData property

路径来源：点坐标数组（\[x1, y1, x2, y2, ...\]，扁平存储，长度须为偶数，画布坐标）或 SVG 路径字符串（`d`<!-- -->，支持直线 / 贝塞尔 / 圆弧指令，画布坐标）

## Signature

```typescript
pointsOrPathData: Array<number> | string;
```
