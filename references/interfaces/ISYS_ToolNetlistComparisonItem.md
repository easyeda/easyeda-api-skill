# ISYS\_ToolNetlistComparisonItem interface

网表对比差异项

## Signature

```typescript
interface ISYS_ToolNetlistComparisonItem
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

[netlist1Name](./ISYS_ToolNetlistComparisonItem.md)

</td><td>

</td><td>

Array&lt;string&gt;

</td><td>

该对象在网表 1 中的名称列表

</td></tr>
<tr><td>

[netlist2Name](./ISYS_ToolNetlistComparisonItem.md)

</td><td>

</td><td>

Array&lt;string&gt;

</td><td>

该对象在网表 2 中的名称列表

</td></tr>
<tr><td>

[object](./ISYS_ToolNetlistComparisonItem.md)

</td><td>

</td><td>

string

</td><td>

差异对象

</td></tr>
<tr><td>

[type](./ISYS_ToolNetlistComparisonItem.md)

</td><td>

</td><td>

'Net' \| 'Component'

</td><td>

差异类型：`Net` 网络 / `Component` 器件

</td></tr>
</tbody></table>

---

## Property Details

### netlist1name

# ISYS\_ToolNetlistComparisonItem.netlist1Name property

该对象在网表 1 中的名称列表

## Signature

```typescript
netlist1Name: Array<string>;
```

### netlist2name

# ISYS\_ToolNetlistComparisonItem.netlist2Name property

该对象在网表 2 中的名称列表

## Signature

```typescript
netlist2Name: Array<string>;
```

### object

# ISYS\_ToolNetlistComparisonItem.object property

差异对象

## Signature

```typescript
object: string;
```

### type

# ISYS\_ToolNetlistComparisonItem.type property

差异类型：`Net` 网络 / `Component` 器件

## Signature

```typescript
type: 'Net' | 'Component';
```
