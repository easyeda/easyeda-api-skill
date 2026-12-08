# ISYS\_FileManagerImportProjectSaveToNewProject interface

导入工程保存位置：新建工程

## Signature

```typescript
interface ISYS_FileManagerImportProjectSaveToNewProject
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

[newProjectCollaborationMode?](./ISYS_FileManagerImportProjectSaveToNewProject.md)

</td><td>

</td><td>

[EDMT\_ProjectCollaborationMode](../enums/EDMT_ProjectCollaborationMode.md)

</td><td>

_(Optional)_ 新建工程协作模式

</td></tr>
<tr><td>

[newProjectDescription?](./ISYS_FileManagerImportProjectSaveToNewProject.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 新建工程描述

</td></tr>
<tr><td>

[newProjectFriendlyName?](./ISYS_FileManagerImportProjectSaveToNewProject.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 新建工程友好名称

</td></tr>
<tr><td>

[newProjectName?](./ISYS_FileManagerImportProjectSaveToNewProject.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 新建工程名称

</td></tr>
<tr><td>

[newProjectOwnerFolderUuid?](./ISYS_FileManagerImportProjectSaveToNewProject.md)

</td><td>

</td><td>

[IDMT\_FolderItem](./IDMT_FolderItem.md)<!-- -->\['uuid'\]

</td><td>

_(Optional)_ 新建工程所属文件夹 UUID

</td></tr>
<tr><td>

[newProjectOwnerTeamUuid](./ISYS_FileManagerImportProjectSaveToNewProject.md)

</td><td>

</td><td>

[IDMT\_TeamItem](./IDMT_TeamItem.md)<!-- -->\['uuid'\]

</td><td>

新建工程所属团队 UUID

</td></tr>
<tr><td>

[operation](./ISYS_FileManagerImportProjectSaveToNewProject.md)

</td><td>

</td><td>

'New Project'

</td><td>

保存方式：新建工程

</td></tr>
</tbody></table>

---

## Property Details

### newprojectcollaborationmode

# ISYS\_FileManagerImportProjectSaveToNewProject.newProjectCollaborationMode property

新建工程协作模式

## Signature

```typescript
newProjectCollaborationMode?: EDMT_ProjectCollaborationMode;
```

### newprojectdescription

# ISYS\_FileManagerImportProjectSaveToNewProject.newProjectDescription property

新建工程描述

## Signature

```typescript
newProjectDescription?: string;
```

### newprojectfriendlyname

# ISYS\_FileManagerImportProjectSaveToNewProject.newProjectFriendlyName property

新建工程友好名称

## Signature

```typescript
newProjectFriendlyName?: string;
```

### newprojectname

# ISYS\_FileManagerImportProjectSaveToNewProject.newProjectName property

新建工程名称

## Signature

```typescript
newProjectName?: string;
```

### newprojectownerfolderuuid

# ISYS\_FileManagerImportProjectSaveToNewProject.newProjectOwnerFolderUuid property

新建工程所属文件夹 UUID

## Signature

```typescript
newProjectOwnerFolderUuid?: IDMT_FolderItem['uuid'];
```

### newprojectownerteamuuid

# ISYS\_FileManagerImportProjectSaveToNewProject.newProjectOwnerTeamUuid property

新建工程所属团队 UUID

## Signature

```typescript
newProjectOwnerTeamUuid: IDMT_TeamItem.uuid;
```

### operation

# ISYS\_FileManagerImportProjectSaveToNewProject.operation property

保存方式：新建工程

## Signature

```typescript
operation: 'New Project';
```
