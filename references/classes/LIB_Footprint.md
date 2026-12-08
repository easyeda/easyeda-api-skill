# LIB\_Footprint class

Comprehensive library / footprint class

## Signature

```typescript
class LIB_Footprint
```

## Methods

<table><thead><tr><th>

Method

</th><th>

Modifiers

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

[copy(footprintUuid, libraryUuid, targetLibraryUuid, targetClassification, newFootprintName)](./LIB_Footprint.md)

</td><td>

</td><td>

**_(BETA)_** Copy Footprint

</td></tr>
<tr><td>

[create(libraryUuid, footprintName, classification, description, otherProperty, model3D)](./LIB_Footprint.md)

</td><td>

</td><td>

**_(BETA)_** Create Footprint

</td></tr>
<tr><td>

[delete(footprintUuid, libraryUuid)](./LIB_Footprint.md)

</td><td>

</td><td>

**_(BETA)_** Delete Footprint

</td></tr>
<tr><td>

[generateFootprintByWizard(params)](./LIB_Footprint.md)

</td><td>

</td><td>

**_(BETA)_** 通过向导生成封装

</td></tr>
<tr><td>

[get(footprintUuid, libraryUuid)](./LIB_Footprint.md)

</td><td>

</td><td>

**_(BETA)_** Get all properties of the footprint

</td></tr>
<tr><td>

[getDocumentSource(footprintUuid, libraryUuid)](./LIB_Footprint.md)

</td><td>

</td><td>

**_(BETA)_** 获取封装的文档源码

</td></tr>
<tr><td>

[getGeometry(footprintUuid, libraryUuid)](./LIB_Footprint.md)

</td><td>

</td><td>

**_(BETA)_** 获取封装的几何信息

 cli - 一次调用拿到全部焊盘的位置、尺寸、层与包围盒，可在写入 PCB 前完成摆放与间距校验

</td></tr>
<tr><td>

[getRenderImage(source)](./LIB_Footprint.md)

</td><td>

</td><td>

**_(BETA)_** Get the footprint render image

</td></tr>
<tr><td>

[modify(footprintUuid, libraryUuid, footprintName, classification, description, otherProperty, model3D)](./LIB_Footprint.md)

</td><td>

</td><td>

**_(BETA)_** Modify Footprint

</td></tr>
<tr><td>

[openInEditor(footprintUuid, libraryUuid, splitScreenId)](./LIB_Footprint.md)

</td><td>

</td><td>

**_(BETA)_** Open in the editor document

</td></tr>
<tr><td>

[search(key, libraryUuid, classification, itemsOfPage, page)](./LIB_Footprint.md)

</td><td>

</td><td>

**_(BETA)_** Search footprint

</td></tr>
<tr><td>

[searchByProperties(properties, libraryUuid)](./LIB_Footprint.md)

</td><td>

</td><td>

**_(BETA)_** Search footprints precisely by properties

</td></tr>
<tr><td>

[updateDocumentSource(footprintUuid, libraryUuid, documentSource)](./LIB_Footprint.md)

</td><td>

</td><td>

**_(BETA)_** Update the document source code of the footprint

</td></tr>
</tbody></table>

---

## Method Details

### copy

# LIB\_Footprint.copy() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Copy Footprint

## Signature

```typescript
function copy(
	footprintUuid: string,
	libraryUuid: string,
	targetLibraryUuid: string,
	targetClassification?: ILIB_ClassificationIndex | Array<string>,
	newFootprintName?: string,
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

footprintUuid

</td><td>

string

</td><td>

Footprint UUID

</td></tr>
<tr><td>

libraryUuid

</td><td>

string

</td><td>

Library UUID, you can use [LIB\_LibrariesList](./LIB_LibrariesList.md) APIs in

</td></tr>
<tr><td>

targetLibraryUuid

</td><td>

string

</td><td>

Target library UUID

</td></tr>
<tr><td>

targetClassification

</td><td>

[ILIB\_ClassificationIndex](../interfaces/ILIB_ClassificationIndex.md) \| Array&lt;string&gt;

</td><td>

_(Optional)_ Classification in the target library

</td></tr>
<tr><td>

newFootprintName

</td><td>

string

</td><td>

_(Optional)_ New footprint name. If a footprint with the same name exists in the target library, the copy will fail

</td></tr>
</tbody></table>

## Returns

Promise&lt;string \| undefined&gt;

UUID of the new footprint in the target library

## Example

```javascript
// 1. 搜索系统库，取一个封装作为复制来源
const [source] = await eda.lib_Footprint.search('0402', undefined, undefined, 1, 1);

// 2. 获取个人库 UUID
const targetLibraryUuid = await eda.lib_LibrariesList.getPersonalLibraryUuid();

// 3. 从系统库复制到个人库，指定新名称避免同名冲突（分类传 [] = 不分类）
const newName = `嘉立创示例_封装副本_${Date.now()}`;
const copiedUuid = await eda.lib_Footprint.copy(
	source.uuid,
	source.libraryUuid,
	targetLibraryUuid,
	[],
	newName
);

// 创建类保留现场（副本留在个人库中供观察）

console.log('sourceUuid:', source.uuid);
console.log('copiedUuid:', copiedUuid);
console.log('newName:', newName);
```

### create

# LIB\_Footprint.create() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Create Footprint

## Signature

```typescript
function create(
	libraryUuid: string,
	footprintName: string,
	classification?: ILIB_ClassificationIndex | Array<string>,
	description?: string,
	otherProperty?: Record<string, boolean | number | string | undefined>,
	model3D?: ILIB_FootprintModel3D,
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

libraryUuid

</td><td>

string

</td><td>

Library UUID, you can use [LIB\_LibrariesList](./LIB_LibrariesList.md) APIs in

</td></tr>
<tr><td>

footprintName

</td><td>

string

</td><td>

Footprint name

</td></tr>
<tr><td>

classification

</td><td>

[ILIB\_ClassificationIndex](../interfaces/ILIB_ClassificationIndex.md) \| Array&lt;string&gt;

</td><td>

_(Optional)_ Classification

</td></tr>
<tr><td>

description

</td><td>

string

</td><td>

_(Optional)_ Description

</td></tr>
<tr><td>

otherProperty

</td><td>

Record&lt;string, boolean \| number \| string \| undefined&gt;

</td><td>

_(Optional)_ 其它属性

</td></tr>
<tr><td>

model3D

</td><td>

[ILIB\_FootprintModel3D](../interfaces/ILIB_FootprintModel3D.md)

</td><td>

_(Optional)_ 关联 3D 模型（[ILIB\_FootprintModel3D](../interfaces/ILIB_FootprintModel3D.md)<!-- -->） ADD since EDA v4.1.22

</td></tr>
</tbody></table>

## Returns

Promise&lt;string \| undefined&gt;

Footprint UUID

## Example

```javascript
// 1. 获取个人库 UUID
const libraryUuid = await eda.lib_LibrariesList.getPersonalLibraryUuid();

// 2. 创建封装（分类传 [] = 不分类）
const footprintName = `嘉立创示例_新封装_${Date.now()}`;
const footprintUuid = await eda.lib_Footprint.create(libraryUuid, footprintName, [], '示例封装描述');

// 创建类保留现场（新封装留在个人库中供观察）

console.log('footprintUuid:', footprintUuid);
console.log('footprintName:', footprintName);
```

### delete

# LIB\_Footprint.delete() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Delete Footprint

## Signature

```typescript
function delete(footprintUuid: string, libraryUuid: string): Promise<boolean | undefined>;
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

footprintUuid

</td><td>

string

</td><td>

Footprint UUID

</td></tr>
<tr><td>

libraryUuid

</td><td>

string

</td><td>

Library UUID, you can use [LIB\_LibrariesList](./LIB_LibrariesList.md) APIs in

</td></tr>
</tbody></table>

## Returns

Promise&lt;boolean \| undefined&gt;

Whether the operation is successful

## Example

```javascript
// 1. 获取个人库 UUID 并新建删除对象
const libraryUuid = await eda.lib_LibrariesList.getPersonalLibraryUuid();
const footprintUuid = await eda.lib_Footprint.create(
	libraryUuid,
	`嘉立创示例_待删除封装_${Date.now()}`,
	[]
);

// 2. 删除该封装
const deleted = await eda.lib_Footprint.delete(footprintUuid, libraryUuid);

console.log('footprintUuid:', footprintUuid);
console.log('deleted:', deleted);
```

### generatefootprintbywizard

# LIB\_Footprint.generateFootprintByWizard() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

通过向导生成封装

## Signature

```typescript
function generateFootprintByWizard(params: TLIB_FootprintWizardParams): Promise<boolean>;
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

params

</td><td>

[TLIB\_FootprintWizardParams](../types/TLIB_FootprintWizardParams.md)

</td><td>

封装向导参数，按 `type` 传入对应封装向导类型的字段

</td></tr>
</tbody></table>

## Returns

Promise&lt;boolean&gt;

是否成功生成封装

## Remarks

需要当前激活的编辑页是封装编辑页；所有尺寸的单位为毫米

调用会先清空画布上的图元（保留带关键字的属性文本），再按参数创建，存在数据丢失风险；清空与创建记为一次历史，可一次撤回

未传入的字段使用该封装向导类型的默认值；不在封装编辑页或参数不合法时返回 `false`

画布存在锁定图元（且未保存过「不再询问」）或元件删除确认时，生成会推迟到用户在确认框点确认之后：此时仍返回 `false`<!-- -->，用户确认后仍会执行生成。即 `false` 表示「本次同步未完成」，不保证画布未被改动；需要确定结果时请在返回后检查画布内容再决定是否重试

入参边界，超出即返回 `false`<!-- -->：

- `pins` 为 `1`<!-- -->\~`2000` 的整数 - `rowsPins` / `columnsPins` 各为 `1`<!-- -->\~`200` 的整数，且乘积不超过 `10000` - 所有长度字段为 `0`<!-- -->\~`10000`<!-- -->（毫米） - 尺寸数组长度不超过 `8` - `footprintName` 为 `0`<!-- -->\~`255` 字符，不含控制字符（空串视同未传） ADD since EDA v4.1.109

### get

# LIB\_Footprint.get() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Get all properties of the footprint

## Signature

```typescript
function get(footprintUuid: string, libraryUuid?: string): Promise<ILIB_FootprintItem | undefined>;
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

footprintUuid

</td><td>

string

</td><td>

Footprint UUID

</td></tr>
<tr><td>

libraryUuid

</td><td>

string

</td><td>

_(Optional)_ Library UUID, default is system library, you can use [LIB\_LibrariesList](./LIB_LibrariesList.md) APIs in

</td></tr>
</tbody></table>

## Returns

Promise&lt;[ILIB\_FootprintItem](../interfaces/ILIB_FootprintItem.md) \| undefined&gt;

Footprint property

### getdocumentsource

# LIB\_Footprint.getDocumentSource() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

获取封装的文档源码

## Signature

```typescript
function getDocumentSource(
	footprintUuid: string,
	libraryUuid?: string,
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

footprintUuid

</td><td>

string

</td><td>

封装 UUID

</td></tr>
<tr><td>

libraryUuid

</td><td>

string

</td><td>

_(Optional)_ 库 UUID，默认为系统库，可以使用 [LIB\_LibrariesList](./LIB_LibrariesList.md) 内的接口获取

</td></tr>
</tbody></table>

## Returns

Promise&lt;string \| undefined&gt;

封装的 3.0 文档源码（efoo JSON 字符串），获取失败返回 `undefined`

## Remarks

与 [LIB\_Footprint.updateDocumentSource()](./LIB_Footprint.md) 对称的读取接口；返回 \*\*3.0 格式\*\*（efoo）的封装源数据， 可直接用于组装 PCB 源数据（如 AI 生成 eprj3 工程）。

支持工程库 / 非工程库（系统库 / 个人库 / 扩展库）： - 工程库：从当前打开的工程 worker 读取（含未保存内容）； - 非工程库：从 lib.worker 读取（含未保存内容），worker 无缓存时回退网络获取， 自动处理 `history_uuid`<!-- -->（历史版本）、`dataStrId`<!-- -->（远程存储）与 2.0 → 3.0 格式转换。

获取失败（如库条目不存在）将返回 `undefined`

### getgeometry

# LIB\_Footprint.getGeometry() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

获取封装的几何信息

 cli - 一次调用拿到全部焊盘的位置、尺寸、层与包围盒，可在写入 PCB 前完成摆放与间距校验

## Signature

```typescript
function getGeometry(
	footprintUuid: string,
	libraryUuid: string,
): Promise<ILIB_FootprintGeometry | undefined>;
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

footprintUuid

</td><td>

string

</td><td>

封装 UUID

</td></tr>
<tr><td>

libraryUuid

</td><td>

string

</td><td>

库 UUID，必传；`'project'` 表示当前工程的工程库，可用 [LIB\_LibrariesList](./LIB_LibrariesList.md) 内的接口获取

</td></tr>
</tbody></table>

## Returns

Promise&lt;[ILIB\_FootprintGeometry](../interfaces/ILIB_FootprintGeometry.md) \| undefined&gt;

封装几何信息，获取失败返回 `undefined`

## Exceptions

UUID 缺失或不是非空字符串时抛出 `INVALID_PARAM`

## Remarks

返回封装的本体 / 整体包围盒，以及全部焊盘的位置、尺寸、层与各自包围盒， 供外部布局器与自动布线器在写入 PCB 前完成摆放、间距校验与路径规划

与 [LIB\_Footprint.getDocumentSource()](./LIB_Footprint.md) 的区别：本接口直接给出结构化几何，调用方无需解析封装源码

`libraryUuid` 必传，传 `'project'` 表示当前打开工程的工程库

收藏库与扩展库暂不支持；获取失败（库条目不存在、工程未打开、库不可用）时返回 `undefined`<!-- -->，不抛异常 ADD since EDA v4.1.91

### getrenderimage

# LIB\_Footprint.getRenderImage() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Get the footprint render image

## Signature

```typescript
function getRenderImage(source: ILIB_FootprintRenderImageSource): Promise<Blob | undefined>;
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

source

</td><td>

[ILIB\_FootprintRenderImageSource](../interfaces/ILIB_FootprintRenderImageSource.md)

</td><td>

封装索引（[ILIB\_FootprintRenderImageSource](../interfaces/ILIB_FootprintRenderImageSource.md)<!-- -->）：封装 UUID 与所属库 UUID

</td></tr>
</tbody></table>

## Returns

Promise&lt;Blob \| undefined&gt;

Footprint render image

## Example

```javascript
// 1. 搜索系统库，取一个封装作为渲染来源
const [source] = await eda.lib_Footprint.search('0402', undefined, undefined, 1, 1);

// 2. 获取渲染图（PNG Blob）
const blob = await eda.lib_Footprint.getRenderImage({
	footprintUuid: source.uuid,
	libraryUuid: source.libraryUuid,
});

// 3. Blob 可转成 URL 直接展示：URL.createObjectURL(blob)
console.log('sourceName:', source.name);
console.log('imageSize:', blob.size);
console.log('imageType:', blob.type);
```

### modify

# LIB\_Footprint.modify() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Modify Footprint

## Signature

```typescript
function modify(
	footprintUuid: string,
	libraryUuid: string,
	footprintName?: string,
	classification?: ILIB_ClassificationIndex | Array<string> | null,
	description?: string | null,
	otherProperty?: Record<string, boolean | number | string | undefined | null>,
	model3D?: ILIB_FootprintModel3D,
): Promise<boolean>;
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

footprintUuid

</td><td>

string

</td><td>

Footprint UUID

</td></tr>
<tr><td>

libraryUuid

</td><td>

string

</td><td>

Library UUID, you can use [LIB\_LibrariesList](./LIB_LibrariesList.md) APIs in

</td></tr>
<tr><td>

footprintName

</td><td>

string

</td><td>

_(Optional)_ Footprint name

</td></tr>
<tr><td>

classification

</td><td>

[ILIB\_ClassificationIndex](../interfaces/ILIB_ClassificationIndex.md) \| Array&lt;string&gt; \| null

</td><td>

_(Optional)_ Classification

</td></tr>
<tr><td>

description

</td><td>

string \| null

</td><td>

_(Optional)_ Description

</td></tr>
<tr><td>

otherProperty

</td><td>

Record&lt;string, boolean \| number \| string \| undefined \| null&gt;

</td><td>

_(Optional)_ 其它属性，如希望清除某些属性，则将其的值设置为 `null`

</td></tr>
<tr><td>

model3D

</td><td>

[ILIB\_FootprintModel3D](../interfaces/ILIB_FootprintModel3D.md)

</td><td>

_(Optional)_ 关联 3D 模型（[ILIB\_FootprintModel3D](../interfaces/ILIB_FootprintModel3D.md)<!-- -->） ADD since v4.1.22

</td></tr>
</tbody></table>

## Returns

Promise&lt;boolean&gt;

Whether the operation is successful

## Remarks

If you want to clear certain properties, set their values to `null`

## Example

```javascript
// 1. 获取个人库 UUID 并新建修改对象
const libraryUuid = await eda.lib_LibrariesList.getPersonalLibraryUuid();
const footprintUuid = await eda.lib_Footprint.create(
	libraryUuid,
	`嘉立创示例_封装修改前_${Date.now()}`,
	[],
	'修改前的描述'
);

// 2. 修改名称和描述（分类保持不变传 []）
const newName = `嘉立创示例_封装修改后_${Date.now()}`;
const modified = await eda.lib_Footprint.modify(footprintUuid, libraryUuid, newName, [], '修改后的描述');

// 修改类保留现场

console.log('footprintUuid:', footprintUuid);
console.log('modified:', modified);
console.log('newName:', newName);
```

### openineditor

# LIB\_Footprint.openInEditor() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Open in the editor document

## Signature

```typescript
function openInEditor(
	footprintUuid: string,
	libraryUuid: string,
	splitScreenId?: string,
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

footprintUuid

</td><td>

string

</td><td>

Footprint UUID

</td></tr>
<tr><td>

libraryUuid

</td><td>

string

</td><td>

Library UUID, you can use [LIB\_LibrariesList](./LIB_LibrariesList.md) APIs in

</td></tr>
<tr><td>

splitScreenId

</td><td>

string

</td><td>

_(Optional)_ Split screen ID. If not filled in, it opens in the split screen with the last input focus by default. It can be obtained using the APIs in [DMT\_EditorControl](./DMT_EditorControl.md)

</td></tr>
</tbody></table>

## Returns

Promise&lt;string \| undefined&gt;

Tab ID, corresponding to [IDMT\_EditorTabItem.tabId](../interfaces/IDMT_EditorTabItem.md)<!-- -->. You can use [DMT\_EditorControl.getSplitScreenIdByTabId()](./DMT_EditorControl.md) to get the split screen ID

## Example

```javascript
// 1. 获取个人库 UUID 并新建封装
const libraryUuid = await eda.lib_LibrariesList.getPersonalLibraryUuid();
const footprintUuid = await eda.lib_Footprint.create(
	libraryUuid,
	`嘉立创示例_编辑封装_${Date.now()}`,
	[]
);

// 2. 在编辑器中打开该封装，返回标签页 ID（uuid@libraryUuid 格式）
const tabId = await eda.lib_Footprint.openInEditor(footprintUuid, libraryUuid);

// 打开后保留现场（编辑器停留在新封装页供观察；不需要时可传 tabId 给
// dmt_EditorControl.closeDocument 关闭）

console.log('footprintUuid:', footprintUuid);
console.log('tabId:', tabId);
```

### search

# LIB\_Footprint.search() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Search footprint

## Signature

```typescript
function search(
	key: string,
	libraryUuid?: string,
	classification?: ILIB_ClassificationIndex | Array<string>,
	itemsOfPage?: number,
	page?: number,
): Promise<Array<ILIB_FootprintSearchItem>>;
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

key

</td><td>

string

</td><td>

Search keyword

</td></tr>
<tr><td>

libraryUuid

</td><td>

string

</td><td>

_(Optional)_ Library UUID, default is system library, you can use [LIB\_LibrariesList](./LIB_LibrariesList.md) APIs in

</td></tr>
<tr><td>

classification

</td><td>

[ILIB\_ClassificationIndex](../interfaces/ILIB_ClassificationIndex.md) \| Array&lt;string&gt;

</td><td>

_(Optional)_ Classification, defaults to all

</td></tr>
<tr><td>

itemsOfPage

</td><td>

number

</td><td>

_(Optional)_ Number of search results per page

</td></tr>
<tr><td>

page

</td><td>

number

</td><td>

_(Optional)_ Page count

</td></tr>
</tbody></table>

## Returns

Promise&lt;Array&lt;[ILIB\_FootprintSearchItem](../interfaces/ILIB_FootprintSearchItem.md)<!-- -->&gt;&gt;

List of searched footprint properties

## Remarks

客户端冷启动后约 2 秒内库列表仍在初始化，此时本接口抛 `DOCUMENT_NOT_READY`<!-- -->；请稍后重试

## Example

```javascript
// 1. 按关键字搜索系统库中的封装，每页 5 条
const results = await eda.lib_Footprint.search('0402', undefined, undefined, 5, 1);

// 2. 输出搜索结果
console.log('count:', results.length);
results.forEach((item, i) => {
	console.log(`[${i}] name:`, item.name, 'uuid:', item.uuid, 'libraryUuid:', item.libraryUuid);
});
```

### searchbyproperties

# LIB\_Footprint.searchByProperties() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Search footprints precisely by properties

## Signature

```typescript
function searchByProperties(
	properties: ILIB_FootprintPropertiesForSearch,
	libraryUuid?: string,
): Promise<Array<ILIB_FootprintSearchItem>>;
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

properties

</td><td>

[ILIB\_FootprintPropertiesForSearch](../interfaces/ILIB_FootprintPropertiesForSearch.md)

</td><td>

Property

</td></tr>
<tr><td>

libraryUuid

</td><td>

string

</td><td>

_(Optional)_ Library UUID, default is system library, you can use [LIB\_LibrariesList](./LIB_LibrariesList.md) APIs in

</td></tr>
</tbody></table>

## Returns

Promise&lt;Array&lt;[ILIB\_FootprintSearchItem](../interfaces/ILIB_FootprintSearchItem.md)<!-- -->&gt;&gt;

List of searched footprint properties

## Remarks

该接口暂时不支持工程库的精确搜索

## Example

```javascript
// 1. 按名称精确搜索（官方属性集合目前仅支持 name）
// 当前版本该接口不稳定：可能抛错，也可能正常返回 undefined，两种都要兼容
let results;
try {
	results = await eda.lib_Footprint.searchByProperties({ name: '0402' });
}
catch (e) {
	console.log('当前版本按 name 搜索抛错：', e.message);
}
if (!Array.isArray(results))
	results = [];

// 2. 输出搜索结果
console.log('count:', results.length);
results.forEach((item, i) => {
	console.log(`[${i}] name:`, item.name, 'uuid:', item.uuid, 'libraryUuid:', item.libraryUuid);
});
```

### updatedocumentsource

# LIB\_Footprint.updateDocumentSource() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Update the document source code of the footprint

## Signature

```typescript
function updateDocumentSource(
	footprintUuid: string,
	libraryUuid: string,
	documentSource: string,
): Promise<boolean | undefined>;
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

footprintUuid

</td><td>

string

</td><td>

Footprint UUID

</td></tr>
<tr><td>

libraryUuid

</td><td>

string

</td><td>

Library UUID, you can use [LIB\_LibrariesList](./LIB_LibrariesList.md) APIs in

</td></tr>
<tr><td>

documentSource

</td><td>

string

</td><td>

Document source code

</td></tr>
</tbody></table>

## Returns

Promise&lt;boolean \| undefined&gt;

Whether the update is successful

## Example

```javascript
// 1. 获取个人库 UUID 并新建封装
const libraryUuid = await eda.lib_LibrariesList.getPersonalLibraryUuid();
const footprintUuid = await eda.lib_Footprint.create(
	libraryUuid,
	`嘉立创示例_源码封装_${Date.now()}`,
	[]
);

// 2. 在编辑器中打开封装，等待文档加载完成
const tabId = await eda.lib_Footprint.openInEditor(footprintUuid, libraryUuid);
await new Promise(r => setTimeout(r, 1500));

// 3. 读取当前打开封装的文档源码
const documentSource = await eda.sys_FileManager.getDocumentSource();

// 4. 把源码写回库中的封装（此处原样写回；实际使用时可先改写 documentSource）
const updated = await eda.lib_Footprint.updateDocumentSource(footprintUuid, libraryUuid, documentSource);

// 5. 关闭编辑器标签页（封装本体保留在库中）
await eda.dmt_EditorControl.closeDocument(tabId);

// 修改类保留现场

console.log('footprintUuid:', footprintUuid);
console.log('sourceLength:', documentSource.length);
console.log('updated:', updated);
```
