# SCH\_Netlist class

Schematic &amp; symbol / netlist class

## Signature

```typescript
class SCH_Netlist
```

## Remarks

Get, update the netlist

## Methods

<table><thead><tr><th>

Method

</th><th>

Modifiers

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

[getNetlist(type)](./SCH_Netlist.md)

</td><td>

</td><td>

Get the netlist

</td></tr>
<tr><td>

[setNetlist(type, netlist, netType)](./SCH_Netlist.md)

</td><td>

</td><td>

**_(BETA)_** Update the netlist

</td></tr>
</tbody></table>

---

## Method Details

### getnetlist

# SCH\_Netlist.getNetlist() method

> Warning: This API is now obsolete.
>
> Please use [SCH\_ManufactureData.getNetlistFile()](./SCH_ManufactureData.md) instead

Get the netlist

## Signature

```typescript
function getNetlist(type?: ESYS_NetlistType): Promise<string>;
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

type

</td><td>

[ESYS\_NetlistType](../enums/ESYS_NetlistType.md)

</td><td>

_(Optional)_ Netlist format

</td></tr>
</tbody></table>

## Returns

Promise&lt;string&gt;

Netlist data

## Remarks

本接口返回网表文本；如需网表文件，请使用 [SCH\_ManufactureData.getNetlistFile()](./SCH_ManufactureData.md)

默认格式（`JLCEDA`<!-- -->）返回 JSON，连接关系在 `components[].pins` 里，没有顶层 `nets` 字段；需要按网络分组的文本网表请显式传 `Protel2`<!-- -->，两者字段集合不同，不能互相当作同一份数据解析

`type` 必须是 [ESYS\_NetlistType](../enums/ESYS_NetlistType.md) 的\*\*枚举值\*\*（`'Allegro'` / `'PADS'` / `'Protel2'` / `'JLCEDA'` / `'EasyEDA'` / `'DISA'` / `'DSNET'`<!-- -->）， 传枚举成员名（如 `'JLCEDA_PRO'`<!-- -->）或不存在的格式会抛出 `SYS_ApiError`<!-- -->（`code === ESYS_ApiErrorCode.INVALID_PARAM`<!-- -->），不会静默返回空字符串

### setnetlist

# SCH\_Netlist.setNetlist() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Update the netlist

## Signature

```typescript
function setNetlist(
	type: ESYS_NetlistType | undefined,
	netlist: string,
	netType?: ESCH_NetlistImportNetType,
): Promise<void>;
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

type

</td><td>

[ESYS\_NetlistType](../enums/ESYS_NetlistType.md) \| undefined

</td><td>

Netlist format

</td></tr>
<tr><td>

netlist

</td><td>

string

</td><td>

Netlist data

</td></tr>
<tr><td>

netType

</td><td>

[ESCH\_NetlistImportNetType](../enums/ESCH_NetlistImportNetType.md)

</td><td>

_(Optional)_ 导入后的网络处理方式，缺省为 [ESCH\_NetlistImportNetType.NONE](../enums/ESCH_NetlistImportNetType.md)

</td></tr>
</tbody></table>

## Returns

Promise&lt;void&gt;

## Remarks

`type` 必须是 [ESYS\_NetlistType](../enums/ESYS_NetlistType.md) 的\*\*枚举值\*\*，`netlist` 必须是非空字符串；任一参数不合法时抛出 `SYS_ApiError`<!-- -->（`code === ESYS_ApiErrorCode.INVALID_PARAM`<!-- -->），不会把空内容写回工程

`netType` 用于选择生成导线和网络标签、仅渲染飞线或不处理网络，三种方式互斥。

## Example

```javascript
try {
	// 1. 取出当前网表字符串（'Protel2' 对应 ESYS_NetlistType.ALTIUM_DESIGNER）
	const netlist = await eda.sch_Netlist.getNetlist('Protel2');
	console.log('写回前网表长度：', netlist.length);

	// 2. 写回当前网表，以飞线指示网络连接关系
	await eda.sch_Netlist.setNetlist('Protel2', netlist, ESCH_NetlistImportNetType.RATLINE);

	// 3. 重新读取，确认网表内容未被破坏
	const after = await eda.sch_Netlist.getNetlist('Protel2');
	console.log('写回后网表长度：', after.length);
	console.log('写回前后一致：', after === netlist);
}
catch (e) {
	// 原理图数据不满足网表校验（如引脚编号重复）时会抛错
	console.log('当前原理图数据不满足网表校验，写回未完成');
}
```
