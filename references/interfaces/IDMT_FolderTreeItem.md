# IDMT\_FolderTreeItem interface

文件夹树节点属性

## Signature

```typescript
interface IDMT_FolderTreeItem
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

[childrenFolders](./IDMT_FolderTreeItem.md)

</td><td>

</td><td>

Array&lt;[IDMT\_FolderTreeItem](./IDMT_FolderTreeItem.md)<!-- -->&gt;

</td><td>

子文件夹列表

</td></tr>
<tr><td>

[description?](./IDMT_FolderTreeItem.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 文件夹描述

</td></tr>
<tr><td>

[itemType](./IDMT_FolderTreeItem.md)

</td><td>

`readonly`

</td><td>

[EDMT\_ItemType.FOLDER](../enums/EDMT_ItemType.md)

</td><td>

项目类型

</td></tr>
<tr><td>

[name](./IDMT_FolderTreeItem.md)

</td><td>

</td><td>

string

</td><td>

文件夹名称

</td></tr>
<tr><td>

[parentFolderUuid](./IDMT_FolderTreeItem.md)

</td><td>

</td><td>

string

</td><td>

父文件夹 UUID，等于 [teamUuid](./IDMT_FolderTreeItem.md) 时表示团队下的一级文件夹

</td></tr>
<tr><td>

[projects](./IDMT_FolderTreeItem.md)

</td><td>

</td><td>

Array&lt;[IDMT\_WorkspaceTreeProjectItem](../types/IDMT_WorkspaceTreeProjectItem.md)<!-- -->&gt;

</td><td>

直接挂在当前文件夹下的工程列表

</td></tr>
<tr><td>

[teamUuid](./IDMT_FolderTreeItem.md)

</td><td>

</td><td>

string

</td><td>

所属团队 UUID

</td></tr>
<tr><td>

[uuid](./IDMT_FolderTreeItem.md)

</td><td>

</td><td>

string

</td><td>

文件夹 UUID

</td></tr>
</tbody></table>

---

## Property Details

### childrenfolders

# IDMT\_FolderTreeItem.childrenFolders property

子文件夹列表

## Signature

```typescript
childrenFolders: Array<IDMT_FolderTreeItem>;
```

### description

# IDMT\_FolderTreeItem.description property

文件夹描述

## Signature

```typescript
description?: string;
```

### itemtype

# IDMT\_FolderTreeItem.itemType property

项目类型

## Signature

```typescript
readonly itemType: EDMT_ItemType.FOLDER;
```

### name

# IDMT\_FolderTreeItem.name property

文件夹名称

## Signature

```typescript
name: string;
```

### parentfolderuuid

# IDMT\_FolderTreeItem.parentFolderUuid property

父文件夹 UUID，等于 [teamUuid](./IDMT_FolderTreeItem.md) 时表示团队下的一级文件夹

## Signature

```typescript
parentFolderUuid: string;
```

### projects

# IDMT\_FolderTreeItem.projects property

直接挂在当前文件夹下的工程列表

## Signature

```typescript
projects: Array<IDMT_WorkspaceTreeProjectItem>;
```

## Remarks

不含 `data` / `description` / `collaborationMode`<!-- -->，详见 [getWorkspaceTree](../classes/DMT_Workspace.md)

### teamuuid

# IDMT\_FolderTreeItem.teamUuid property

所属团队 UUID

## Signature

```typescript
teamUuid: string;
```

### uuid

# IDMT\_FolderTreeItem.uuid property

文件夹 UUID

## Signature

```typescript
uuid: string;
```
