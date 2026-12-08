# ILIB\_DeviceBatchSearchGroup interface

批量搜索中单个搜索词的分组结果

## Signature

```typescript
interface ILIB_DeviceBatchSearchGroup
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

[devices](./ILIB_DeviceBatchSearchGroup.md)

</td><td>

</td><td>

Array&lt;[ILIB\_DeviceBatchSearchItem](./ILIB_DeviceBatchSearchItem.md)<!-- -->&gt;

</td><td>

该词命中的器件，最多 `limit` 条，按搜索得分降序

</td></tr>
<tr><td>

[total](./ILIB_DeviceBatchSearchGroup.md)

</td><td>

</td><td>

number

</td><td>

该词在库中的真实命中总数，可能大于 `devices.length`

</td></tr>
<tr><td>

[wd](./ILIB_DeviceBatchSearchGroup.md)

</td><td>

</td><td>

string

</td><td>

清洗后的搜索词，与入参 `wd` 对应，保留首次出现的原始大小写

</td></tr>
</tbody></table>

---

## Property Details

### devices

# ILIB\_DeviceBatchSearchGroup.devices property

该词命中的器件，最多 `limit` 条，按搜索得分降序

## Signature

```typescript
devices: Array<ILIB_DeviceBatchSearchItem>;
```

### total

# ILIB\_DeviceBatchSearchGroup.total property

该词在库中的真实命中总数，可能大于 `devices.length`

## Signature

```typescript
total: number;
```

### wd

# ILIB\_DeviceBatchSearchGroup.wd property

清洗后的搜索词，与入参 `wd` 对应，保留首次出现的原始大小写

## Signature

```typescript
wd: string;
```
