# ILIB\_DeviceModifyProperty interface

器件修改扩展属性

## Signature

```typescript
interface ILIB_DeviceModifyProperty
```

## Remarks

如希望清除某项属性，则将其的值设置为 `null`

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

[addIntoBom?](./ILIB_DeviceModifyProperty.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 加入 BOM

</td></tr>
<tr><td>

[addIntoPcb?](./ILIB_DeviceModifyProperty.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 转到 PCB

</td></tr>
<tr><td>

[designator?](./ILIB_DeviceModifyProperty.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 位号

</td></tr>
<tr><td>

[manufacturer?](./ILIB_DeviceModifyProperty.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 制造商

</td></tr>
<tr><td>

[manufacturerId?](./ILIB_DeviceModifyProperty.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 制造商编号

</td></tr>
<tr><td>

[name?](./ILIB_DeviceModifyProperty.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 名称

</td></tr>
<tr><td>

[net?](./ILIB_DeviceModifyProperty.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 网络

</td></tr>
<tr><td>

[otherProperty?](./ILIB_DeviceModifyProperty.md)

</td><td>

</td><td>

Record&lt;string, boolean \| number \| string \| undefined \| null&gt;

</td><td>

_(Optional)_ 其它属性

</td></tr>
<tr><td>

[supplier?](./ILIB_DeviceModifyProperty.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 供应商

</td></tr>
<tr><td>

[supplierId?](./ILIB_DeviceModifyProperty.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 供应商编号

</td></tr>
</tbody></table>

---

## Property Details

### addintobom

# ILIB\_DeviceModifyProperty.addIntoBom property

加入 BOM

## Signature

```typescript
addIntoBom?: boolean;
```

### addintopcb

# ILIB\_DeviceModifyProperty.addIntoPcb property

转到 PCB

## Signature

```typescript
addIntoPcb?: boolean;
```

### designator

# ILIB\_DeviceModifyProperty.designator property

位号

## Signature

```typescript
designator?: string;
```

### manufacturer

# ILIB\_DeviceModifyProperty.manufacturer property

制造商

## Signature

```typescript
manufacturer?: string | null;
```

### manufacturerid

# ILIB\_DeviceModifyProperty.manufacturerId property

制造商编号

## Signature

```typescript
manufacturerId?: string | null;
```

### name

# ILIB\_DeviceModifyProperty.name property

名称

## Signature

```typescript
name?: string | null;
```

### net

# ILIB\_DeviceModifyProperty.net property

网络

## Signature

```typescript
net?: string;
```

### otherproperty

# ILIB\_DeviceModifyProperty.otherProperty property

其它属性

## Signature

```typescript
otherProperty?: Record<string, boolean | number | string | undefined | null>;
```

### supplier

# ILIB\_DeviceModifyProperty.supplier property

供应商

## Signature

```typescript
supplier?: string | null;
```

### supplierid

# ILIB\_DeviceModifyProperty.supplierId property

供应商编号

## Signature

```typescript
supplierId?: string | null;
```
