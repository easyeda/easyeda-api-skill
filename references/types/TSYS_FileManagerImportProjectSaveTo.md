# TSYS\_FileManagerImportProjectSaveTo type

导入工程保存位置

## Signature

```typescript
type TSYS_FileManagerImportProjectSaveTo
	= | ISYS_FileManagerImportProjectSaveToNewProject
		| ISYS_FileManagerImportProjectSaveToExistingProject
		| ISYS_FileManagerImportProjectSaveToOfflineClient;
```
## References

[ISYS\_FileManagerImportProjectSaveToNewProject](../interfaces/ISYS_FileManagerImportProjectSaveToNewProject.md)<!-- -->, [ISYS\_FileManagerImportProjectSaveToExistingProject](../interfaces/ISYS_FileManagerImportProjectSaveToExistingProject.md)<!-- -->, [ISYS\_FileManagerImportProjectSaveToOfflineClient](../interfaces/ISYS_FileManagerImportProjectSaveToOfflineClient.md)

## Remarks

支持新建工程、已有工程与离线客户端本地路径三种形态