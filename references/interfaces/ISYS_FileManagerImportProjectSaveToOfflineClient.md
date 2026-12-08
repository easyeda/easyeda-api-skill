# ISYS\_FileManagerImportProjectSaveToOfflineClient interface

导入工程保存位置：离线客户端本地路径

## Signature

```typescript
interface ISYS_FileManagerImportProjectSaveToOfflineClient
```

## Remarks

仅离线客户端可用；该形态在 `folderPath` 下创建客户端本地工程，同名工程已存在时报错不覆盖；需要启用扩展的外部交互权限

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

[fileFormat?](./ISYS_FileManagerImportProjectSaveToOfflineClient.md)

</td><td>

</td><td>

[EDMT\_ProjectFileFormat](../enums/EDMT_ProjectFileFormat.md)

</td><td>

_(Optional)_ 工程落盘格式，省略时默认 `EPRJ3`<!-- -->（`EPRJ2` 为单文件数据库格式，`EPRJ3` 为文件夹 + 多文件格式）

</td></tr>
<tr><td>

[folderPath](./ISYS_FileManagerImportProjectSaveToOfflineClient.md)

</td><td>

</td><td>

string

</td><td>

客户端本地工程的存放文件夹路径

</td></tr>
<tr><td>

[operation](./ISYS_FileManagerImportProjectSaveToOfflineClient.md)

</td><td>

</td><td>

'Offline Client Local Path'

</td><td>

保存方式：离线客户端本地路径

</td></tr>
</tbody></table>

---

## Property Details

### fileformat

# ISYS\_FileManagerImportProjectSaveToOfflineClient.fileFormat property

工程落盘格式，省略时默认 `EPRJ3`<!-- -->（`EPRJ2` 为单文件数据库格式，`EPRJ3` 为文件夹 + 多文件格式）

## Signature

```typescript
fileFormat?: EDMT_ProjectFileFormat;
```

### folderpath

# ISYS\_FileManagerImportProjectSaveToOfflineClient.folderPath property

客户端本地工程的存放文件夹路径

## Signature

```typescript
folderPath: string;
```

### operation

# ISYS\_FileManagerImportProjectSaveToOfflineClient.operation property

保存方式：离线客户端本地路径

## Signature

```typescript
operation: 'Offline Client Local Path';
```
