# DMT\_Workspace class

Document tree / Workspace class

## Signature

```typescript
class DMT_Workspace
```

## Remarks

本类接口仅在 \*\*在线模式\*\* 下可用，客户端半离线 / 全离线环境下调用将失败

## Methods

<table><thead><tr><th>

Method

</th><th>

Modifiers

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

[getAllWorkspacesInfo()](./DMT_Workspace.md)

</td><td>

</td><td>

Get the detailed properties of all workspaces

</td></tr>
<tr><td>

[getCurrentWorkspaceInfo()](./DMT_Workspace.md)

</td><td>

</td><td>

Get the detailed properties of the current workspace

</td></tr>
<tr><td>

[getWorkspaceTree(workspaceUuid)](./DMT_Workspace.md)

</td><td>

</td><td>

**_(BETA)_** 获取工作区的完整工程树

 cli - 一次调用拿到工作区 → 团队 → 文件夹 → 工程的完整层级，无需逐层拼装

</td></tr>
<tr><td>

[toggleToWorkspace(workspaceUuid)](./DMT_Workspace.md)

</td><td>

</td><td>

Switch to workspace

</td></tr>
</tbody></table>

---

## Method Details

### getallworkspacesinfo

# DMT\_Workspace.getAllWorkspacesInfo() method

Get the detailed properties of all workspaces

## Signature

```typescript
function getAllWorkspacesInfo(): Promise<Array<IDMT_WorkspaceItem>>;
```

## Returns

Promise&lt;Array&lt;[IDMT\_WorkspaceItem](../interfaces/IDMT_WorkspaceItem.md)<!-- -->&gt;&gt;

Detailed properties of all workspaces

## Example

```javascript
// 1. 获取所有工作区
const workspaces = await eda.dmt_Workspace.getAllWorkspacesInfo();

// 2. 输出工作区数量与每个工作区的属性（name/uuid/itemType）
console.log('工作区数量：', workspaces.length);
workspaces.forEach((ws, i) => {
	console.log(`工作区${i + 1}：`, ws.name, 'uuid:', ws.uuid);
});
```

### getcurrentworkspaceinfo

# DMT\_Workspace.getCurrentWorkspaceInfo() method

Get the detailed properties of the current workspace

## Signature

```typescript
function getCurrentWorkspaceInfo(): Promise<IDMT_WorkspaceItem | undefined>;
```

## Returns

Promise&lt;[IDMT\_WorkspaceItem](../interfaces/IDMT_WorkspaceItem.md) \| undefined&gt;

Detailed properties of the workspace. If it is `undefined`<!-- -->, the retrieval failed

## Remarks

It will get the detailed properties of the current workspace

## Example

```javascript
// 1. 获取当前工作区属性
const workspace = await eda.dmt_Workspace.getCurrentWorkspaceInfo();

// 2. 输出当前工作区属性（uuid 可直接用作 toggleToWorkspace 的切换参数）
console.log('当前工作区名称：', workspace?.name);
console.log('当前工作区 uuid：', workspace?.uuid);
```

### getworkspacetree

# DMT\_Workspace.getWorkspaceTree() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

获取工作区的完整工程树

 cli - 一次调用拿到工作区 → 团队 → 文件夹 → 工程的完整层级，无需逐层拼装

## Signature

```typescript
function getWorkspaceTree(workspaceUuid?: string): Promise<IDMT_WorkspaceTreeItem | undefined>;
```

## Parameters

<table><thead><tr><th>

Parameter

</th><th>

Type

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

workspaceUuid

</td><td>

string

</td><td>

_(Optional)_ 工作区 UUID，如若不指定，则默认为当前工作区

</td></tr>
</tbody></table>

## Returns

Promise&lt;[IDMT\_WorkspaceTreeItem](../interfaces/IDMT_WorkspaceTreeItem.md) \| undefined&gt;

工作区树的根节点，获取失败时返回 `undefined`

## Remarks

返回指定工作区下的完整层级结构：工作区包含团队，团队与文件夹均包含直接归属的工程，文件夹按层级嵌套

\*\*工程最后修改时间\*\*：工程节点的 `lastModifiedAt` 字段在不同运行环境下语义有区别，详见 [lastModifiedAt](../interfaces/IDMT_ProjectItem.md)

\*\*工程树异步更新\*\*：创建、修改、删除、复制或移动文档后读取得到旧数据时，先调用 [waitForReady](./DMT_Project.md) 等待后重试

未指定 `workspaceUuid` 时以当前工作区为准

- 工程节点类型由 [IDMT\_ProjectItem](../interfaces/IDMT_ProjectItem.md) 收窄为 [IDMT\_WorkspaceTreeProjectItem](../types/IDMT_WorkspaceTreeProjectItem.md)<!-- -->： 不再包含 `data` / `description` / `collaborationMode`<!-- -->，读取 `team.projects[i].data` 等字段的代码升级后将编译失败， 需改用 [getCurrentProjectInfo](./DMT_Project.md) 按工程获取文档数据 - 本接口在此版本之前为设计阶段占位实现（始终返回 `undefined`<!-- -->），不存在依赖旧形状的已发布调用路径 ADD since EDA v4.1.117

### toggletoworkspace

# DMT\_Workspace.toggleToWorkspace() method

Switch to workspace

## Signature

```typescript
function toggleToWorkspace(workspaceUuid?: string): Promise<boolean>;
```

## Parameters

<table><thead><tr><th>

Parameter

</th><th>

Type

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

workspaceUuid

</td><td>

string

</td><td>

_(Optional)_ Workspace UUID. If not specified, it will switch to the personal workspace

</td></tr>
</tbody></table>

## Returns

Promise&lt;boolean&gt;

Whether the switch operation was successful

## Example

```javascript
// 1. 记录切换前的工作区（演示结束后切回，恢复现场）
const before = await eda.dmt_Workspace.getCurrentWorkspaceInfo();

// 2. 获取所有工作区，选一个非当前的作为切换目标；只有当前一个时切换自身
const workspaces = await eda.dmt_Workspace.getAllWorkspacesInfo();
const target = workspaces.find(ws => ws.uuid !== before.uuid) || before;

// 3. 切换到目标工作区
const toggled = await eda.dmt_Workspace.toggleToWorkspace(target.uuid);
console.log('切换是否成功：', toggled);

// 4. 回读当前工作区，确认已切换到目标
const now = await eda.dmt_Workspace.getCurrentWorkspaceInfo();
console.log('切换后工作区：', now.name, 'uuid:', now.uuid);

// 5. 切回原工作区，恢复现场
const restored = await eda.dmt_Workspace.toggleToWorkspace(before.uuid);
console.log('切回是否成功：', restored);
```
