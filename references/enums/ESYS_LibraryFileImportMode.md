# ESYS\_LibraryFileImportMode enum

库文件导入方式（条目级）

## Signature

```typescript
enum ESYS_LibraryFileImportMode
```

## Enumeration Members

<table><thead><tr><th>

Member

</th><th>

Value

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

CREATE

</td><td>

`'create'`

</td><td>

新建：本次导入没有任何条目命中目标库中的同名条目，全部作为新条目写入

</td></tr>
<tr><td>

OVERWRITE

</td><td>

`'overwrite'`

</td><td>

覆盖：本次导入至少有一个条目命中目标库中的同名条目并被覆盖更新，其余条目作为新条目写入

</td></tr>
</tbody></table>

## Remarks

目标库在导入前必然已存在，因此本枚举描述的是本次导入对\*\*库内条目\*\*的影响，而非目标库本身的新建 / 覆盖

判定依据是本次导入是否命中目标库中的同名条目，与目标库本身是否存在无关