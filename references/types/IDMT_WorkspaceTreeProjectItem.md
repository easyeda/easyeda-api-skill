# IDMT\_WorkspaceTreeProjectItem type

工作区树中的工程节点属性

## Signature

```typescript
type IDMT_WorkspaceTreeProjectItem = Omit<
	IDMT_ProjectItem,
	'data' | 'description' | 'collaborationMode'
>;
```
## References

[IDMT\_ProjectItem](../interfaces/IDMT_ProjectItem.md)

## Remarks

工程文档的数据量太大，不随树返回：本类型不含 `data` 字段（不是空数组），需要时按工程 UUID 通过其它接口获取

`description` 与 `collaborationMode` 当前不在工程列表接口返回，因此也不随树返回