# IPNL\_PrimitiveStyleParameters interface

面板图元公共样式参数（在公共参数上扩展描边 / 填充，供描边类图元使用）

## Signature

```typescript
interface IPNL_PrimitiveStyleParameters extends IPNL_PrimitiveCommonParameters
```
**Extends:** [IPNL\_PrimitiveCommonParameters](./IPNL_PrimitiveCommonParameters.md)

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

[fillColor?](./IPNL_PrimitiveStyleParameters.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 填充颜色，不传用编辑器默认样式（部分图元如图片无填充）

</td></tr>
<tr><td>

[strokeColor?](./IPNL_PrimitiveStyleParameters.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 描边颜色，不传用编辑器默认样式

</td></tr>
<tr><td>

[strokeWidth?](./IPNL_PrimitiveStyleParameters.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 描边宽度（px），不传用编辑器默认样式

</td></tr>
</tbody></table>

---

## Property Details

### fillcolor

# IPNL\_PrimitiveStyleParameters.fillColor property

填充颜色，不传用编辑器默认样式（部分图元如图片无填充）

## Signature

```typescript
fillColor?: string;
```

### strokecolor

# IPNL\_PrimitiveStyleParameters.strokeColor property

描边颜色，不传用编辑器默认样式

## Signature

```typescript
strokeColor?: string;
```

### strokewidth

# IPNL\_PrimitiveStyleParameters.strokeWidth property

描边宽度（px），不传用编辑器默认样式

## Signature

```typescript
strokeWidth?: number;
```
