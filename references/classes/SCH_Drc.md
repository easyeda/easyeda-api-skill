# SCH\_Drc class

Schematic &amp; symbol / design rule check (DRC) class

## Signature

```typescript
class SCH_Drc
```

## Remarks

Check and set DRC rules

## Methods

<table><thead><tr><th>

Method

</th><th>

Modifiers

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

[check(strict, userInterface, includeVerboseError)](./SCH_Drc.md)

</td><td>

</td><td>

**_(BETA)_** Check DRC

 cli - 读画布算出的 DRC 结果；刚写完 Source API 时先调用 [waitForAllDocsConsistent](./SCH_Document.md)

</td></tr>
<tr><td>

[check(strict, userInterface, includeVerboseError)](./SCH_Drc.md)

</td><td>

</td><td>

**_(BETA)_** Check DRC

 cli - 读画布算出的 DRC 结果；刚写完 Source API 时先调用 [waitForAllDocsConsistent](./SCH_Document.md)

</td></tr>
</tbody></table>

---

## Method Details

### check

# SCH\_Drc.check() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Check DRC

 cli - 读画布算出的 DRC 结果；刚写完 Source API 时先调用 [waitForAllDocsConsistent](./SCH_Document.md)

## Signature

```typescript
function check(
	strict: boolean,
	userInterface: boolean,
	includeVerboseError: false,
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

strict

</td><td>

boolean

</td><td>

Whether strict checking is enabled. The current schematic is uniformly in strict checking mode

</td></tr>
<tr><td>

userInterface

</td><td>

boolean

</td><td>

Whether to show the UI (open the bottom DRC window)

</td></tr>
<tr><td>

includeVerboseError

</td><td>

false

</td><td>

Whether to include detailed error information in the return value. If it is `true`<!-- -->, the return value will always be an array

</td></tr>
</tbody></table>

## Returns

Promise&lt;boolean&gt;

Whether the DRC check passed

## Remarks

\*\*依赖画布计算\*\*：本接口取的是画布重建后的结果。紧随 Source API 写入之后调用，需先用 [waitForAllDocsConsistent](./SCH_Document.md) 等画布落稳

`includeVerboseError=true` 时返回 \*\*分组树\*\*，顶层数组长度是错误 \*\*类别数\*\* 而非错误总数； `includeVerboseError=false` 直接返回门禁布尔值（非交互执行方式：`check(strict, false, false)`<!-- -->）

\*\*布尔模式下 warning 也计为不通过\*\*：`strict=true` 时，`warning` 级别的违规项与 `error` 一样会使返回值为 `false`<!-- -->， 因此「只有 warning 却返回 `false`<!-- -->」是符合预期的行为，不是缺陷；需要区分 error / warning 时可改用 `includeVerboseError=true` 拿到 [ISCH\_DrcError](../interfaces/ISCH_DrcError.md) 列表，自行按  过滤（`'fatalError'` / `'error'` / `'warn'`<!-- -->）

典型场景：原理图中存在刻意保留的未连接引脚（`CHECKFLOATPIN`<!-- -->）时，即便零 error，布尔门禁仍为 `false`<!-- -->； 这类工程若只关心 error，应以详细模式的过滤结果为准，不要直接依赖布尔返回值

## Example

```javascript
// 1. 创建测试原理图并打开（DRC 作用于当前激活的原理图）
const schematicUuid = await eda.dmt_Schematic.createSchematic();
await new Promise(r => setTimeout(r, 1500));
const schInfo = await eda.dmt_Schematic.getSchematicInfo(schematicUuid);
await eda.dmt_EditorControl.openDocument(schInfo.page[0].uuid);
await new Promise(r => setTimeout(r, 1000));

// 2. 详细模式：返回全部违规项，无违规则为空数组
const violations = await eda.sch_Drc.check(true, false, true);
console.log('violationCount:', violations.length);
violations.forEach((v, i) => {
	console.log(`[${i}]`, typeof v === 'string' ? v : JSON.stringify(v));
});

// 3. 布尔模式：只返回是否全部通过
const passed = await eda.sch_Drc.check(true, false, false);
console.log('allPassed:', passed);

// 4. 清理测试原理图
await new Promise(r => setTimeout(r, 1500));
await eda.dmt_Schematic.deleteSchematic(schematicUuid);
```

### check_1

# SCH\_Drc.check() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Check DRC

 cli - 读画布算出的 DRC 结果；刚写完 Source API 时先调用 [waitForAllDocsConsistent](./SCH_Document.md)

## Signature

```typescript
function check(
	strict: boolean,
	userInterface: boolean,
	includeVerboseError: true,
): Promise<Array<ISCH_DrcError>>;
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

strict

</td><td>

boolean

</td><td>

Whether strict checking is enabled. The current schematic is uniformly in strict checking mode

</td></tr>
<tr><td>

userInterface

</td><td>

boolean

</td><td>

Whether to show the UI (open the bottom DRC window)

</td></tr>
<tr><td>

includeVerboseError

</td><td>

true

</td><td>

Whether to include detailed error information in the return value. If it is `true`<!-- -->, the return value will always be an array. ADD since EDA v4.2

</td></tr>
</tbody></table>

## Returns

Promise&lt;Array&lt;[ISCH\_DrcError](../interfaces/ISCH_DrcError.md)<!-- -->&gt;&gt;

Detailed results of the DRC check

## Remarks

\*\*依赖画布计算\*\*：本接口取的是画布重建后的结果。紧随 Source API 写入之后调用，需先用 [waitForAllDocsConsistent](./SCH_Document.md) 等画布落稳

`strict=true` 时 `warning` 同样计入不通过，因此本重载返回的列表可能全部是 `type: 'warn'` 的项； 调用方需自行按  过滤后判定
