# RowMetaConfig interface

行元数据配置，独立于业务数据（挂在 row.rowMeta 上）

## Signature

```typescript
interface RowMetaConfig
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

[bgColor?](./RowMetaConfig.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 行背景色

</td></tr>
<tr><td>

[disabledCheckbox?](./RowMetaConfig.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 该行勾选框禁用

</td></tr>
<tr><td>

[disabledRow?](./RowMetaConfig.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 该行禁用（不可点击选中）

</td></tr>
<tr><td>

[noCheckbox?](./RowMetaConfig.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 该行不显示勾选框

</td></tr>
</tbody></table>

---

## Property Details

### bgcolor

# RowMetaConfig.bgColor property

行背景色

## Signature

```typescript
bgColor?: string;
```

### disabledcheckbox

# RowMetaConfig.disabledCheckbox property

该行勾选框禁用

## Signature

```typescript
disabledCheckbox?: boolean;
```

### disabledrow

# RowMetaConfig.disabledRow property

该行禁用（不可点击选中）

## Signature

```typescript
disabledRow?: boolean;
```

### nocheckbox

# RowMetaConfig.noCheckbox property

该行不显示勾选框

## Signature

```typescript
noCheckbox?: boolean;
```
