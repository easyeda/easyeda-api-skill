# IDMT\_ProjectItem interface

Project property

## Signature

```typescript
interface IDMT_ProjectItem extends IDMT_BriefProjectItem
```
**Extends:** [IDMT\_BriefProjectItem](./IDMT_BriefProjectItem.md)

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

[collaborationMode?](./IDMT_ProjectItem.md)

</td><td>

</td><td>

[EDMT\_ProjectCollaborationMode](../enums/EDMT_ProjectCollaborationMode.md)

</td><td>

_(Optional)_ Project collaboration mode

</td></tr>
<tr><td>

[data](./IDMT_ProjectItem.md)

</td><td>

</td><td>

Array&lt;[IDMT\_BoardItem](./IDMT_BoardItem.md) \| [IDMT\_SchematicItem](./IDMT_SchematicItem.md) \| [IDMT\_PcbItem](./IDMT_PcbItem.md) \| [IDMT\_PanelItem](./IDMT_PanelItem.md)<!-- -->&gt;

</td><td>

Project in document data

</td></tr>
<tr><td>

[description?](./IDMT_ProjectItem.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ Description

</td></tr>
<tr><td>

[lastModifiedAt?](./IDMT_ProjectItem.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 工程最后修改时间

</td></tr>
<tr><td>

[name](./IDMT_ProjectItem.md)

</td><td>

</td><td>

string

</td><td>

Project link name

</td></tr>
</tbody></table>

---

## Property Details

### collaborationmode

# IDMT\_ProjectItem.collaborationMode property

Project collaboration mode

## Signature

```typescript
collaborationMode?: EDMT_ProjectCollaborationMode;
```

### data

# IDMT\_ProjectItem.data property

Project in document data

## Signature

```typescript
data: Array<IDMT_BoardItem | IDMT_SchematicItem | IDMT_PcbItem | IDMT_PanelItem>;
```

### description

# IDMT\_ProjectItem.description property

Description

## Signature

```typescript
description?: string;
```

### lastmodifiedat

# IDMT\_ProjectItem.lastModifiedAt property

工程最后修改时间

## Signature

```typescript
lastModifiedAt?: string;
```

## Remarks

ISO 8601 格式字符串，如 `2026-11-20T13:51:20.157Z`

\*\*不同运行环境的语义有区别\*\*：

- \*\*在线 / 私有化部署\*\*：取服务端记录的工程更新时间，是工程内容真实发生变更的时间 - \*\*客户端半离线 / 全离线\*\*：本地工程文件没有可用的变更时间戳，本字段返回该工程的\*\*最后打开时间\*\*。 打开工程但不做任何修改，本字段同样会更新

本字段的语义取决于运行环境：在线 / 私有化部署下是服务端记录的更新时间，客户端半离线 / 全离线环境下是最后打开时间， 跨环境直接比较本字段没有意义

### name

# IDMT\_ProjectItem.name property

Project link name

## Signature

```typescript
name: string;
```
