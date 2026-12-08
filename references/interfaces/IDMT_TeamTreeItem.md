# IDMT\_TeamTreeItem interface

团队树节点属性

## Signature

```typescript
interface IDMT_TeamTreeItem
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

[folders](./IDMT_TeamTreeItem.md)

</td><td>

</td><td>

Array&lt;[IDMT\_FolderTreeItem](./IDMT_FolderTreeItem.md)<!-- -->&gt;

</td><td>

团队下的文件夹列表，仅包含一级文件夹

</td></tr>
<tr><td>

[itemType](./IDMT_TeamTreeItem.md)

</td><td>

`readonly`

</td><td>

[EDMT\_ItemType.TEAM](../enums/EDMT_ItemType.md)

</td><td>

项目类型

</td></tr>
<tr><td>

[name](./IDMT_TeamTreeItem.md)

</td><td>

</td><td>

string

</td><td>

团队名称

</td></tr>
<tr><td>

[projects](./IDMT_TeamTreeItem.md)

</td><td>

</td><td>

Array&lt;[IDMT\_WorkspaceTreeProjectItem](../types/IDMT_WorkspaceTreeProjectItem.md)<!-- -->&gt;

</td><td>

直接挂在团队根目录下的工程列表

</td></tr>
<tr><td>

[uuid](./IDMT_TeamTreeItem.md)

</td><td>

</td><td>

string

</td><td>

团队 UUID

</td></tr>
</tbody></table>

---

## Property Details

### folders

# IDMT\_TeamTreeItem.folders property

团队下的文件夹列表，仅包含一级文件夹

## Signature

```typescript
folders: Array<IDMT_FolderTreeItem>;
```

### itemtype

# IDMT\_TeamTreeItem.itemType property

项目类型

## Signature

```typescript
readonly itemType: EDMT_ItemType.TEAM;
```

### name

# IDMT\_TeamTreeItem.name property

团队名称

## Signature

```typescript
name: string;
```

### projects

# IDMT\_TeamTreeItem.projects property

直接挂在团队根目录下的工程列表

## Signature

```typescript
projects: Array<IDMT_WorkspaceTreeProjectItem>;
```

## Remarks

不含 `data` / `description` / `collaborationMode`<!-- -->，详见 [getWorkspaceTree](../classes/DMT_Workspace.md)

### uuid

# IDMT\_TeamTreeItem.uuid property

团队 UUID

## Signature

```typescript
uuid: string;
```
