# IPCB\_AutoRoutingProps interface

Auto routing props

## Signature

```typescript
interface IPCB_AutoRoutingProps
```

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

[cornerStyle?](./IPCB_AutoRoutingProps.md)

</td><td>

</td><td>

[EPCB\_AutoRoutingCornerStyle](../enums/EPCB_AutoRoutingCornerStyle.md)

</td><td>

_(Optional)_ 布线拐角风格

</td></tr>
<tr><td>

[engineConfig?](./IPCB_AutoRoutingProps.md)

</td><td>

</td><td>

[IPCB\_AutoRouteEngineConfig](./IPCB_AutoRouteEngineConfig.md)

</td><td>

_(Optional)_ 极速模式布线配置

</td></tr>
<tr><td>

[existingPrimitiveMode?](./IPCB_AutoRoutingProps.md)

</td><td>

</td><td>

[EPCB\_AutoRoutingExistingPrimitiveMode](../enums/EPCB_AutoRoutingExistingPrimitiveMode.md)

</td><td>

_(Optional)_ 已有导线/过孔的处理方式

</td></tr>
<tr><td>

[ignoreNets?](./IPCB_AutoRoutingProps.md)

</td><td>

</td><td>

Array&lt;string&gt;

</td><td>

_(Optional)_ 忽略网络

</td></tr>
<tr><td>

[layers?](./IPCB_AutoRoutingProps.md)

</td><td>

</td><td>

Array&lt;[TPCB\_LayersOfCopper](../types/TPCB_LayersOfCopper.md)<!-- -->&gt;

</td><td>

_(Optional)_ 布线图层

</td></tr>
<tr><td>

[optimization?](./IPCB_AutoRoutingProps.md)

</td><td>

</td><td>

[EPCB\_AutoRoutingOptimization](../enums/EPCB_AutoRoutingOptimization.md)

</td><td>

_(Optional)_ 效果优先级

</td></tr>
<tr><td>

[RoutingNets?](./IPCB_AutoRoutingProps.md)

</td><td>

</td><td>

'selected' \| 'selectedComponents' \| Array&lt;string&gt;

</td><td>

_(Optional)_ 布线网络

</td></tr>
</tbody></table>

---

## Property Details

### cornerstyle

# IPCB\_AutoRoutingProps.cornerStyle property

布线拐角风格

## Signature

```typescript
cornerStyle?: EPCB_AutoRoutingCornerStyle;
```

## Remarks

指定自动布线使用的拐角风格，默认为 45 度

### engineconfig

# IPCB\_AutoRoutingProps.engineConfig property

极速模式布线配置

## Signature

```typescript
engineConfig?: IPCB_AutoRouteEngineConfig;
```

## Remarks

仅在 `optimization` 为 [EPCB\_AutoRoutingOptimization.ULTRA\_FAST](../enums/EPCB_AutoRoutingOptimization.md) 时生效，其它优化目标忽略本字段

本字段只描述规则与策略，不描述几何与网络连接。叠层、焊盘坐标、网络表与已有铜都由接口在调用时从当前 PCB 实时读取， 因此不需要把几何数据写入本字段

\*\*源数据从哪里取\*\*：本字段的每个值都应来自当前 PCB 的真实板况，按下表读取。表中「取值位置」是返回对象内的字段路径； 注意 `Track` 之类的字段存的是\*\*规则名称字符串而非数值\*\*，需按下一节说明二次查询

\| 本字段 \| 源接口 \| 取值位置 \| \| \-\-\- \| \-\-\- \| \-\-\- \| \| `layers[].id` \| [PCB\_Layer.getAllLayers()](../classes/PCB_Layer.md) \| 过滤 `type === 'SIGNAL'` 后取 `id`<!-- -->；结果含停用内层（`layerStatus !== 1`<!-- -->），不可全取 \| \| `layers[].use` \| [PCB\_Layer.getAllLayers()](../classes/PCB_Layer.md) \| `type === 'PLANE'` 时填 `'plane'`<!-- -->；要走线的信号层填 `'signal'`<!-- -->，禁布层填 `'none'` \| \| `classes[].nets` \| [PCB\_Drc.getAllNetClasses()](../classes/PCB_Drc.md) \| 网络类的 `nets`<!-- -->；需要未分类网络时用 [PCB\_Net.getAllNetName()](../classes/PCB_Net.md) \| \| `classes[].width` / `neck` \| [PCB\_Drc.getCurrentRuleConfiguration()](../classes/PCB_Drc.md) \| `config.Physics.Track[规则名].form.data[层ID].defaultValue` / `.minValue` \| \| `pairClasses[].pairs` \| [PCB\_Drc.getAllDifferentialPairs()](../classes/PCB_Drc.md) \| `name` 或 `positiveNet` \| \| `pairClasses[].width` / `gap` \| [PCB\_Drc.getCurrentRuleConfiguration()](../classes/PCB_Drc.md) \| `config.Physics['Differential Pair'][规则名].form.strokeWidthTables.data[层ID][1]` / `.diffPairSpacingTables.data[层ID][1]` \| \| `rules.clearance` / `padClearance` \| [PCB\_Drc.getCurrentRuleConfiguration()](../classes/PCB_Drc.md) \| `config.Spacing['Safe Spacing']` 的间距矩阵，取 `Track` 与 `Track` / `SMD Pad` / `TH Pad` 的交叉格 \| \| `rules.edge` \| [PCB\_Drc.getCurrentRuleConfiguration()](../classes/PCB_Drc.md) \| 同一间距矩阵中 `Board Outline` 与 `Track` 的交叉格 \| \| `rules.via` \| [PCB\_Drc.getCurrentRuleConfiguration()](../classes/PCB_Drc.md) \| `config.Physics['Via Size'].form` 的 `viaOuterdiameterDefault` / `viaInnerdiameterDefault`<!-- -->，字段名即表明是\*\*直径\*\* \| \| `rules.holeToHole` \| [PCB\_Drc.getCurrentRuleConfiguration()](../classes/PCB_Drc.md) \| `config.Spacing['Other Spacing'].form.hole2Hole` \| \| `pours` \| `pcb_PrimitivePour.getAll()` \| 已有铺铜的 `layer` / `net`<!-- -->；也可改用 `layers[].use = 'plane'` 交由引擎生成 \|

\*\*规则名二次查询\*\*：[PCB\_Drc.getNetRules()](../classes/PCB_Drc.md) 返回的 `Track` / `Via Size` / `Differential Pair` 等字段值是\*\*规则配置中的规则名\*\* （字符串），`'default'` 表示走默认规则、`null` 表示未设置，两者都不是线宽数值。要拿到实际数值，必须用该规则名到 [PCB\_Drc.getCurrentRuleConfiguration()](../classes/PCB_Drc.md) 的 `config` 中按名查表。网络类条目的规则字段与它的 `sub` 成员各自存一份，可能不同， 以类条目为准

长度类字段一律为 \*\*mil\*\*；网格计数、搜索预算、代价与时间类字段为无量纲值，不可按长度换算

数组字段为整体替换而非按名称合并，改写 `classes` / `pairClasses` 时必须保留仍需的条目

ADD since EDA v4.1.106

### existingprimitivemode

# IPCB\_AutoRoutingProps.existingPrimitiveMode property

已有导线/过孔的处理方式

## Signature

```typescript
existingPrimitiveMode?: EPCB_AutoRoutingExistingPrimitiveMode;
```

## Remarks

指定对画布上已有导线和过孔的处理方式，默认为保留

### ignorenets

# IPCB\_AutoRoutingProps.ignoreNets property

忽略网络

## Signature

```typescript
ignoreNets?: Array<string>;
```

## Remarks

指定需要忽略（不参与自动布线）的网络名称数组；如不传入，则不忽略任何网络

### layers

# IPCB\_AutoRoutingProps.layers property

布线图层

## Signature

```typescript
layers?: Array<TPCB_LayersOfCopper>;
```

## Remarks

指定允许参与自动布线的图层 ID 数组；如不传入，则使用当前 PCB 的所有可用信号层

### optimization

# IPCB\_AutoRoutingProps.optimization property

效果优先级

## Signature

```typescript
optimization?: EPCB_AutoRoutingOptimization;
```

## Remarks

指定自动布线的优化目标，默认为布通率

### routingnets

# IPCB\_AutoRoutingProps.RoutingNets property

布线网络

## Signature

```typescript
RoutingNets?: 'selected' | 'selectedComponents' | Array<string>;
```

## Remarks

指定需要参与自动布线的网络名称数组；如不传入或传入空数组，则对所有未布线的网络进行自动布线
