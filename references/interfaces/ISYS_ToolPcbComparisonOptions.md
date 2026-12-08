# ISYS\_ToolPcbComparisonOptions interface

PCB 对比参数

## Signature

```typescript
interface ISYS_ToolPcbComparisonOptions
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

[comparisonSize?](./ISYS_ToolPcbComparisonOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 对比尺寸（以 valUnit 为单位）

</td></tr>
<tr><td>

[deviation?](./ISYS_ToolPcbComparisonOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 误差值（以 valUnit 为单位）

</td></tr>
<tr><td>

[valUnit?](./ISYS_ToolPcbComparisonOptions.md)

</td><td>

</td><td>

[ESYS\_Unit.MIL](../enums/ESYS_Unit.md) \| [ESYS\_Unit.MILLIMETER](../enums/ESYS_Unit.md) \| [ESYS\_Unit.INCH](../enums/ESYS_Unit.md) \| [ESYS\_Unit.CENTIMETER](../enums/ESYS_Unit.md)

</td><td>

_(Optional)_ 值单位名，默认为 `mil`

</td></tr>
</tbody></table>

---

## Property Details

### comparisonsize

# ISYS\_ToolPcbComparisonOptions.comparisonSize property

对比尺寸（以 valUnit 为单位）

## Signature

```typescript
comparisonSize?: number;
```

### deviation

# ISYS\_ToolPcbComparisonOptions.deviation property

误差值（以 valUnit 为单位）

## Signature

```typescript
deviation?: number;
```

### valunit

# ISYS\_ToolPcbComparisonOptions.valUnit property

值单位名，默认为 `mil`

## Signature

```typescript
valUnit?: ESYS_Unit.MIL | ESYS_Unit.MILLIMETER | ESYS_Unit.INCH | ESYS_Unit.CENTIMETER;
```
