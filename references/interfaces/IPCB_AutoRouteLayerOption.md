# IPCB\_AutoRouteLayerOption interface

极速引擎单层策略

## Signature

```typescript
interface IPCB_AutoRouteLayerOption
```

## Remarks

作为数组元素配置在 [IPCB\_AutoRouteEngineConfig.layers](./IPCB_AutoRouteEngineConfig.md) 中，`id` 用于匹配 PCB 叠层里的实际铜层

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

[bias?](./IPCB_AutoRouteLayerOption.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 非偏好方向的附加代价

</td></tr>
<tr><td>

[cost?](./IPCB_AutoRouteLayerOption.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 层长度代价倍率

</td></tr>
<tr><td>

[dir?](./IPCB_AutoRouteLayerOption.md)

</td><td>

</td><td>

'H' \| 'V' \| null

</td><td>

_(Optional)_ 方向偏好

</td></tr>
<tr><td>

[id](./IPCB_AutoRouteLayerOption.md)

</td><td>

</td><td>

number

</td><td>

层 ID，必须与 PCB 叠层中的铜层 ID 一致；缺失或写错该层策略不生效

</td></tr>
<tr><td>

[net?](./IPCB_AutoRouteLayerOption.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 单个平面网络名

</td></tr>
<tr><td>

[nets?](./IPCB_AutoRouteLayerOption.md)

</td><td>

</td><td>

Array&lt;string&gt;

</td><td>

_(Optional)_ 平面网络名列表

</td></tr>
<tr><td>

[use?](./IPCB_AutoRouteLayerOption.md)

</td><td>

</td><td>

'signal' \| 'plane' \| 'none'

</td><td>

_(Optional)_ 层用途：走线 / 平面 / 不走线

</td></tr>
</tbody></table>

---

## Property Details

### bias

# IPCB\_AutoRouteLayerOption.bias property

非偏好方向的附加代价

## Signature

```typescript
bias?: number;
```

### cost

# IPCB\_AutoRouteLayerOption.cost property

层长度代价倍率

## Signature

```typescript
cost?: number;
```

### dir

# IPCB\_AutoRouteLayerOption.dir property

方向偏好

## Signature

```typescript
dir?: 'H' | 'V' | null;
```

### id

# IPCB\_AutoRouteLayerOption.id property

层 ID，必须与 PCB 叠层中的铜层 ID 一致；缺失或写错该层策略不生效

## Signature

```typescript
id: number;
```

### net

# IPCB\_AutoRouteLayerOption.net property

单个平面网络名

## Signature

```typescript
net?: string;
```

### nets

# IPCB\_AutoRouteLayerOption.nets property

平面网络名列表

## Signature

```typescript
nets?: Array<string>;
```

### use

# IPCB\_AutoRouteLayerOption.use property

层用途：走线 / 平面 / 不走线

## Signature

```typescript
use?: 'signal' | 'plane' | 'none';
```
