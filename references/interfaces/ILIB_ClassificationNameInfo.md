# ILIB\_ClassificationNameInfo interface

> Warning: This API is now obsolete.
>
> since EDA v3.2; dropped EDA v3.3

分类名称信息

## Signature

```typescript
interface ILIB_ClassificationNameInfo
```

## Remarks

仅含名称、不含 UUID；`secondaryClassificationName` 仅在同时查询二级分类时返回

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

[primaryClassificationName](./ILIB_ClassificationNameInfo.md)

</td><td>

</td><td>

string

</td><td>

一级分类名称

</td></tr>
<tr><td>

[secondaryClassificationName?](./ILIB_ClassificationNameInfo.md)

</td><td>

</td><td>

string \| undefined

</td><td>

_(Optional)_ 二级分类名称，仅查询二级分类时返回

</td></tr>
</tbody></table>

---

## Property Details

### primaryclassificationname

# ILIB\_ClassificationNameInfo.primaryClassificationName property

一级分类名称

## Signature

```typescript
primaryClassificationName: string;
```

### secondaryclassificationname

# ILIB\_ClassificationNameInfo.secondaryClassificationName property

二级分类名称，仅查询二级分类时返回

## Signature

```typescript
secondaryClassificationName?: string | undefined;
```
