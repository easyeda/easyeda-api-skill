# IPNL\_PathModifyParameters interface

复合路径图元修改参数

## Signature

```typescript
interface IPNL_PathModifyParameters extends IPNL_PrimitiveStyleParameters
```
**Extends:** [IPNL\_PrimitiveStyleParameters](./IPNL_PrimitiveStyleParameters.md)

## Remarks

部分更新语义：仅覆盖传入的字段；pointsOrPathData / close 传入时整体替换几何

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

[close?](./IPNL_PathModifyParameters.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否闭合，仅点集数组形式生效

</td></tr>
<tr><td>

[pointsOrPathData?](./IPNL_PathModifyParameters.md)

</td><td>

</td><td>

Array&lt;number&gt; \| string

</td><td>

_(Optional)_ 路径来源：点坐标数组或 SVG 路径字符串（画布坐标），传入时整体替换几何

</td></tr>
</tbody></table>

---

## Property Details

### close

# IPNL\_PathModifyParameters.close property

是否闭合，仅点集数组形式生效

## Signature

```typescript
close?: boolean;
```

### pointsorpathdata

# IPNL\_PathModifyParameters.pointsOrPathData property

路径来源：点坐标数组或 SVG 路径字符串（画布坐标），传入时整体替换几何

## Signature

```typescript
pointsOrPathData?: Array<number> | string;
```
