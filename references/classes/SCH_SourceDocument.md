# SCH\_SourceDocument class

原理图 &amp; 符号 / 源数据文档类

## Signature

```typescript
class SCH_SourceDocument
```

## Remarks

直接操作工程源数据的图页级接口，按数据标识寻址，不依赖当前打开的图页

本类接口是\*\*强制异步落盘\*\*的：调用返回 `ok` 只表示改动已进入落盘队列，数据可能还没写到磁盘； 紧接着调用其它接口（尤其是读取类）可能拿到尚未更新的数据

\*\*依赖磁盘文件时\*\*（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件），写完之后必须用 [SCH\_SourceDocument.waitForPersistReady](./SCH_SourceDocument.md) 等到真正落盘； 只想查当前是否还在落盘，用 [SCH\_SourceDocument.getPersistState](./SCH_SourceDocument.md)

\*\*落盘与画布计算是两条独立链路，各有一个等待接口\*\*：

- 需要磁盘文件为最新（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件）→ [waitForPersistReady](./SCH_SourceDocument.md) - 需要画布重建到最新（读网表 / DRC / 区域查询 / 飞线等依赖画布计算的接口）→ [waitForAllDocsConsistent](./SCH_Document.md)

后者等待文档创建、初始化、实时同步批次与源码应用全部落定，并强制一轮拉取校验。写完 Source 后先调用它，可避免读到尚未重建的旧数据

## Methods

<table><thead><tr><th>

Method

</th><th>

Modifiers

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

[getFunctionGroups(options)](./SCH_SourceDocument.md)

</td><td>

</td><td>

获取功能分组

 cli - 本接口直接操作工程源数据，无需前端已打开对应图页

</td></tr>
<tr><td>

[getPersistState(options)](./SCH_SourceDocument.md)

</td><td>

</td><td>

**_(BETA)_** 查询工程当前是否正在落盘

 cli - 纯读内存、毫秒级返回，适合在轮询循环里判断是否还需继续等待

</td></tr>
<tr><td>

[removeFunctionGroup(options)](./SCH_SourceDocument.md)

</td><td>

</td><td>

删除功能分组

 cli - 本接口直接操作工程源数据，无需前端已打开对应图页

</td></tr>
<tr><td>

[transformFunctionGroup(options)](./SCH_SourceDocument.md)

</td><td>

</td><td>

平移与旋转功能分组

 cli - 本接口直接操作工程源数据，无需前端已打开对应图页

</td></tr>
<tr><td>

[waitForPersistReady(options)](./SCH_SourceDocument.md)

</td><td>

</td><td>

**_(BETA)_** 等待落盘完成

 cli - 写完之后需要磁盘文件为最新（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件）时，阻塞到落盘队列排空再继续；只等画布重建请用 [waitForAllDocsConsistent](./SCH_Document.md)

</td></tr>
</tbody></table>

---

## Method Details

### getfunctiongroups

# SCH\_SourceDocument.getFunctionGroups() method

获取功能分组

 cli - 本接口直接操作工程源数据，无需前端已打开对应图页

## Signature

```typescript
function getFunctionGroups(
	options: ISCH_SourceIdentity,
): Promise<TSCH_SourceResult<Array<ISCH_SourceDocumentFunctionGroup>>>;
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

[ISCH\_SourceIdentity](../interfaces/ISCH_SourceIdentity.md)

</td><td>

目标标识

</td></tr>
</tbody></table>

## Returns

Promise&lt;[TSCH\_SourceResult](../types/TSCH_SourceResult.md)<!-- -->&lt;Array&lt;[ISCH\_SourceDocumentFunctionGroup](../interfaces/ISCH_SourceDocumentFunctionGroup.md)<!-- -->&gt;&gt;&gt;

功能分组列表，失败时通过 `error.code` 返回错误码

## Remarks

功能分组是本套接口内部算法产出的派生视图，不写回工程数据；返回不定长集合 ADD since EDA v4.1.83

### getpersiststate

# SCH\_SourceDocument.getPersistState() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

查询工程当前是否正在落盘

 cli - 纯读内存、毫秒级返回，适合在轮询循环里判断是否还需继续等待

## Signature

```typescript
function getPersistState(
	options: ISCH_SourceIdentity,
): Promise<TSCH_SourceResult<ISCH_SourceDocumentPersistState>>;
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

[ISCH\_SourceIdentity](../interfaces/ISCH_SourceIdentity.md)

</td><td>

工程标识；非当前工程的分支须明确指定

</td></tr>
</tbody></table>

## Returns

Promise&lt;[TSCH\_SourceResult](../types/TSCH_SourceResult.md)<!-- -->&lt;[ISCH\_SourceDocumentPersistState](../interfaces/ISCH_SourceDocumentPersistState.md)<!-- -->&gt;&gt;

落盘状态快照，失败时通过 `error.code` 返回错误码

## Remarks

判定「正在落盘」= [pendingDocs](../interfaces/ISCH_SourceDocumentPersistState.md) 非空 \*\*或\*\* [pendingManifest](../interfaces/ISCH_SourceDocumentPersistState.md) 为 `true`<!-- -->； 只看 `pendingDocs` 会漏掉「文档都齐了但工程清单还在写」。

本接口只给快照，需要等到完成请用 [waitForPersistReady](./SCH_SourceDocument.md) ADD since EDA v4.1.106

### removefunctiongroup

# SCH\_SourceDocument.removeFunctionGroup() method

删除功能分组

 cli - 本接口直接操作工程源数据，无需前端已打开对应图页

## Signature

```typescript
function removeFunctionGroup(
	options: ISCH_SourceDocumentRemoveFunctionGroupOptions,
): Promise<TSCH_SourceResult<ISCH_SourceDocumentRemoveFunctionGroupResult>>;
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

[ISCH\_SourceDocumentRemoveFunctionGroupOptions](../interfaces/ISCH_SourceDocumentRemoveFunctionGroupOptions.md)

</td><td>

功能分组删除选项

</td></tr>
</tbody></table>

## Returns

Promise&lt;[TSCH\_SourceResult](../types/TSCH_SourceResult.md)<!-- -->&lt;[ISCH\_SourceDocumentRemoveFunctionGroupResult](../interfaces/ISCH_SourceDocumentRemoveFunctionGroupResult.md)<!-- -->&gt;&gt;

功能分组编号、删除的成员数量与连带删除的走线数量，失败时通过 `error.code` 返回错误码

## Remarks

分组编号失效时返回 [GROUP\_NOT\_FOUND](../enums/ESCH_SourceErrorCode.md) 且不产生任何改动

\*\*写入异步生效\*\*：本接口返回 `ok` 仅表示已写入 Source 数据；网表 / DRC / 区域查询等接口异步刷新， 通常需等待约 1 秒才能读到本次改动；写后立即验证请使用 Source 的 `get` / `getGeometry`<!-- -->， 或等待约 1 秒后重试；不要把紧随其后的旧快照当成写入失败 ADD since EDA v4.1.83

### transformfunctiongroup

# SCH\_SourceDocument.transformFunctionGroup() method

平移与旋转功能分组

 cli - 本接口直接操作工程源数据，无需前端已打开对应图页

## Signature

```typescript
function transformFunctionGroup(
	options: ISCH_SourceDocumentTransformFunctionGroupOptions,
): Promise<TSCH_SourceResult<ISCH_SourceDocumentTransformFunctionGroupResult>>;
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

[ISCH\_SourceDocumentTransformFunctionGroupOptions](../interfaces/ISCH_SourceDocumentTransformFunctionGroupOptions.md)

</td><td>

功能分组转换选项

</td></tr>
</tbody></table>

## Returns

Promise&lt;[TSCH\_SourceResult](../types/TSCH_SourceResult.md)<!-- -->&lt;[ISCH\_SourceDocumentTransformFunctionGroupResult](../interfaces/ISCH_SourceDocumentTransformFunctionGroupResult.md)<!-- -->&gt;&gt;

功能分组编号与移动的成员数量，失败时通过 `error.code` 返回错误码

## Remarks

分组编号失效时返回 [GROUP\_NOT\_FOUND](../enums/ESCH_SourceErrorCode.md) 且不产生任何改动

\*\*写入异步生效\*\*：本接口返回 `ok` 仅表示已写入 Source 数据；网表 / DRC / 区域查询等接口异步刷新， 通常需等待约 1 秒才能读到本次改动；写后立即验证请使用 Source 的 `get` / `getGeometry`<!-- -->， 或等待约 1 秒后重试；不要把紧随其后的旧快照当成写入失败 ADD since EDA v4.1.83

### waitforpersistready

# SCH\_SourceDocument.waitForPersistReady() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

等待落盘完成

 cli - 写完之后需要磁盘文件为最新（关工程 / 换会话 / 交付 / 被其它进程读取 eprj3 文件）时，阻塞到落盘队列排空再继续；只等画布重建请用 [waitForAllDocsConsistent](./SCH_Document.md)

## Signature

```typescript
function waitForPersistReady(
	options: ISCH_SourceIdentity & ISCH_SourceDocumentWaitPersistOptions,
): Promise<
	TSCH_SourceResult<
		{ waitedMs: number; pendingDocs: Array<string> } | { notApplicable: true; waitedMs: number }
	>
>;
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

[ISCH\_SourceIdentity](../interfaces/ISCH_SourceIdentity.md) &amp; [ISCH\_SourceDocumentWaitPersistOptions](../interfaces/ISCH_SourceDocumentWaitPersistOptions.md)

</td><td>

目标标识与等待范围

</td></tr>
</tbody></table>

## Returns

Promise&lt;[TSCH\_SourceResult](../types/TSCH_SourceResult.md)<!-- -->&lt;{ waitedMs: number; pendingDocs: Array&lt;string&gt; } \| { notApplicable: true; waitedMs: number }&gt;&gt;

已排空或 `notApplicable` 的结果，失败时通过 `error.code` 返回错误码

## Remarks

本接口解决「磁盘文件是否最新」，与解决「画布是否重建完成」的 [waitForAllDocsConsistent](./SCH_Document.md) 是两条独立链路，按后续操作依赖哪一侧择一调用。

「完成」= 目标文档 `pendingDocs` 为空\*\*且\*\* `pendingManifest` 为 `false`<!-- -->，缺一不可。

\*\*失败语义分三种\*\*： - `PERSIST_TIMEOUT`<!-- -->：窗口内没排空，`message` 列出未落盘文档；\*\*可重试\*\*（加大 `timeoutMs`<!-- -->）； - `PERSIST_FAILED`<!-- -->：队列已排空但最近一次仍失败；\*\*真故障\*\*，重试通常无效； - `INTERNAL_ERROR`<!-- -->：内核内部异常。

落盘错误码可通过 [ESCH\_SourceErrorCode](../enums/ESCH_SourceErrorCode.md) 判定。 中途失败但后续重试成功不会报失败。

\*\*非 folder（云端）工程返回 `{ notApplicable: true }`<!-- -->，属成功，不要当失败重试\*\*

已排空时行为等同「落盘就绪」，与 [getPersistState](./SCH_SourceDocument.md) 互为阻塞版 / 快照版 ADD since EDA v4.1.106
