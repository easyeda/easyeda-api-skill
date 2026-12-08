# ESCH\_SourcePrimitiveComponentCbbNameConflict enum

同名复用模块处理策略

## Signature

```typescript
enum ESCH_SourcePrimitiveComponentCbbNameConflict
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

REJECT

</td><td>

`'reject'`

</td><td>

返回 `CBB_NAME_CONFLICT`<!-- -->，由调用方决定改名或放弃

</td></tr>
<tr><td>

RENAME

</td><td>

`'rename'`

</td><td>

自动按 `<模块名>_<序号>` 改名新建，序号取工程内未占用的最小值

</td></tr>
</tbody></table>

## Remarks

此策略仅用于同名且未命中复用条件的模块；复用条件见 [ISCH\_SourcePrimitiveComponentCbbFromFileOptions](../interfaces/ISCH_SourcePrimitiveComponentCbbFromFileOptions.md)