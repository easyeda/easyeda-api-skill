# ESCH\_NetlistImportNetType enum

原理图网表导入的网络处理方式

## Signature

```typescript
enum ESCH_NetlistImportNetType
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

NONE

</td><td>

`'None'`

</td><td>

仅导入器件，不处理网络

</td></tr>
<tr><td>

RATLINE

</td><td>

`'Ratline'`

</td><td>

不生成导线，仅用飞线指示连接关系

</td></tr>
<tr><td>

WIRE

</td><td>

`'Wire'`

</td><td>

生成导线和网络标签

</td></tr>
</tbody></table>