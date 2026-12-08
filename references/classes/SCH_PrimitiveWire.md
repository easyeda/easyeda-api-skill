# SCH\_PrimitiveWire class

Schematic &amp; symbol / wire primitive class

## Signature

```typescript
class SCH_PrimitiveWire implements ISCH_PrimitiveAPI
```
**Implements:** [ISCH\_PrimitiveAPI](../interfaces/ISCH_PrimitiveAPI.md)

## Remarks

\*\*业务关联\*\*：一根导线在文件中不是单个图元，而是三件记录的组合

- \*\*WIRE 组\*\*（`WIRE` 记录）：一个连通分量，等价于「同一个网络」 - \*\*线段\*\*（`LINE` 记录，`lineGroup` 指向所属 WIRE 组）：组内的实际几何，恒为水平或垂直 - \*\*组级网络名\*\*（`ATTR { key: "NET" }`<!-- -->，`parentId` 为 WIRE 组 ID）：画在导线上的网络名

与其它网络类图元的对应关系

- \*\*网络标签\*\*：`NETLABEL` 图元，由 [addNetLabel](./SCH_SourcePrimitiveAttribute.md) 或 [createNetLabel](./SCH_PrimitiveAttribute.md) 创建；锚点落在导线上即把名字赋予该 WIRE 组 - \*\*网络符号 / 端口\*\*：特殊符号器件，由 [addNetFlag](./SCH_SourcePrimitiveComponent.md) 创建 （`Power` / `Ground` / `AnalogGround` / `ProtectGround`<!-- -->）；引脚落在导线上即把名字赋予该 WIRE 组 - \*\*网络标识符（组级网络名）\*\*：[create](./SCH_PrimitiveWire.md) 的 `net` 入参、 [getState\_Net](./ISCH_PrimitiveWire.md) 读写；名字落在 WIRE 组包围盒中心投影到宿主线段上的最近点，竖线段旋转 90°

\*\*组 ID 由编辑器维护\*\*：`WIRE.groupId` 恒为空串，组归属只由 `LINE.lineGroup` 表达， 调用方无法读取也无法传入组 ID。[add](./SCH_SourcePrimitiveWire.md) 返回的 `primitiveId` 是\*\*宿主组\*\* ID， T 型并入既有组时返回该既有组，而非新分配的 ID

\*\*连通性判据\*\*：电气是否连通只取决于是否落在同一个 WIRE 组，与几何是否相交无关

- 一段的\*\*端点\*\*落在另一段上（端点重合、T 型、端点命中长段中段）：并入同一组，\*\*连通\*\* - 两条正交线段的\*\*中段十字交叉\*\*（两端点均未落在对方线段上）：分属两个组，\*\*不连通\*\*，该设计允许导线交叉而不相连 - 同一组内\*\*共线相邻\*\*的线段会合并为一段，`[[0,0,100,0],[100,0,200,0]]` 简化为 `[[0,0,200,0]]`

坐标容差为 `0.25` 个源码单位（即 `2.5 mil`<!-- -->），距离小于该值的点视为同一点

\*\*junction（结点圆点）的生成规则\*\*：junction 不是可创建的图元，文件中没有对应记录， `ESCH_PrimitiveType` 与 `ESCH_SourceElementType` 均不含 Junction 成员，它只是由连通图\*\*派生\*\*的渲染标记， 因此不存在创建 junction 的接口。某点渲染 junction 的条件为：

- 该点\*\*没有引脚\*\*：该点是 \*\*≥ 3 条\*\* `LINE` 线段的端点 - 该点\*\*有 1 个引脚\*\*：该点是 \*\*≥ 2 条\*\*线段的端点 - 该点\*\*有 ≥ 2 个引脚\*\*：该点是 ≥ 1 条线段的端点，且引脚数 ≥ 3 或该点没有零长度线段

由此可知，一条横线与一条竖线的端点落在横线中段时，该点只有 1 条线段端点，电气上连通但不渲染 junction， 并显示为灰色未连接点（`r = 1`<!-- -->），DRC 可能报 `SHOWFLOATING` / `SHOWDANDLING`<!-- -->；此时使该点成为\*\*多条线段的端点\*\* 才会渲染 junction：须把横线在该点拆成两条，且\*\*两段分两次调用\*\*，因为同一输入折线内的共线相邻段会合并回一条， 写在一次调用里无法形成两条独立线段；[create](./SCH_PrimitiveWire.md) 会在落点处自动打断既有线段， 是唯一的例外，[add](./SCH_SourcePrimitiveWire.md) 不会自动打断，须由调用方分次给出

\*\*T 型连接的最小正确写法\*\*

```javascript
// 目标：A 点为 T 型交点（横线穿过 + 竖线端点），必须出现 junction
// 关键：横线在 A 点拆成左右两段，且分两次 create 调用；同一次调用内的共线相邻段会被合并
const [ax, ay] = [1000, 1000];
const L = 200;

// 1. 横线左段：端点落在 A 点
const g1 = await eda.sch_PrimitiveWire.create([ax - L, ay, ax, ay], 'SIG');
// 2. 横线右段：单独一次调用，保证 A 点是两段各自的端点
const g2 = await eda.sch_PrimitiveWire.create([ax, ay, ax + L, ay], 'SIG');
// 3. 竖线段：端点同样落在 A 点
const g3 = await eda.sch_PrimitiveWire.create([ax, ay, ax, ay + L], 'SIG');

// 4. 三次调用并入同一个 WIRE 组，返回的 primitiveId 完全一致
console.log('same wire group:', new Set([g1, g2, g3].map(w => w.getState_PrimitiveId())).size === 1);
// 5. 组级网络名：net 只是「追加候选名」，并入既有组时返回宿主已有的名字
console.log('group net:', g1.getState_Net());
// 6. A 点此时是 3 条线段端点 → 渲染出 junction；没有查询接口，需要时用
// eda.sch_Document.renderRegion({ ..., format: 'svg' }) 渲染后核对 <circle r="2.5">
```
\*\*约束与后果\*\*

- \*\*拆段须分次调用\*\*：写入同一次 `create` / `add` 调用的共线相邻段会被合并，拆段随之失效， 交叉处不连通、T 型不渲染 junction - \*\*连通须依赖端点而非几何相交\*\*：十字交叉不连通属既定设计，需要连通时须让端点落在对方线段上 - \*\*T 型两侧不传不同网络名\*\*：新线并入同一 WIRE 组后，组上会同时存在两个 `NET` 名，DRC 报 `ONENETNAME` （一个网络多个名称），网表将两段并成同一个网络，相当于短接两个网络 - \*\*不同网络的走线不得几何重叠（共线重叠）\*\*：重叠段会被并入同一分量并\*\*静默\*\*短接，返回值仍为 `ok: true`<!-- -->； 布局侧须自行避免重叠，不能依赖接口报错 - \*\*`net` 表示追加候选名，而非重命名\*\*：返回值可能仍是宿主的既有名称 - \*\*junction 只能间接得到\*\*：不存在创建或读取 junction 的接口，须让该点成为多条线段的端点， 或用 [renderRegion](./SCH_Document.md) 渲染 SVG 后核对 `<circle r="2.5">`

## Methods

<table><thead><tr><th>

Method

</th><th>

Modifiers

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

[create(line, net, color, lineWidth, lineType)](./SCH_PrimitiveWire.md)

</td><td>

</td><td>

**_(BETA)_** Create Wire

</td></tr>
<tr><td>

[delete(primitiveIds)](./SCH_PrimitiveWire.md)

</td><td>

</td><td>

**_(BETA)_** Delete Wire

</td></tr>
<tr><td>

[get(primitiveIds)](./SCH_PrimitiveWire.md)

</td><td>

</td><td>

**_(BETA)_** Get Wire

</td></tr>
<tr><td>

[get(primitiveIds)](./SCH_PrimitiveWire.md)

</td><td>

</td><td>

**_(BETA)_** Get Wire

</td></tr>
<tr><td>

[getAll(net)](./SCH_PrimitiveWire.md)

</td><td>

</td><td>

**_(BETA)_** Get all Wire

</td></tr>
<tr><td>

[getAllPrimitiveId(net)](./SCH_PrimitiveWire.md)

</td><td>

</td><td>

**_(BETA)_** Get all Wire primitive IDs

</td></tr>
<tr><td>

[modify(primitiveId, property)](./SCH_PrimitiveWire.md)

</td><td>

</td><td>

**_(BETA)_** Modify Wire

</td></tr>
</tbody></table>

---

## Method Details

### create

# SCH\_PrimitiveWire.create() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Create Wire

## Signature

```typescript
function create(
	line: Array<number> | Array<Array<number>>,
	net?: string,
	color?: string | null,
	lineWidth?: number | null,
	lineType?: ESCH_PrimitiveLineType | null,
): Promise<ISCH_PrimitiveWire | undefined>;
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

line

</td><td>

Array&lt;number&gt; \| Array&lt;Array&lt;number&gt;&gt;

</td><td>

Polyline coordinate group. Each segment is a continuous line described by `[x1, y1, x2, y2, x3, y3]`<!-- -->. If the polylines have no connection to each other, the creation will fail. Examples for the type `Array<Array<number>>`<!-- -->: 1. `[[], [0, 0, 0, 1]]` - segment 1 has no path, invalid; 2. `[[1], [0, 0, 0, 1]]` - segment 1 only has x, missing y, invalid; 3. `[[0, 0, -1, 0], [0, 0, 1, 1]]` - segment 1 is a horizontal line but segment 2 is a diagonal line, invalid; 4. `[[0, 0, -1, 0, -1, 1], [0, 1, 1, 1]]` - the two segments have no connection, invalid; 5. `[[1, 1], [1, 2, 2, 2]]` - segment 1 has only one point, ignored; segment 2 is a horizontal segment, and the final path keeps only segment 2, valid; 6. `[[1, 1], [1, 2]]` - segment 1 has only one point, ignored; segment 2 is also ignored, and the final path is empty, invalid

</td></tr>
<tr><td>

net

</td><td>

string

</td><td>

_(Optional)_ Net name. If not specified, the following rules apply: 1. If no coordinate falls on any primitive, the empty net is used by default; 2. If one coordinate point is on a primitive of a net, the net of that primitive is followed; 3. If multiple coordinate points are on primitives of different nets, the creation fails. If specified, the following rules apply: 1. If one or more coordinate points are on primitives of other nets, and those other primitives do not explicitly (usually via net labels or net ports) specify a net, they follow the specified net; 2. If other primitives have specified a net, the creation fails

</td></tr>
<tr><td>

color

</td><td>

string \| null

</td><td>

_(Optional)_ Wire color, `null` indicates the default

</td></tr>
<tr><td>

lineWidth

</td><td>

number \| null

</td><td>

_(Optional)_ Line width, range `1-10`<!-- -->. `null` indicates the default

</td></tr>
<tr><td>

lineType

</td><td>

[ESCH\_PrimitiveLineType](../enums/ESCH_PrimitiveLineType.md) \| null

</td><td>

_(Optional)_ Line type. `null` indicates the default

</td></tr>
</tbody></table>

## Returns

Promise&lt;[ISCH\_PrimitiveWire](./ISCH_PrimitiveWire.md) \| undefined&gt;

Wire primitive object  cli - 画布图元创建需前端已打开对应图页；写盘场景请改用 [add](./SCH_SourcePrimitiveWire.md)

## Remarks

WIRE 组即连通性模型：同网络折线若写成多个 WIRE 组，即使端点相同也不会连通

编辑器会自动把同网络折线合并为一个 WIRE primitive group，跨组连通需确保段与段首尾相接

\*\*端点处理\*\*：需要连接的引脚或连接点须作为传入折线的端点。本接口会在落点处\*\*自动打断\*\*既有线段 （落点可位于其他线段中部），打断后该点成为多条线段的端点，因而会渲染出 junction

\*\*交叉与连通\*\*：导线交叉处默认不连通，以允许导线交叉而不相连；需要连通时须在交叉点形成共享端点 （自动打断同样适用）

\*\*junction 与拆段\*\*：本接口返回的 `primitiveId` 是\*\*宿主 WIRE 组\*\* ID，T 型并入既有组时返回该既有组； 同一输入折线内的\*\*共线相邻段会合并\*\*，因此把长横线拆成两段须\*\*分次调用\*\*； junction 的完整判定规则与 T 型连接的最小正确写法见 [SCH\_PrimitiveWire](./SCH_PrimitiveWire.md) 的类注释

## Example

```javascript
// 1. 生成随机起点坐标，避免与画布上已有的导线重合（SCH 坐标单位 10mil）
const x = 2000 + Math.floor(Math.random() * 8000);
const y = 2000 + Math.floor(Math.random() * 8000);

// 2. 创建一条两段相连的 L 形导线：先向右再向上，段与段必须首尾相连且各自水平或垂直
const wire = await eda.sch_PrimitiveWire.create(
	[[x, y, x + 400, y], [x + 400, y, x + 400, y + 200]],
	'SIG_A', // 网络名称（自由字符串，未指定时按落点自动推断）
	'#FF0000', // 导线颜色
	6, // 线宽（范围 1-10）
	1 // 线型：1 = DASHED（虚线）
);

// 3. 创建类保留现场，不删除图元；Line 读回是画布规格化坐标（端点顺序可能与传入相反），只打印不做断言
console.log('primitiveId:', wire.getState_PrimitiveId());
console.log('primitiveType:', wire.getState_PrimitiveType());
console.log('net:', wire.getState_Net());
console.log('color:', wire.getState_Color());
console.log('lineWidth:', wire.getState_LineWidth());
console.log('line:', JSON.stringify(wire.getState_Line()));
```

### delete

# SCH\_PrimitiveWire.delete() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Delete Wire

## Signature

```typescript
function delete(primitiveIds: string | ISCH_PrimitiveWire | Array<string> | Array<ISCH_PrimitiveWire>): Promise<boolean>;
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

primitiveIds

</td><td>

string \| [ISCH\_PrimitiveWire](./ISCH_PrimitiveWire.md) \| Array&lt;string&gt; \| Array&lt;[ISCH\_PrimitiveWire](./ISCH_PrimitiveWire.md)<!-- -->&gt;

</td><td>

Wire primitive ID or Wire primitive object

</td></tr>
</tbody></table>

## Returns

Promise&lt;boolean&gt;

Delete Whether the operation is successful

## Example

```javascript
// 1. 创建两条待删除的测试导线（随机坐标避免重合，SCH 坐标单位 10mil）
const x = 2000 + Math.floor(Math.random() * 8000);
const y = 2000 + Math.floor(Math.random() * 8000);
const wire1 = await eda.sch_PrimitiveWire.create([x, y, x + 400, y], 'SIG_A');
const wire2 = await eda.sch_PrimitiveWire.create([x, y + 200, x + 400, y + 200], 'SIG_B');

// 2. 记录删除前的导线数量
const beforeCount = (await eda.sch_PrimitiveWire.getAll()).length;

// 3. 分别以 ID 字符串和图元对象两种形式删除两条导线
const deleted1 = await eda.sch_PrimitiveWire.delete(wire1.getState_PrimitiveId());
const deleted2 = await eda.sch_PrimitiveWire.delete(wire2);

// 4. 删除类保留现场（图元已删除，不恢复）
const afterCount = (await eda.sch_PrimitiveWire.getAll()).length;

console.log('deleted by id:', deleted1);
console.log('deleted by object:', deleted2);
console.log('beforeCount:', beforeCount, '→ afterCount:', afterCount);
```

### get

# SCH\_PrimitiveWire.get() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Get Wire

## Signature

```typescript
function get(primitiveIds: string): Promise<ISCH_PrimitiveWire | undefined>;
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

primitiveIds

</td><td>

string

</td><td>

Wire primitive ID, which can be a string or an array of strings. If it is an array, an array is also returned

</td></tr>
</tbody></table>

## Returns

Promise&lt;[ISCH\_PrimitiveWire](./ISCH_PrimitiveWire.md) \| undefined&gt;

Wire primitive object, `undefined` indicates that the retrieval failed

## Example

```javascript
// 1. 创建两条测试导线，分别属于不同网络（随机坐标避免重合，SCH 坐标单位 10mil）
const x = 2000 + Math.floor(Math.random() * 8000);
const y = 2000 + Math.floor(Math.random() * 8000);
const wire1 = await eda.sch_PrimitiveWire.create([x, y, x + 400, y], 'SIG_A');
const wire2 = await eda.sch_PrimitiveWire.create([x, y + 200, x + 400, y + 200], 'SIG_B');

// 2. 传单个 ID 字符串，返回单条导线对象
const single = await eda.sch_PrimitiveWire.get(wire1.getState_PrimitiveId());

// 3. 传 ID 数组，返回导线对象数组（任一 ID 未匹配不影响其它图元的返回）
const arr = await eda.sch_PrimitiveWire.get([wire1.getState_PrimitiveId(), wire2.getState_PrimitiveId()]);

// 4. 清理测试图元（查询类需要清理）
await eda.sch_PrimitiveWire.delete([wire1.getState_PrimitiveId(), wire2.getState_PrimitiveId()]);

console.log('single net:', single.getState_Net());
console.log('array length:', arr.length);
console.log('wire2 net:', arr[1].getState_Net());
```

### get_1

# SCH\_PrimitiveWire.get() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Get Wire

## Signature

```typescript
function get(primitiveIds: Array<string>): Promise<Array<ISCH_PrimitiveWire>>;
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

primitiveIds

</td><td>

Array&lt;string&gt;

</td><td>

Wire primitive ID, which can be a string or an array of strings. If it is an array, an array is also returned

</td></tr>
</tbody></table>

## Returns

Promise&lt;Array&lt;[ISCH\_PrimitiveWire](./ISCH_PrimitiveWire.md)<!-- -->&gt;&gt;

Wire primitive object; an empty array indicates that the retrieval failed

## Remarks

If multiple primitive IDs are passed in, a primitive ID that is not matched will not affect the return of other primitives; that is, fewer primitive objects than the number of primitive IDs passed in may be returned.

### getall

# SCH\_PrimitiveWire.getAll() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Get all Wire

## Signature

```typescript
function getAll(net?: string | Array<string>): Promise<Array<ISCH_PrimitiveWire>>;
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

net

</td><td>

string \| Array&lt;string&gt;

</td><td>

_(Optional)_ Net name

</td></tr>
</tbody></table>

## Returns

Promise&lt;Array&lt;[ISCH\_PrimitiveWire](./ISCH_PrimitiveWire.md)<!-- -->&gt;&gt;

Array of Wire primitive objects

## Example

```javascript
// 1. 创建两条测试导线，分别属于不同网络（随机坐标避免重合，SCH 坐标单位 10mil）
const x = 2000 + Math.floor(Math.random() * 8000);
const y = 2000 + Math.floor(Math.random() * 8000);
const wire1 = await eda.sch_PrimitiveWire.create([x, y, x + 400, y], 'SIG_A');
const wire2 = await eda.sch_PrimitiveWire.create([x, y + 200, x + 400, y + 200], 'SIG_B');
const wire1Id = wire1.getState_PrimitiveId();

// 2. 不传参数，获取当前原理图页上的全部导线
const all = await eda.sch_PrimitiveWire.getAll();

// 3. 传网络名称，只获取该网络的导线
const onlyA = await eda.sch_PrimitiveWire.getAll('SIG_A');

// 4. 清理测试图元（查询类需要清理）
await eda.sch_PrimitiveWire.delete([wire1.getState_PrimitiveId(), wire2.getState_PrimitiveId()]);

console.log('total wires:', all.length);
console.log('marker wire found:', all.some(w => w.getState_PrimitiveId() === wire1Id));
console.log('SIG_A wires:', onlyA.length);
console.log('SIG_A all same net:', onlyA.every(w => w.getState_Net() === 'SIG_A'));
```

### getallprimitiveid

# SCH\_PrimitiveWire.getAllPrimitiveId() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Get all Wire primitive IDs

## Signature

```typescript
function getAllPrimitiveId(net?: string | Array<string>): Promise<Array<string>>;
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

net

</td><td>

string \| Array&lt;string&gt;

</td><td>

_(Optional)_ Net name

</td></tr>
</tbody></table>

## Returns

Promise&lt;Array&lt;string&gt;&gt;

Array of Wire primitive IDs

## Example

```javascript
// 1. 创建两条测试导线，分别属于不同网络（随机坐标避免重合，SCH 坐标单位 10mil）
const x = 2000 + Math.floor(Math.random() * 8000);
const y = 2000 + Math.floor(Math.random() * 8000);
const wire1 = await eda.sch_PrimitiveWire.create([x, y, x + 400, y], 'SIG_A');
const wire2 = await eda.sch_PrimitiveWire.create([x, y + 200, x + 400, y + 200], 'SIG_B');
const wire1Id = wire1.getState_PrimitiveId();

// 2. 不传参数，获取全部导线的图元 ID
const allIds = await eda.sch_PrimitiveWire.getAllPrimitiveId();

// 3. 传网络名称，只获取该网络导线的图元 ID
const onlyAIds = await eda.sch_PrimitiveWire.getAllPrimitiveId('SIG_A');

// 4. 清理测试图元（查询类需要清理）
await eda.sch_PrimitiveWire.delete([wire1.getState_PrimitiveId(), wire2.getState_PrimitiveId()]);

console.log('total wire ids:', allIds.length);
console.log('marker id in list:', allIds.includes(wire1Id));
console.log('SIG_A id count:', onlyAIds.length);
console.log('SIG_A contains marker:', onlyAIds.includes(wire1Id));
```

### modify

# SCH\_PrimitiveWire.modify() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

Modify Wire

## Signature

```typescript
function modify(
	primitiveId: string | ISCH_PrimitiveWire,
	property: ISCH_PrimitiveWireModifyOptions,
): Promise<ISCH_PrimitiveWire | undefined>;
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

primitiveId

</td><td>

string \| [ISCH\_PrimitiveWire](./ISCH_PrimitiveWire.md)

</td><td>

Wire primitive ID or Wire primitive object

</td></tr>
<tr><td>

property

</td><td>

[ISCH\_PrimitiveWireModifyOptions](../interfaces/ISCH_PrimitiveWireModifyOptions.md)

</td><td>

Modify Parameter

</td></tr>
</tbody></table>

## Returns

Promise&lt;[ISCH\_PrimitiveWire](./ISCH_PrimitiveWire.md) \| undefined&gt;

Wire primitive object

## Example

```javascript
// 1. 创建待修改的测试导线（随机坐标避免与画布已有导线重合）
const x = 2000 + Math.floor(Math.random() * 8000);
const y = 2000 + Math.floor(Math.random() * 8000);
const wire = await eda.sch_PrimitiveWire.create([x, y, x + 400, y], 'SIG_A', '#FF0000', 6, 1);
const wireId = wire.getState_PrimitiveId();

// 2. 读取修改前的网络、线宽与颜色
const beforeNet = wire.getState_Net();
const beforeWidth = wire.getState_LineWidth();
const beforeColor = wire.getState_Color();

// 3. 批量修改：网络 SIG_A → SIG_B、线宽 6 → 10、颜色改为绿色，路径改为向右再向上的 L 形
await eda.sch_PrimitiveWire.modify(wireId, {
	line: [[x, y, x + 400, y], [x + 400, y, x + 400, y + 200]],
	net: 'SIG_B',
	lineWidth: 10,
	color: '#00AA00',
});

// 4. modify 返回后需要重新 get() 才能读到画布上的最新值（Line 是规格化坐标，只打印不断言）
const refreshed = await eda.sch_PrimitiveWire.get(wireId);

// 5. 修改类保留现场，供观察修改结果
console.log('primitiveId:', wireId);
console.log('net:', beforeNet, '→', refreshed.getState_Net());
console.log('lineWidth:', beforeWidth, '→', refreshed.getState_LineWidth());
console.log('color:', beforeColor, '→', refreshed.getState_Color());
console.log('line:', JSON.stringify(refreshed.getState_Line()));
```
