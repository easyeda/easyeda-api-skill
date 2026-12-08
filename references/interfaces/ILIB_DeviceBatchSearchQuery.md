# ILIB\_DeviceBatchSearchQuery interface

批量搜索的单个查询

## Signature

```typescript
interface ILIB_DeviceBatchSearchQuery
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

[limit?](./ILIB_DeviceBatchSearchQuery.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 该词返回条数，范围 `1-10`<!-- -->，默认 `3`

</td></tr>
<tr><td>

[offset?](./ILIB_DeviceBatchSearchQuery.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 该词的起始偏移，范围 `0-1000`<!-- -->，默认 `0`<!-- -->，配合 `limit` 翻页

</td></tr>
<tr><td>

[wd](./ILIB_DeviceBatchSearchQuery.md)

</td><td>

</td><td>

string

</td><td>

搜索关键字，去首尾空白后长度不超过 256

</td></tr>
</tbody></table>

---

## Property Details

### limit

# ILIB\_DeviceBatchSearchQuery.limit property

该词返回条数，范围 `1-10`<!-- -->，默认 `3`

## Signature

```typescript
limit?: number;
```

### offset

# ILIB\_DeviceBatchSearchQuery.offset property

该词的起始偏移，范围 `0-1000`<!-- -->，默认 `0`<!-- -->，配合 `limit` 翻页

## Signature

```typescript
offset?: number;
```

### wd

# ILIB\_DeviceBatchSearchQuery.wd property

搜索关键字，去首尾空白后长度不超过 256

## Signature

```typescript
wd: string;
```
