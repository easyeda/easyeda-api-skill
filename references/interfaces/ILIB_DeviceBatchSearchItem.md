# ILIB\_DeviceBatchSearchItem interface

批量搜索命中的单个器件

## Signature

```typescript
interface ILIB_DeviceBatchSearchItem
```

## Remarks

字段为器件详情，`symbol` / `footprint` 在器件未关联、关联对象不存在或属于工程库时为 `null`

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

[attributes](./ILIB_DeviceBatchSearchItem.md)

</td><td>

</td><td>

\{ \[key: string\]: boolean \| number \| string \| undefined \}

</td><td>

器件属性，键名与后端保持一致（如 `Value`<!-- -->、`Package`<!-- -->、`Supplier Part`<!-- -->），值保留后端的原始类型

</td></tr>
<tr><td>

[description](./ILIB_DeviceBatchSearchItem.md)

</td><td>

</td><td>

string

</td><td>

器件描述

</td></tr>
<tr><td>

[displayTitle](./ILIB_DeviceBatchSearchItem.md)

</td><td>

</td><td>

string

</td><td>

器件展示标题

</td></tr>
<tr><td>

[footprint](./ILIB_DeviceBatchSearchItem.md)

</td><td>

</td><td>

[ILIB\_DeviceBatchSearchFootprint](./ILIB_DeviceBatchSearchFootprint.md) \| null

</td><td>

关联封装，不可用时为 `null`

</td></tr>
<tr><td>

[symbol](./ILIB_DeviceBatchSearchItem.md)

</td><td>

</td><td>

[ILIB\_DeviceBatchSearchSymbol](./ILIB_DeviceBatchSearchSymbol.md) \| null

</td><td>

关联符号，不可用时为 `null`

</td></tr>
<tr><td>

[title](./ILIB_DeviceBatchSearchItem.md)

</td><td>

</td><td>

string

</td><td>

器件标题

</td></tr>
<tr><td>

[uuid](./ILIB_DeviceBatchSearchItem.md)

</td><td>

</td><td>

string

</td><td>

器件 UUID

</td></tr>
</tbody></table>

---

## Property Details

### attributes

# ILIB\_DeviceBatchSearchItem.attributes property

器件属性，键名与后端保持一致（如 `Value`<!-- -->、`Package`<!-- -->、`Supplier Part`<!-- -->），值保留后端的原始类型

## Signature

```typescript
attributes: { [key: string]: boolean | number | string | undefined };
```

### description

# ILIB\_DeviceBatchSearchItem.description property

器件描述

## Signature

```typescript
description: string;
```

### displaytitle

# ILIB\_DeviceBatchSearchItem.displayTitle property

器件展示标题

## Signature

```typescript
displayTitle: string;
```

### footprint

# ILIB\_DeviceBatchSearchItem.footprint property

关联封装，不可用时为 `null`

## Signature

```typescript
footprint: ILIB_DeviceBatchSearchFootprint | null;
```

### symbol

# ILIB\_DeviceBatchSearchItem.symbol property

关联符号，不可用时为 `null`

## Signature

```typescript
symbol: ILIB_DeviceBatchSearchSymbol | null;
```

### title

# ILIB\_DeviceBatchSearchItem.title property

器件标题

## Signature

```typescript
title: string;
```

### uuid

# ILIB\_DeviceBatchSearchItem.uuid property

器件 UUID

## Signature

```typescript
uuid: string;
```
