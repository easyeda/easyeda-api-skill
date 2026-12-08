# IPCB\_AutoRouteEngineConfig interface

极速引擎布线配置

## Signature

```typescript
interface IPCB_AutoRouteEngineConfig
```

## Remarks

只包含规则与策略，不包含几何与网络连接关系

全部字段均可省略：未写的字段走继承 / 引擎默认值，最小合法配置为 `{}`

普通对象递归合并，\*\*数组整体替换\*\*；`null` 会替换默认值而非表示继承，需要继承时请删除该字段

长度类字段单位为 \*\*mil\*\*（`1 mm = 39.37007874 mil`<!-- -->）；网格计数、搜索预算、代价与时间类字段为无量纲值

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

[classes?](./IPCB_AutoRouteEngineConfig.md)

</td><td>

</td><td>

Array&lt;[IPCB\_AutoRouteNetClass](./IPCB_AutoRouteNetClass.md)<!-- -->&gt;

</td><td>

_(Optional)_ 单端网络类，首匹配生效

</td></tr>
<tr><td>

[cluster?](./IPCB_AutoRouteEngineConfig.md)

</td><td>

</td><td>

Array&lt;number&gt;

</td><td>

_(Optional)_ 局部重排半径列表（mil）

</td></tr>
<tr><td>

[clusterTries?](./IPCB_AutoRouteEngineConfig.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 局部重排尝试次数

</td></tr>
<tr><td>

[corner?](./IPCB_AutoRouteEngineConfig.md)

</td><td>

</td><td>

\{ chamfer?: number; \}

</td><td>

_(Optional)_ 拐角平滑

</td></tr>
<tr><td>

[cost?](./IPCB_AutoRouteEngineConfig.md)

</td><td>

</td><td>

\{ via?: number; turn45?: number; shortRun?: number; neck?: number; guard?: number; rip?: number; corridor?: number; corridorVia?: number; hist?: number; histVia?: number; histRadius?: number; \}

</td><td>

_(Optional)_ 代价参数（无量纲）

</td></tr>
<tr><td>

[extraPairs?](./IPCB_AutoRouteEngineConfig.md)

</td><td>

</td><td>

Array&lt;{ name: string; p: string; n: string }&gt;

</td><td>

_(Optional)_ 追加或覆盖差分对定义（`p` / `n` 必须是真实且不同的网络名）

</td></tr>
<tr><td>

[fan?](./IPCB_AutoRouteEngineConfig.md)

</td><td>

</td><td>

\{ exit?: number; icExit?: number; icPadMax?: number; apron?: number; apronCost?: number; pairExit?: number; reserveLen?: number; reserve?: boolean; bigPad?: number; \}

</td><td>

_(Optional)_ 扇出与逃线

</td></tr>
<tr><td>

[grid?](./IPCB_AutoRouteEngineConfig.md)

</td><td>

</td><td>

\{ pitch?: number; maxNodes?: number; alignTo?: string \| null; \}

</td><td>

_(Optional)_ 网格参数

</td></tr>
<tr><td>

[ground?](./IPCB_AutoRouteEngineConfig.md)

</td><td>

</td><td>

\{ pattern?: string; epVias?: \{ pitch?: number; max?: number \}; noDrop?: number; dropCost?: number; stitch?: \{ pairs?: \{ pitch?: number; offset?: number \}; fill?: \{ pitch?: number \}; net?: string \| null; when?: string \}; \}

</td><td>

_(Optional)_ 地孔 / 缝合策略

</td></tr>
<tr><td>

[keepExisting?](./IPCB_AutoRouteEngineConfig.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否导入现有走线 / 过孔作为保留铜（只输出新增铜）

</td></tr>
<tr><td>

[layers?](./IPCB_AutoRouteEngineConfig.md)

</td><td>

</td><td>

Array&lt;[IPCB\_AutoRouteLayerOption](./IPCB_AutoRouteLayerOption.md)<!-- -->&gt;

</td><td>

_(Optional)_ 层策略

</td></tr>
<tr><td>

[maxRip?](./IPCB_AutoRouteEngineConfig.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 是否进入主协商分支的判据值

</td></tr>
<tr><td>

[order?](./IPCB_AutoRouteEngineConfig.md)

</td><td>

</td><td>

\{ localSpan?: number; \}

</td><td>

_(Optional)_ 布线次序

</td></tr>
<tr><td>

[pair?](./IPCB_AutoRouteEngineConfig.md)

</td><td>

</td><td>

{ maxTermDist?: number; viaCost?: number; turn?: number; window?: number; direct?: number; lattice?: number; rounds?: number; order?: Array&lt;string&gt; \| null; skew?: number; corridor?: number; twist?: boolean; maxStates?: number; bump?: { h?: number; flat?: number }; }

</td><td>

_(Optional)_ 差分引擎参数

</td></tr>
<tr><td>

[pairClasses?](./IPCB_AutoRouteEngineConfig.md)

</td><td>

</td><td>

Array&lt;[IPCB\_AutoRoutePairClass](./IPCB_AutoRoutePairClass.md)<!-- -->&gt;

</td><td>

_(Optional)_ 差分对类，首匹配生效

</td></tr>
<tr><td>

[pfPasses?](./IPCB_AutoRouteEngineConfig.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 主协商 pass 数

</td></tr>
<tr><td>

[pours?](./IPCB_AutoRouteEngineConfig.md)

</td><td>

</td><td>

Array&lt;{ layer: number; net: string }&gt;

</td><td>

_(Optional)_ 待写回的整板正片铺铜声明

</td></tr>
<tr><td>

[power?](./IPCB_AutoRouteEngineConfig.md)

</td><td>

</td><td>

\{ decouple?: boolean; capPattern?: string; icMinPads?: number; maxCapDist?: number; capShare?: number; \}

</td><td>

_(Optional)_ 去耦策略

</td></tr>
<tr><td>

[rounds?](./IPCB_AutoRouteEngineConfig.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 剩余网络重布轮数

</td></tr>
<tr><td>

[rules?](./IPCB_AutoRouteEngineConfig.md)

</td><td>

</td><td>

\{ clearance?: number; padClearance?: number; edge?: number; holeToHole?: number; width?: number; via?: \{ d?: number; h?: number \}; viaInPadMin?: number; viaPadGap?: number; \}

</td><td>

_(Optional)_ 设计规则覆盖（mil）

</td></tr>
<tr><td>

[skipNets?](./IPCB_AutoRouteEngineConfig.md)

</td><td>

</td><td>

Array&lt;string&gt;

</td><td>

_(Optional)_ 跳过网络名模式数组

</td></tr>
<tr><td>

[skipPairs?](./IPCB_AutoRouteEngineConfig.md)

</td><td>

</td><td>

Array&lt;string&gt;

</td><td>

_(Optional)_ 排除差分身份的模式数组（P/N 仍可能作为单端布线）

</td></tr>
</tbody></table>

---

## Property Details

### classes

# IPCB\_AutoRouteEngineConfig.classes property

单端网络类，首匹配生效

## Signature

```typescript
classes?: Array<IPCB_AutoRouteNetClass>;
```

### cluster

# IPCB\_AutoRouteEngineConfig.cluster property

局部重排半径列表（mil）

## Signature

```typescript
cluster?: Array<number>;
```

### clustertries

# IPCB\_AutoRouteEngineConfig.clusterTries property

局部重排尝试次数

## Signature

```typescript
clusterTries?: number;
```

### corner

# IPCB\_AutoRouteEngineConfig.corner property

拐角平滑

## Signature

```typescript
corner?: {
		chamfer?: number;
	};
```

### cost

# IPCB\_AutoRouteEngineConfig.cost property

代价参数（无量纲）

## Signature

```typescript
cost?: {
		via?: number;
		turn45?: number;
		shortRun?: number;
		neck?: number;
		guard?: number;
		rip?: number;
		corridor?: number;
		corridorVia?: number;
		hist?: number;
		histVia?: number;
		histRadius?: number;
	};
```

### extrapairs

# IPCB\_AutoRouteEngineConfig.extraPairs property

追加或覆盖差分对定义（`p` / `n` 必须是真实且不同的网络名）

## Signature

```typescript
extraPairs?: Array<{ name: string; p: string; n: string }>;
```

### fan

# IPCB\_AutoRouteEngineConfig.fan property

扇出与逃线

## Signature

```typescript
fan?: {
		exit?: number;
		icExit?: number;
		icPadMax?: number;
		apron?: number;
		apronCost?: number;
		pairExit?: number;
		reserveLen?: number;
		reserve?: boolean;
		bigPad?: number;
	};
```

### grid

# IPCB\_AutoRouteEngineConfig.grid property

网格参数

## Signature

```typescript
grid?: {
		pitch?: number;
		maxNodes?: number;
		alignTo?: string | null;
	};
```

### ground

# IPCB\_AutoRouteEngineConfig.ground property

地孔 / 缝合策略

## Signature

```typescript
ground?: {
		pattern?: string;
		epVias?: { pitch?: number; max?: number };
		noDrop?: number;
		dropCost?: number;
		stitch?: { pairs?: { pitch?: number; offset?: number }; fill?: { pitch?: number }; net?: string | null; when?: string };
	};
```

### keepexisting

# IPCB\_AutoRouteEngineConfig.keepExisting property

是否导入现有走线 / 过孔作为保留铜（只输出新增铜）

## Signature

```typescript
keepExisting?: boolean;
```

### layers

# IPCB\_AutoRouteEngineConfig.layers property

层策略

## Signature

```typescript
layers?: Array<IPCB_AutoRouteLayerOption>;
```

## Remarks

每项必须有数字型 `id`<!-- -->，按 `id` 匹配叠层中的实际铜层；未列出的层按叠层类型取默认值

请一律写成数组 `[{ id: 1, dir: 'V' }]`<!-- -->。以「层 ID 字符串为键的对象」是旧写法，类型上已不再接受， 且极易写错：键写成层名、多包一层 `layers`<!-- -->、数组项漏填 `id` 都不会报错，只是该层策略静默不生效， 调用方很难自查

### maxrip

# IPCB\_AutoRouteEngineConfig.maxRip property

是否进入主协商分支的判据值

## Signature

```typescript
maxRip?: number;
```

### order

# IPCB\_AutoRouteEngineConfig.order property

布线次序

## Signature

```typescript
order?: {
		localSpan?: number;
	};
```

### pair

# IPCB\_AutoRouteEngineConfig.pair property

差分引擎参数

## Signature

```typescript
pair?: {
		maxTermDist?: number;
		viaCost?: number;
		turn?: number;
		window?: number;
		direct?: number;
		lattice?: number;
		rounds?: number;
		order?: Array<string> | null;
		skew?: number;
		corridor?: number;
		twist?: boolean;
		maxStates?: number;
		bump?: { h?: number; flat?: number };
	};
```

### pairclasses

# IPCB\_AutoRouteEngineConfig.pairClasses property

差分对类，首匹配生效

## Signature

```typescript
pairClasses?: Array<IPCB_AutoRoutePairClass>;
```

### pfpasses

# IPCB\_AutoRouteEngineConfig.pfPasses property

主协商 pass 数

## Signature

```typescript
pfPasses?: number;
```

### pours

# IPCB\_AutoRouteEngineConfig.pours property

待写回的整板正片铺铜声明

## Signature

```typescript
pours?: Array<{ layer: number; net: string }>;
```

### power

# IPCB\_AutoRouteEngineConfig.power property

去耦策略

## Signature

```typescript
power?: {
		decouple?: boolean;
		capPattern?: string;
		icMinPads?: number;
		maxCapDist?: number;
		capShare?: number;
	};
```

### rounds

# IPCB\_AutoRouteEngineConfig.rounds property

剩余网络重布轮数

## Signature

```typescript
rounds?: number;
```

### rules

# IPCB\_AutoRouteEngineConfig.rules property

设计规则覆盖（mil）

## Signature

```typescript
rules?: {
		clearance?: number;
		padClearance?: number;
		edge?: number;
		holeToHole?: number;
		width?: number;
		via?: { d?: number; h?: number };
		viaInPadMin?: number;
		viaPadGap?: number;
	};
```

## Remarks

常规信号建议继承工程 DRC，只在有明确依据时覆写

### skipnets

# IPCB\_AutoRouteEngineConfig.skipNets property

跳过网络名模式数组

## Signature

```typescript
skipNets?: Array<string>;
```

### skippairs

# IPCB\_AutoRouteEngineConfig.skipPairs property

排除差分身份的模式数组（P/N 仍可能作为单端布线）

## Signature

```typescript
skipPairs?: Array<string>;
```
