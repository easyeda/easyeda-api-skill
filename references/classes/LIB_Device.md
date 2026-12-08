# LIB\_Device class

Comprehensive library / device class

## Signature

```typescript
class LIB_Device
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

[batchSearchDevices(options)](./LIB_Device.md)

</td><td>

</td><td>

**_(BETA)_** 批量模糊搜索器件并直接返回详情

</td></tr>
<tr><td>

[copy(deviceUuid, libraryUuid, targetLibraryUuid, targetClassification, newDeviceName)](./LIB_Device.md)

</td><td>

</td><td>

**_(BETA)_** Copy Device

</td></tr>
<tr><td>

[create(libraryUuid, deviceName, classification, association, description, property)](./LIB_Device.md)

</td><td>

</td><td>

**_(BETA)_** Create Device

</td></tr>
<tr><td>

[delete(deviceUuid, libraryUuid)](./LIB_Device.md)

</td><td>

</td><td>

**_(BETA)_** Delete Device

</td></tr>
<tr><td>

[get(deviceUuid, libraryUuid)](./LIB_Device.md)

</td><td>

</td><td>

**_(BETA)_** Get all properties of the device

</td></tr>
<tr><td>

[getByLcscIds(lcscIds, libraryUuid, allowMultiMatch)](./LIB_Device.md)

</td><td>

</td><td>

**_(BETA)_** Get a device using an LCSC C number

</td></tr>
<tr><td>

[getByLcscIds(lcscIds, libraryUuid, allowMultiMatch)](./LIB_Device.md)

</td><td>

</td><td>

**_(BETA)_** Batch get devices using LCSC C numbers

</td></tr>
<tr><td>

[modify(deviceUuid, libraryUuid, deviceName, classification, association, description, property)](./LIB_Device.md)

</td><td>

</td><td>

**_(BETA)_** Modify Device

</td></tr>
<tr><td>

[search(key, libraryUuid, classification, symbolType, itemsOfPage, page)](./LIB_Device.md)

</td><td>

</td><td>

**_(BETA)_** Search device

</td></tr>
<tr><td>

[searchByProperties(properties, libraryUuid, classification, symbolType, itemsOfPage, page)](./LIB_Device.md)

</td><td>

</td><td>

**_(BETA)_** Search devices precisely by properties

</td></tr>
</tbody></table>

---

## Method Details

### batchsearchdevices

# LIB\_Device.batchSearchDevices() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

批量模糊搜索器件并直接返回详情

## Signature

```typescript
function batchSearchDevices(
	options: ILIB_DeviceBatchSearchOptions,
): Promise<Array<ILIB_DeviceBatchSearchGroup>>;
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

options

</td><td>

[ILIB\_DeviceBatchSearchOptions](../interfaces/ILIB_DeviceBatchSearchOptions.md)

</td><td>

批量搜索参数

</td></tr>
</tbody></table>

## Returns

Promise&lt;Array&lt;[ILIB\_DeviceBatchSearchGroup](../interfaces/ILIB_DeviceBatchSearchGroup.md)<!-- -->&gt;&gt;

按搜索词分组的结果，顺序与去重后的入参顺序一致，无命中的词不出现在返回数组中

## Exceptions

[SYS\_ApiError](./SYS_ApiError.md)<!-- -->（[ESYS\_ApiErrorCode.UNSUPPORTED](../enums/ESYS_ApiErrorCode.md)<!-- -->）客户端全离线模式，或批量搜索请求失败；

[SYS\_ApiError](./SYS_ApiError.md)<!-- -->（[ESYS\_ApiErrorCode.INTERNAL\_ERROR](../enums/ESYS_ApiErrorCode.md)<!-- -->）响应结构不符合预期  cli - 一次调用拿到多个搜索词的器件详情与关联符号封装，适合 AI 自动选型

## Remarks

一次请求提交多个搜索词，每个词独立返回若干条器件详情，并直接带上关联符号与封装；相比逐词调用 [search](./LIB_Device.md) 再逐个取详情，往返次数更少，适合自动选型场景

每个搜索词独立分页，用 `offset + limit` 控制；返回值中的 `total` 是该词的真实命中总数，可据此判断是否还有下一页

搜索范围是非工程库器件，工程库器件不会被命中

关键字会做单位归一化（如 `2R2` 等价 `2.2R`<!-- -->、`10 uF` 等价 `10uF`<!-- -->），`basic` / `基础` 等词会转换为库类别过滤条件

匿名调用时仅系统库可用，传入个人库或团队库的 `uid` 不报错，直接返回空结果

客户端全离线模式下本接口不可用，调用会抛出 [SYS\_ApiError](./SYS_ApiError.md)<!-- -->（`UNSUPPORTED`<!-- -->）

本接口不读本地库列表，不受库列表初始化窗口影响

结果按搜索得分降序，不提供排序参数 ADD since EDA v4.1.103

## Example

```javascript
// 1. 一次提交多个搜索词，每个词各取前 3 条候选
const groups = await eda.lib_Device.batchSearchDevices({
	queries: [
		{ wd: '10k 0402', limit: 3 },
		{ wd: '100nF 0603', limit: 3 },
	],
});

// 2. 按搜索词读取命中结果（symbol / footprint 不可用时为 null）
groups.forEach((group) => {
	console.log('搜索词:', group.wd, '命中总数:', group.total);
	group.devices.forEach((device) => {
		console.log('  uuid:', device.uuid, '标题:', device.displayTitle);
		console.log('  符号:', device.symbol ? device.symbol.displayTitle : null);
		console.log('  封装:', device.footprint ? device.footprint.displayTitle : null);
	});
});

// 3. 某个词需要更多候选时分页取下一页
const nextPageGroups = await eda.lib_Device.batchSearchDevices({
	queries: [{ wd: '10k 0402', limit: 3, offset: 3 }],
});
console.log('第二页条数:', nextPageGroups[0]?.devices.length ?? 0);
```

### copy

# LIB\_Device.copy() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Copy Device

## Signature

```typescript
function copy(
	deviceUuid: string,
	libraryUuid: string,
	targetLibraryUuid: string,
	targetClassification?: ILIB_ClassificationIndex | Array<string>,
	newDeviceName?: string,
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

deviceUuid

</td><td>

string

</td><td>

Device UUID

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

newDeviceName

</td><td>

string

</td><td>

_(Optional)_ New device name. If a device with the same name exists in the target library, the copy will fail

</td></tr>
</tbody></table>

## Returns

Promise&lt;string \| undefined&gt;

UUID of the new device in the target library

## Example

```javascript
// 1. 获取个人库 UUID
const libraryUuid = await eda.lib_LibrariesList.getPersonalLibraryUuid();

// 2. 新建一个轻量器件作为复制来源
const sourceName = `嘉立创示例_复制源_${Date.now()}`;
const sourceUuid = await eda.lib_Device.create(libraryUuid, sourceName, [], { symbolType: 2 });

// 3. 复制到同一库，指定新名称避免同名冲突（分类传 [] = 不分类）
const newName = `嘉立创示例_复制品_${Date.now()}`;
const copiedUuid = await eda.lib_Device.copy(sourceUuid, libraryUuid, libraryUuid, [], newName);

// 创建类保留现场（原件与复制品都留在个人库中供观察）

console.log('sourceUuid:', sourceUuid);
console.log('copiedUuid:', copiedUuid);
console.log('newName:', newName);
```

### create

# LIB\_Device.create() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Create Device

## Signature

```typescript
function create(
	libraryUuid: string,
	deviceName: string,
	classification?: ILIB_ClassificationIndex | Array<string>,
	association?: ILIB_DeviceAssociation,
	description?: string,
	property?: ILIB_DeviceExtendPropertyItem,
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

deviceName

</td><td>

string

</td><td>

Device name

</td></tr>
<tr><td>

classification

</td><td>

[ILIB\_ClassificationIndex](../interfaces/ILIB_ClassificationIndex.md) \| Array&lt;string&gt;

</td><td>

_(Optional)_ Classification

</td></tr>
<tr><td>

association

</td><td>

[ILIB\_DeviceAssociation](../interfaces/ILIB_DeviceAssociation.md)

</td><td>

_(Optional)_ Associate a symbol, footprint, and image. Specifying `symbolType` creates a new symbol; if no new symbol is needed, `symbolType` does not need to be specified. However, note that if no new symbol is created and no symbol association information is specified, the device cannot be created

</td></tr>
<tr><td>

description

</td><td>

string

</td><td>

_(Optional)_ Description

</td></tr>
<tr><td>

property

</td><td>

[ILIB\_DeviceExtendPropertyItem](../interfaces/ILIB_DeviceExtendPropertyItem.md)

</td><td>

_(Optional)_ Other property, only `designator`<!-- -->, `addIntoBom`<!-- -->, `addIntoPcb` exists default value

</td></tr>
</tbody></table>

## Returns

Promise&lt;string \| undefined&gt;

Device UUID

## Example

```javascript
// 1. 获取个人库 UUID
const libraryUuid = await eda.lib_LibrariesList.getPersonalLibraryUuid();

// 2. 创建器件：新建元件符号（symbolType: 2）并设置默认属性
const deviceName = `嘉立创示例_新器件_${Date.now()}`;
const deviceUuid = await eda.lib_Device.create(
	libraryUuid,
	deviceName,
	[],
	{ symbolType: 2 },
	'示例器件描述',
	{ designator: 'R', addIntoBom: true, addIntoPcb: true }
);

// 创建类保留现场（新器件留在个人库中供观察）

console.log('deviceUuid:', deviceUuid);
console.log('deviceName:', deviceName);
```

### delete

# LIB\_Device.delete() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Delete Device

## Signature

```typescript
function delete(deviceUuid: string, libraryUuid: string): Promise<boolean | undefined>;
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

deviceUuid

</td><td>

string

</td><td>

Device UUID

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
const deviceUuid = await eda.lib_Device.create(
	libraryUuid,
	`嘉立创示例_待删除_${Date.now()}`,
	[],
	{ symbolType: 2 }
);

// 2. 删除该器件
const deleted = await eda.lib_Device.delete(deviceUuid, libraryUuid);

console.log('deviceUuid:', deviceUuid);
console.log('deleted:', deleted);
```

### get

# LIB\_Device.get() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Get all properties of the device

## Signature

```typescript
function get(deviceUuid: string, libraryUuid?: string): Promise<ILIB_DeviceItem | undefined>;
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

deviceUuid

</td><td>

string

</td><td>

Device UUID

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

Promise&lt;[ILIB\_DeviceItem](../interfaces/ILIB_DeviceItem.md) \| undefined&gt;

Device property

### getbylcscids

# LIB\_Device.getByLcscIds() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Get a device using an LCSC C number

## Signature

```typescript
function getByLcscIds<T extends boolean>(
	lcscIds: string,
	libraryUuid?: string,
	allowMultiMatch?: T,
): Promise<T extends true ? Array<ILIB_DeviceSearchItem> : ILIB_DeviceSearchItem | undefined>;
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

lcscIds

</td><td>

string

</td><td>

LCSC C number

</td></tr>
<tr><td>

libraryUuid

</td><td>

string

</td><td>

_(Optional)_ Library UUID, default is system library, you can use [LIB\_LibrariesList](./LIB_LibrariesList.md) APIs in

</td></tr>
<tr><td>

allowMultiMatch

</td><td>

T

</td><td>

_(Optional)_ Whether a single LCSC C number is allowed to match multiple results

</td></tr>
</tbody></table>

## Returns

Promise&lt;T extends true ? Array&lt;[ILIB\_DeviceSearchItem](../interfaces/ILIB_DeviceSearchItem.md)<!-- -->&gt; : [ILIB\_DeviceSearchItem](../interfaces/ILIB_DeviceSearchItem.md) \| undefined&gt;

Searched device properties  cli - 需已知立创 C 编号才能查询且仅返回摘要；按关键字批量选型请改用 [batchSearchDevices](./LIB_Device.md)

## Remarks

By default, if multiple devices with the same C number are matched in the same library, only the first result will be returned;

If you want to return multiple results, set `allowMultiMatch` to `true`<!-- -->;

This API is temporarily unavailable in the private deployment environment

本接口不依赖尚未就绪的库列表，客户端冷启动阶段即可调用，可作为冷启动期间的替代检索路径

私有化部署环境暂无法使用本接口

### getbylcscids_1

# LIB\_Device.getByLcscIds() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Batch get devices using LCSC C numbers

## Signature

```typescript
function getByLcscIds(
	lcscIds: Array<string>,
	libraryUuid?: string,
	allowMultiMatch?: boolean,
): Promise<Array<ILIB_DeviceSearchItem>>;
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

lcscIds

</td><td>

Array&lt;string&gt;

</td><td>

Array of LCSC C numbers

</td></tr>
<tr><td>

libraryUuid

</td><td>

string

</td><td>

_(Optional)_ Library UUID, default is system library, you can use [LIB\_LibrariesList](./LIB_LibrariesList.md) APIs in

</td></tr>
<tr><td>

allowMultiMatch

</td><td>

boolean

</td><td>

_(Optional)_ Whether a single LCSC C number is allowed to match multiple results

</td></tr>
</tbody></table>

## Returns

Promise&lt;Array&lt;[ILIB\_DeviceSearchItem](../interfaces/ILIB_DeviceSearchItem.md)<!-- -->&gt;&gt;

List of searched device properties  cli - 需已知立创 C 编号才能查询且仅返回摘要；按关键字批量选型请改用 [batchSearchDevices](./LIB_Device.md)

## Remarks

By default, if multiple devices with the same C number are matched in the same library, only the first result will be returned;

If you want to return multiple results, set `allowMultiMatch` to `true`<!-- -->;

This API is temporarily unavailable in the private deployment environment

本接口不依赖尚未就绪的库列表，客户端冷启动阶段即可调用，可作为冷启动期间的替代检索路径

私有化部署环境暂无法使用本接口

## Example

```javascript
// 1. 单个 C 编号查询（默认搜索系统库）
const one = await eda.lib_Device.getByLcscIds('C1523');
console.log('single count:', one.length);
console.log('[0] uuid:', one[0].uuid, 'supplierId:', one[0].supplierId);

// 2. 批量查询多个 C 编号
const many = await eda.lib_Device.getByLcscIds(['C1523', 'C17168']);
console.log('batch count:', many.length);
many.forEach((item, i) => {
	console.log(`[${i}] uuid:`, item.uuid, 'supplierId:', item.supplierId);
});
```

### modify

# LIB\_Device.modify() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Modify Device

## Signature

```typescript
function modify(
	deviceUuid: string,
	libraryUuid: string,
	deviceName?: string,
	classification?: ILIB_ClassificationIndex | Array<string> | null,
	association?: ILIB_DeviceModifyAssociation,
	description?: string | null,
	property?: ILIB_DeviceModifyProperty,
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

deviceUuid

</td><td>

string

</td><td>

Device UUID

</td></tr>
<tr><td>

libraryUuid

</td><td>

string

</td><td>

Library UUID, you can use [LIB\_LibrariesList](./LIB_LibrariesList.md) APIs in

</td></tr>
<tr><td>

deviceName

</td><td>

string

</td><td>

_(Optional)_ Device name

</td></tr>
<tr><td>

classification

</td><td>

[ILIB\_ClassificationIndex](../interfaces/ILIB_ClassificationIndex.md) \| Array&lt;string&gt; \| null

</td><td>

_(Optional)_ Classification

</td></tr>
<tr><td>

association

</td><td>

[ILIB\_DeviceModifyAssociation](../interfaces/ILIB_DeviceModifyAssociation.md)

</td><td>

_(Optional)_ Associated symbol, footprint, image

</td></tr>
<tr><td>

description

</td><td>

string \| null

</td><td>

_(Optional)_ Description

</td></tr>
<tr><td>

property

</td><td>

[ILIB\_DeviceModifyProperty](../interfaces/ILIB_DeviceModifyProperty.md)

</td><td>

_(Optional)_ Other property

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
const deviceUuid = await eda.lib_Device.create(
	libraryUuid,
	`嘉立创示例_修改前_${Date.now()}`,
	[],
	{ symbolType: 2 },
	'修改前的描述'
);

// 2. 修改名称和描述（分类保持不变传 []）
const newName = `嘉立创示例_修改后_${Date.now()}`;
const modified = await eda.lib_Device.modify(deviceUuid, libraryUuid, newName, [], '修改后的描述');

// 3. 再补充修改扩展属性（位号、制造商）
await eda.lib_Device.modify(deviceUuid, libraryUuid, undefined, [], undefined, { designator: 'R', manufacturer: '嘉立创' });

// 修改类保留现场

console.log('deviceUuid:', deviceUuid);
console.log('modified:', modified);
console.log('newName:', newName);
```

### search

# LIB\_Device.search() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Search device

## Signature

```typescript
function search(
	key: string,
	libraryUuid?: string,
	classification?: ILIB_ClassificationIndex | Array<string>,
	symbolType?: ELIB_SymbolType,
	itemsOfPage?: number,
	page?: number,
): Promise<Array<ILIB_DeviceSearchItem>>;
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

symbolType

</td><td>

[ELIB\_SymbolType](../enums/ELIB_SymbolType.md)

</td><td>

_(Optional)_ Symbol type, defaults to all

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

Promise&lt;Array&lt;[ILIB\_DeviceSearchItem](../interfaces/ILIB_DeviceSearchItem.md)<!-- -->&gt;&gt;

List of searched device properties  cli - 一次只搜一个词且仅返回摘要，凑齐候选与详情需多轮请求；批量选型请改用 [batchSearchDevices](./LIB_Device.md)

## Remarks

本接口为 \*\*模糊搜索\*\*，可能返回社区伪编号（如 `C99xxxxxxx`<!-- -->）或近似结果（如 `C14604` 命中近似型号）； 需要按属性精确检索请用 [searchByProperties](./LIB_Device.md)<!-- -->（如 `{ supplierId: 'C1523' }`<!-- -->）

客户端冷启动后约 2 秒内库列表仍在初始化，本接口会抛 `DOCUMENT_NOT_READY`<!-- -->；请稍后重试，或改用

## Example

```javascript
// 1. 按关键字搜索系统库中的器件，每页 5 条
const results = await eda.lib_Device.search('0402', undefined, undefined, undefined, 5, 1);

// 2. 输出搜索结果
console.log('count:', results.length);
results.forEach((item, i) => {
	console.log(`[${i}] name:`, item.name, 'uuid:', item.uuid, 'supplierId:', item.supplierId);
});
```

### searchbyproperties

# LIB\_Device.searchByProperties() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Search devices precisely by properties

## Signature

```typescript
function searchByProperties(
	properties: ILIB_DevicePropertiesForSearch,
	libraryUuid?: string,
	classification?: Array<string>,
	symbolType?: ELIB_SymbolType,
	itemsOfPage?: number,
	page?: number,
): Promise<Array<ILIB_DeviceSearchItem>>;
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

[ILIB\_DevicePropertiesForSearch](../interfaces/ILIB_DevicePropertiesForSearch.md)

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
<tr><td>

classification

</td><td>

Array&lt;string&gt;

</td><td>

_(Optional)_ Classification, defaults to all ADD since EDA v4

</td></tr>
<tr><td>

symbolType

</td><td>

[ELIB\_SymbolType](../enums/ELIB_SymbolType.md)

</td><td>

_(Optional)_ Symbol type, defaults to all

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

Promise&lt;Array&lt;[ILIB\_DeviceSearchItem](../interfaces/ILIB_DeviceSearchItem.md)<!-- -->&gt;&gt;

List of searched device properties  cli - 一次只搜一组属性且仅返回摘要，批量场景需多轮请求；精确搜索在属性索引缺失时还会退化，过滤条件与主路径不等价。批量选型请改用 [batchSearchDevices](./LIB_Device.md)

## Remarks

该接口暂时不支持工程库的精确搜索

需精确检索时传 `{ supplierId, partNumber, partCode, … }` 等属性，与 [search](./LIB_Device.md) 的模糊搜索互补

属性检索走后端 `attributes[...]` 过滤；后端未对这些属性建索引时会自动退化为「关键字搜索 + 本地精确过滤」：

- 传 `supplierId` 时优先按立创 C 编号精确查询（<!-- -->），命中即返回； - 其余情况用 `name` / `partNumber` / `partCode` / `supplierId` / `value` 之一作为关键字取候选，再按调用方给出的属性精确比对

属性路径失败不会中断降级链：此时仍会继续走 `getByLcscIds` 与关键字回退，这两条路径不读本地库列表，冷启动窗口内仍可用

降级链全空时才暴露失败原因，两类都会抛 [SYS\_ApiError](./SYS_ApiError.md)<!-- -->：

- 库列表未就绪 —— `code === ESYS_ApiErrorCode.DOCUMENT_NOT_READY`<!-- -->，属暂时状态，稍后重试可恢复 - 属性路径 HTTP 失败（`401` / `403` / `404` / `5xx` 等）—— `code === ESYS_ApiErrorCode.INTERNAL_ERROR`<!-- -->，`details.status` 回带实际状态码

HTTP 状态码无法区分「库列表未就绪」与「鉴权失败 / 后端故障」，因此不臆测成 `DOCUMENT_NOT_READY`<!-- -->，避免调用方对真故障无限重试

只要降级链取到了结果就正常返回；只有全空时才会抛错，不会把鉴权失败 / 后端故障伪装成「库里没有这个器件」

回退路径的过滤条件少于主路径，结果可能与主路径不等价：

- `classification`<!-- -->、`footprintName`<!-- -->、`symbolName`<!-- -->、`supplierFootprint` 只在主路径生效，回退路径不参与过滤； - 按立创 C 编号命中时直接返回该编号的匹配结果，其余属性同样不做二次过滤

两种路径都按 `itemsOfPage` 与 `page` 分页，但回退路径的候选集更小，末页之外的页码可能返回空数组

器件来源编号请读 `otherProperty['Supplier Part']` ADD since EDA v4

## Example

```javascript
// 1. 按立创 C 编号精确搜索，每页 5 条
const results = await eda.lib_Device.searchByProperties(
	{ supplierId: 'C1523' },
	undefined,
	undefined,
	undefined,
	5,
	1
);

// 2. 输出搜索结果（来源编号在 otherProperty 里，顶层 supplierId 已废弃）
console.log('count:', results.length);
results.forEach((item, i) => {
	console.log(`[${i}] name:`, item.name, 'uuid:', item.uuid, 'supplierPart:', item.otherProperty?.['Supplier Part']);
});
```
