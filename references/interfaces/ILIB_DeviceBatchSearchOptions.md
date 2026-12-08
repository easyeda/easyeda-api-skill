# ILIB\_DeviceBatchSearchOptions interface

批量搜索的入参

## Signature

```typescript
interface ILIB_DeviceBatchSearchOptions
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

[queries](./ILIB_DeviceBatchSearchOptions.md)

</td><td>

</td><td>

Array&lt;[ILIB\_DeviceBatchSearchQuery](./ILIB_DeviceBatchSearchQuery.md)<!-- -->&gt;

</td><td>

搜索词列表，最多 100 个；超出部分会被截断

</td></tr>
<tr><td>

[uid?](./ILIB_DeviceBatchSearchOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 库来源

</td></tr>
</tbody></table>

---

## Property Details

### queries

# ILIB\_DeviceBatchSearchOptions.queries property

搜索词列表，最多 100 个；超出部分会被截断

## Signature

```typescript
queries: Array<ILIB_DeviceBatchSearchQuery>;
```

### uid

# ILIB\_DeviceBatchSearchOptions.uid property

库来源

## Signature

```typescript
uid?: string;
```

## Remarks

取值为 `lcsc` 系统库、`mine` 我的个人库、`user` 所有非系统库，或指定 owner UUID；不传时为系统库

匿名调用时仅 `lcsc` 可用，其余取值返回空结果而不是抛错
