# LIB\_LibrariesList class

Comprehensive library / library list class

## Signature

```typescript
class LIB_LibrariesList
```

## Remarks

All APIs here are based on the current workspace environment of the editor. To switch to another workspace, use the [DMT\_Workspace.toggleToWorkspace()](./DMT_Workspace.md) API

## Methods

<table><thead><tr><th>

Method

</th><th>

Modifiers

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

[getAllLibrariesList()](./LIB_LibrariesList.md)

</td><td>

</td><td>

Get the list of all libraries

</td></tr>
<tr><td>

[getFavoriteLibraryUuid()](./LIB_LibrariesList.md)

</td><td>

</td><td>

Get the UUID of the favorite library

</td></tr>
<tr><td>

[getLibrariesReadyState()](./LIB_LibrariesList.md)

</td><td>

</td><td>

**_(BETA)_** 获取库列表的就绪状态

</td></tr>
<tr><td>

[getPersonalLibraryUuid()](./LIB_LibrariesList.md)

</td><td>

</td><td>

Get the UUID of the personal library

</td></tr>
<tr><td>

[getProjectLibraryUuid()](./LIB_LibrariesList.md)

</td><td>

</td><td>

Get the UUID of the project library

</td></tr>
<tr><td>

[getSystemLibraryUuid()](./LIB_LibrariesList.md)

</td><td>

</td><td>

Get the UUID of the system library

</td></tr>
<tr><td>

[registerExtendLibrary(title, libraryFunctions, props)](./LIB_LibrariesList.md)

</td><td>

</td><td>

**_(BETA)_** Register an external library

</td></tr>
</tbody></table>

---

## Method Details

### getalllibrarieslist

# LIB\_LibrariesList.getAllLibrariesList() method

Get the list of all libraries

## Signature

```typescript
function getAllLibrariesList(): Promise<Array<ILIB_LibraryInfo>>;
```

## Returns

Promise&lt;Array&lt;[ILIB\_LibraryInfo](../interfaces/ILIB_LibraryInfo.md)<!-- -->&gt;&gt;

Library information list

## Remarks

This does not get the information of the system library, personal library, project library, or favorite library. To get their information, use the [getSystemLibraryUuid](./LIB_LibrariesList.md)<!-- -->, [getPersonalLibraryUuid](./LIB_LibrariesList.md)<!-- -->, [getProjectLibraryUuid](./LIB_LibrariesList.md)<!-- -->, and [getFavoriteLibraryUuid](./LIB_LibrariesList.md) APIs

## Example

```javascript
// 1. 获取所有库的列表
const libraries = await eda.lib_LibrariesList.getAllLibrariesList();

// 2. 输出库数量及每个库的名称、UUID
console.log('count:', libraries.length);
libraries.forEach((lib, i) => {
	console.log(`[${i}] name:`, lib.name, 'uuid:', lib.uuid);
});
```

### getfavoritelibraryuuid

# LIB\_LibrariesList.getFavoriteLibraryUuid() method

Get the UUID of the favorite library

## Signature

```typescript
function getFavoriteLibraryUuid(): Promise<string | undefined>;
```

## Returns

Promise&lt;string \| undefined&gt;

UUID of the favorite library

## Remarks

It will get the UUID of the favorite library under the current editor workspace

### getlibrariesreadystate

# LIB\_LibrariesList.getLibrariesReadyState() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

获取库列表的就绪状态

## Signature

```typescript
function getLibrariesReadyState(): Promise<ELIB_LibrariesReadyState>;
```

## Returns

Promise&lt;[ELIB\_LibrariesReadyState](../enums/ELIB_LibrariesReadyState.md)<!-- -->&gt;

库列表的就绪状态；未知异常一律返回 `NOT_READY`

## Remarks

客户端冷启动后约 2 秒内本地库列表仍在异步构建，这期间的检索类接口会抛 `DOCUMENT_NOT_READY`<!-- -->； 需要连续执行多次检索时，可先调用本接口确认已就绪，避免每轮都靠异常兜底

\*\*探针判据\*\*：`getSystemLibraryUuid` 的返回类型是 `Promise<string | undefined>`<!-- -->，库信息读不到时是\*\*返回空值\*\*而不是抛错 （参见 [getAllLibrariesList](./LIB_LibrariesList.md) 的既有说明：全离线 / 半离线模式下获取系统库、 工程库 UUID 的接口也拿不到信息）。因此必须同时判「是否抛错」与「返回是否非空」， 只看抛错会在冷启动窗口内恒返回 `READY`<!-- -->，与该接口「宁可多等一轮也不给假阳性」的设计意图相反。

已知局限：全离线环境本就没有系统库，此时本接口也会返回 `NOT_READY`<!-- -->。这是刻意的保守选择 —— 该环境下 `lib_*.search` 本身也不可用，返回 `NOT_READY` 比谎报 `READY` 更贴近事实。

本接口自身恒成功返回，不会因为库列表未就绪而抛错

### getpersonallibraryuuid

# LIB\_LibrariesList.getPersonalLibraryUuid() method

Get the UUID of the personal library

## Signature

```typescript
function getPersonalLibraryUuid(): Promise<string | undefined>;
```

## Returns

Promise&lt;string \| undefined&gt;

UUID of the personal library

## Remarks

It will get the UUID of the personal library under the current editor workspace. In the private deployment environment, the personal library does not exist, and this API will always return `undefined`

### getprojectlibraryuuid

# LIB\_LibrariesList.getProjectLibraryUuid() method

Get the UUID of the project library

## Signature

```typescript
function getProjectLibraryUuid(): Promise<string | undefined>;
```

## Returns

Promise&lt;string \| undefined&gt;

UUID of the project library

## Remarks

Calling it without an open project will return `undefined`

### getsystemlibraryuuid

# LIB\_LibrariesList.getSystemLibraryUuid() method

Get the UUID of the system library

## Signature

```typescript
function getSystemLibraryUuid(): Promise<string | undefined>;
```

## Returns

Promise&lt;string \| undefined&gt;

UUID of the system library

### registerextendlibrary

# LIB\_LibrariesList.registerExtendLibrary() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Register an external library

## Signature

```typescript
function registerExtendLibrary(
	title: string,
	libraryFunctions: ILIB_RegisterExtendLibraryFunctions,
	props?: ILIB_RegisterExtendLibraryProps,
): Promise<string | undefined>;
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

title

</td><td>

string

</td><td>

Title

</td></tr>
<tr><td>

libraryFunctions

</td><td>

[ILIB\_RegisterExtendLibraryFunctions](../interfaces/ILIB_RegisterExtendLibraryFunctions.md)

</td><td>

库方法（[ILIB\_RegisterExtendLibraryFunctions](../interfaces/ILIB_RegisterExtendLibraryFunctions.md)<!-- -->）：按资源类型提供器件、符号、封装、复用模块与 3D 模型的外部库实现

</td></tr>
<tr><td>

props

</td><td>

[ILIB\_RegisterExtendLibraryProps](../interfaces/ILIB_RegisterExtendLibraryProps.md)

</td><td>

_(Optional)_ 附加配置，如 [saveAs](../interfaces/ILIB_RegisterExtendLibraryProps.md) 可分别控制器件、符号、封装等资源是否允许另存为（缺省均允许）

</td></tr>
</tbody></table>

## Returns

Promise&lt;string \| undefined&gt;

Library UUID

## Remarks

Note: This API is only valid for extensions. Calling it in a standalone script environment will always `throw Error`

## Example

注册外部库并挂载符号类型资源：

```javascript
// 1. 实现外部库的符号数据回调（真实场景中在此对接自己的数据源）
const symbolFunctions = {
	// 分类树：库面板左侧的分类目录
	getClassificationTree: async () => [
		{ name: '电阻', uuid: 'resistor' },
		{ name: '电容', uuid: 'capacitor' }
	],
	// 列表搜索：响应用户的关键字搜索与分页，返回分页结构
	getList: async (props) => {
		const all = [{ uuid: 'demo_0402', title: '示例符号 0402' }];
		return {
			count: all.length,
			lists: all,
			page: props.page || 1,
			pageSize: props.pageSize || 10,
			totalPage: 1
		};
	},
	// 详情：用户选中条目后获取完整信息
	getDetail: async (uuid) => {
		return { uuid, title: '示例符号 0402' };
	}
};

// 2. 以指定标题注册外部库，挂载符号类型资源
const libUuid = await eda.lib_LibrariesList.registerExtendLibrary('嘉立创示例_外部库', {
	symbol: symbolFunctions
});

// 3. 输出注册结果，库面板中即可看到「嘉立创示例_外部库」
console.log('libUuid:', libUuid);
```
注册外部库并分别控制各资源类型是否允许另存为（器件允许、符号与封装禁止，缺省的 cbb/model3d 视为允许）：

```javascript
const libUuid = await eda.lib_LibrariesList.registerExtendLibrary(
	'嘉立创示例_外部库_另存为控制',
	{ device: deviceFunctions, symbol: symbolFunctions, footprint: footprintFunctions },
	{
		saveAs: {
			device: true,
			symbol: false,
			footprint: false,
		},
	}
);
console.log('libUuid:', libUuid);
```
