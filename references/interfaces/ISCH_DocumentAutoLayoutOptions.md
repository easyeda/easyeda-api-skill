# ISCH\_DocumentAutoLayoutOptions interface

自动布局参数

## Signature

```typescript
interface ISCH_DocumentAutoLayoutOptions
```

## Remarks

不传入时对所有器件进行自动布局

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

[designatorDeviceTypeMap?](./ISCH_DocumentAutoLayoutOptions.md)

</td><td>

</td><td>

Record&lt;string, 'resistor' \| 'capacitor' \| 'inductive' \| 'diode' \| 'triode' \| 'oscillator' \| 'chip' \| 'otherDevice'&gt;

</td><td>

_(Optional)_ 位号到器件类型的映射

</td></tr>
<tr><td>

[netlist?](./ISCH_DocumentAutoLayoutOptions.md)

</td><td>

</td><td>

{ component: Record&lt;string, { pinInfoMap: Record&lt;string, { name: string; number: string; net: string; props: { 'Pin Number': string } }&gt; }&gt; }

</td><td>

_(Optional)_ 网表源

结构为 `component` → 器件唯一 ID → 引脚信息 `pinInfoMap`<!-- -->：引脚名称、编号、所连网络与 `Pin Number` 属性

</td></tr>
<tr><td>

[uuids?](./ISCH_DocumentAutoLayoutOptions.md)

</td><td>

</td><td>

Array&lt;string&gt;

</td><td>

_(Optional)_ 参与自动布局的对象 UUID 列表

</td></tr>
</tbody></table>

---

## Property Details

### designatordevicetypemap

# ISCH\_DocumentAutoLayoutOptions.designatorDeviceTypeMap property

位号到器件类型的映射

## Signature

```typescript
designatorDeviceTypeMap?: Record<string, 'resistor' | 'capacitor' | 'inductive' | 'diode' | 'triode' | 'oscillator' | 'chip' | 'otherDevice'>;
```

### netlist

# ISCH\_DocumentAutoLayoutOptions.netlist property

网表源

结构为 `component` → 器件唯一 ID → 引脚信息 `pinInfoMap`<!-- -->：引脚名称、编号、所连网络与 `Pin Number` 属性

## Signature

```typescript
netlist?: { component: Record<string, { pinInfoMap: Record<string, { name: string; number: string; net: string; props: { 'Pin Number': string } }> }> };
```

### uuids

# ISCH\_DocumentAutoLayoutOptions.uuids property

参与自动布局的对象 UUID 列表

## Signature

```typescript
uuids?: Array<string>;
```
