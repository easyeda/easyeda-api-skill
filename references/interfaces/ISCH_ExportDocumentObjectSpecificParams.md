# ISCH\_ExportDocumentObjectSpecificParams interface

导出文档对象特定参数

## Signature

```typescript
interface ISCH_ExportDocumentObjectSpecificParams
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

[outputMethod?](./ISCH_ExportDocumentObjectSpecificParams.md)

</td><td>

</td><td>

'Merged sheet' \| 'Separated sheet'

</td><td>

_(Optional)_ 输出方式，`'Separated sheet'` 表示多图页时逐页分张输出

</td></tr>
<tr><td>

[range?](./ISCH_ExportDocumentObjectSpecificParams.md)

</td><td>

</td><td>

'All' \| \[number, number\]

</td><td>

_(Optional)_ 导出范围，`'All'` 表示全部，或传入起止页码组成的元组

</td></tr>
</tbody></table>

---

## Property Details

### range

# ISCH\_ExportDocumentObjectSpecificParams.range property

导出范围，`'All'` 表示全部，或传入起止页码组成的元组

## Signature

```typescript
range?: 'All' | [number, number];
```


---

## Method Details

### outputmethod

# ISCH\_ExportDocumentObjectSpecificParams.outputMethod property

输出方式，`'Separated sheet'` 表示多图页时逐页分张输出

## Signature

```typescript
outputMethod?: 'Merged sheet' | 'Separated sheet';
```
