# ISCH\_DocumentAutoRoutingOptions interface

自动布线参数

## Signature

```typescript
interface ISCH_DocumentAutoRoutingOptions
```

## Remarks

不传入时对所有未布线的网络进行自动布线；网表键以 `getState_UniqueId()` 为准，新建元件在 `save()` 前可能返回空串， 需要稳定键时请先 `save()` 或显式传入 `netlist` 自建网表源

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

[designatorDeviceTypeMap?](./ISCH_DocumentAutoRoutingOptions.md)

</td><td>

</td><td>

Record&lt;string, 'resistor' \| 'capacitor' \| 'inductive' \| 'diode' \| 'triode' \| 'oscillator' \| 'chip' \| 'otherDevice'&gt;

</td><td>

_(Optional)_ 位号到器件类型的映射

</td></tr>
<tr><td>

[netlist?](./ISCH_DocumentAutoRoutingOptions.md)

</td><td>

</td><td>

{ component: Record&lt;string, { pinInfoMap: Record&lt;string, { name: string; number: string; net: string; props: { 'Pin Number': string } }&gt; }&gt; }

</td><td>

_(Optional)_ 网表源

结构为 `component` → 器件唯一 ID → 引脚信息 `pinInfoMap`<!-- -->：引脚名称、编号、所连网络与 `Pin Number` 属性

</td></tr>
<tr><td>

[uuids?](./ISCH_DocumentAutoRoutingOptions.md)

</td><td>

</td><td>

Array&lt;string&gt;

</td><td>

_(Optional)_ 参与自动布线的对象 UUID 列表

</td></tr>
</tbody></table>

---

## Property Details

### designatordevicetypemap

# ISCH\_DocumentAutoRoutingOptions.designatorDeviceTypeMap property

位号到器件类型的映射

## Signature

```typescript
designatorDeviceTypeMap?: Record<string, 'resistor' | 'capacitor' | 'inductive' | 'diode' | 'triode' | 'oscillator' | 'chip' | 'otherDevice'>;
```

### netlist

# ISCH\_DocumentAutoRoutingOptions.netlist property

网表源

结构为 `component` → 器件唯一 ID → 引脚信息 `pinInfoMap`<!-- -->：引脚名称、编号、所连网络与 `Pin Number` 属性

## Signature

```typescript
netlist?: { component: Record<string, { pinInfoMap: Record<string, { name: string; number: string; net: string; props: { 'Pin Number': string } }> }> };
```

### uuids

# ISCH\_DocumentAutoRoutingOptions.uuids property

参与自动布线的对象 UUID 列表

## Signature

```typescript
uuids?: Array<string>;
```
