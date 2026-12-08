# ISCH\_PrimitiveComponentModifyOptions interface

器件修改参数

## Signature

```typescript
interface ISCH_PrimitiveComponentModifyOptions
```

## Remarks

未传入（或传 `undefined`<!-- -->）的字段保持原值不变；`string | null` 类型的字段传 `null` 表示将对应属性置空， 传空字符串 `''` 时按未传入处理（保持原值）。`symbol` / `footprint` 传 `null` 表示不修改该项（符号 / 封装不可清空为空）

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

[addIntoBom?](./ISCH_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否加入 BOM

</td></tr>
<tr><td>

[addIntoPcb?](./ISCH_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否转到 PCB

</td></tr>
<tr><td>

[designator?](./ISCH_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 位号，`null` 表示置空

</td></tr>
<tr><td>

[footprint?](./ISCH_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

[ISCH\_PrimitiveComponentModifyFootprintOptions](./ISCH_PrimitiveComponentModifyFootprintOptions.md) \| null

</td><td>

_(Optional)_ 切换到同一器件绑定的另一个封装（[ISCH\_PrimitiveComponentModifyFootprintOptions](./ISCH_PrimitiveComponentModifyFootprintOptions.md)<!-- -->）

</td></tr>
<tr><td>

[manufacturer?](./ISCH_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 制造商，`null` 表示置空

</td></tr>
<tr><td>

[manufacturerId?](./ISCH_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 制造商编号，`null` 表示置空

</td></tr>
<tr><td>

[mirror?](./ISCH_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否镜像

</td></tr>
<tr><td>

[name?](./ISCH_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 名称，`null` 表示置空

</td></tr>
<tr><td>

[otherProperty?](./ISCH_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

Record&lt;string, string \| number \| boolean&gt;

</td><td>

_(Optional)_ 自定义属性键值对，仅覆盖显式传入的键，未传入的已有属性保持原值

</td></tr>
<tr><td>

[rotation?](./ISCH_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 旋转角度

</td></tr>
<tr><td>

[subPartName?](./ISCH_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 子部件名称

</td></tr>
<tr><td>

[supplier?](./ISCH_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 供应商，`null` 表示置空

</td></tr>
<tr><td>

[supplierId?](./ISCH_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 供应商编号，`null` 表示置空

</td></tr>
<tr><td>

[symbol?](./ISCH_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

[ISCH\_PrimitiveComponentModifySymbolOptions](./ISCH_PrimitiveComponentModifySymbolOptions.md) \| null

</td><td>

_(Optional)_ 切换到同一器件绑定的另一个符号（[ISCH\_PrimitiveComponentModifySymbolOptions](./ISCH_PrimitiveComponentModifySymbolOptions.md)<!-- -->）

</td></tr>
<tr><td>

[uniqueId?](./ISCH_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 唯一 ID，`null` 表示置空

</td></tr>
<tr><td>

[x?](./ISCH_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 坐标 X

</td></tr>
<tr><td>

[y?](./ISCH_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 坐标 Y

</td></tr>
</tbody></table>

---

## Property Details

### addintobom

# ISCH\_PrimitiveComponentModifyOptions.addIntoBom property

是否加入 BOM

## Signature

```typescript
addIntoBom?: boolean;
```

### addintopcb

# ISCH\_PrimitiveComponentModifyOptions.addIntoPcb property

是否转到 PCB

## Signature

```typescript
addIntoPcb?: boolean;
```

### designator

# ISCH\_PrimitiveComponentModifyOptions.designator property

位号，`null` 表示置空

## Signature

```typescript
designator?: string | null;
```

### footprint

# ISCH\_PrimitiveComponentModifyOptions.footprint property

切换到同一器件绑定的另一个封装（[ISCH\_PrimitiveComponentModifyFootprintOptions](./ISCH_PrimitiveComponentModifyFootprintOptions.md)<!-- -->）

## Signature

```typescript
footprint?: ISCH_PrimitiveComponentModifyFootprintOptions | null;
```

## Remarks

给出 `uuid` + `libraryUuid` 时切换到该库内封装； 只给 `name`<!-- -->（纯文本）时按优先库路径匹配同名封装。 传 `null` 表示不修改该项。

ADD since EDA v5

### manufacturer

# ISCH\_PrimitiveComponentModifyOptions.manufacturer property

制造商，`null` 表示置空

## Signature

```typescript
manufacturer?: string | null;
```

### manufacturerid

# ISCH\_PrimitiveComponentModifyOptions.manufacturerId property

制造商编号，`null` 表示置空

## Signature

```typescript
manufacturerId?: string | null;
```

### mirror

# ISCH\_PrimitiveComponentModifyOptions.mirror property

是否镜像

## Signature

```typescript
mirror?: boolean;
```

### name

# ISCH\_PrimitiveComponentModifyOptions.name property

名称，`null` 表示置空

## Signature

```typescript
name?: string | null;
```

### otherproperty

# ISCH\_PrimitiveComponentModifyOptions.otherProperty property

自定义属性键值对，仅覆盖显式传入的键，未传入的已有属性保持原值

## Signature

```typescript
otherProperty?: Record<string, string | number | boolean>;
```

### rotation

# ISCH\_PrimitiveComponentModifyOptions.rotation property

旋转角度

## Signature

```typescript
rotation?: number;
```

### subpartname

# ISCH\_PrimitiveComponentModifyOptions.subPartName property

子部件名称

## Signature

```typescript
subPartName?: string;
```

### supplier

# ISCH\_PrimitiveComponentModifyOptions.supplier property

供应商，`null` 表示置空

## Signature

```typescript
supplier?: string | null;
```

### supplierid

# ISCH\_PrimitiveComponentModifyOptions.supplierId property

供应商编号，`null` 表示置空

## Signature

```typescript
supplierId?: string | null;
```

### symbol

# ISCH\_PrimitiveComponentModifyOptions.symbol property

切换到同一器件绑定的另一个符号（[ISCH\_PrimitiveComponentModifySymbolOptions](./ISCH_PrimitiveComponentModifySymbolOptions.md)<!-- -->）

## Signature

```typescript
symbol?: ISCH_PrimitiveComponentModifySymbolOptions | null;
```

## Remarks

给出 `uuid` + `libraryUuid` 时切换到该库内符号； 只给 `name`<!-- -->（纯文本）时按优先库路径匹配同名符号。 该项为\*\*主符号\*\*时，纯文本会被自动解析为库内 UUID；该项为\*\*备选符号\*\*时保留纯文本。 传 `null` 表示不修改该项。

ADD since EDA v5

### uniqueid

# ISCH\_PrimitiveComponentModifyOptions.uniqueId property

唯一 ID，`null` 表示置空

## Signature

```typescript
uniqueId?: string | null;
```

### x

# ISCH\_PrimitiveComponentModifyOptions.x property

坐标 X

## Signature

```typescript
x?: number;
```

### y

# ISCH\_PrimitiveComponentModifyOptions.y property

坐标 Y

## Signature

```typescript
y?: number;
```
