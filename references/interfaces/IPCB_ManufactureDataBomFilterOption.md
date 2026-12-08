# IPCB\_ManufactureDataBomFilterOption interface

BOM 过滤规则

## Signature

```typescript
interface IPCB_ManufactureDataBomFilterOption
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

[includeValue](./IPCB_ManufactureDataBomFilterOption.md)

</td><td>

</td><td>

boolean \| string

</td><td>

匹配的值，`property` 为 `Add into BOM`<!-- -->、`Convert to PCB` 时取 `'yes'`<!-- -->、`'no'` 或布尔值（`true` 等价于 `'yes'`<!-- -->），其余规则取字符串

</td></tr>
<tr><td>

[property](./IPCB_ManufactureDataBomFilterOption.md)

</td><td>

</td><td>

string

</td><td>

规则名称，如 `Add into BOM`<!-- -->、`Convert to PCB`<!-- -->，其余取值须为 BOM 默认过滤规则之一

</td></tr>
</tbody></table>

---

## Property Details

### includevalue

# IPCB\_ManufactureDataBomFilterOption.includeValue property

匹配的值，`property` 为 `Add into BOM`<!-- -->、`Convert to PCB` 时取 `'yes'`<!-- -->、`'no'` 或布尔值（`true` 等价于 `'yes'`<!-- -->），其余规则取字符串

## Signature

```typescript
includeValue: boolean | string;
```

### property

# IPCB\_ManufactureDataBomFilterOption.property property

规则名称，如 `Add into BOM`<!-- -->、`Convert to PCB`<!-- -->，其余取值须为 BOM 默认过滤规则之一

## Signature

```typescript
property: string;
```
