# IPCB\_PrimitiveComponentModifyOptions interface

器件修改参数

## Signature

```typescript
interface IPCB_PrimitiveComponentModifyOptions
```

## Remarks

未传入的字段保持原值不变；`designator`<!-- -->、`name`<!-- -->、`uniqueId`<!-- -->、`manufacturer`<!-- -->、`manufacturerId`<!-- -->、`supplier`<!-- -->、`supplierId` 传入 `null` 表示清空对应属性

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

[addIntoBom?](./IPCB_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否加入 BOM

</td></tr>
<tr><td>

[designator?](./IPCB_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 位号

</td></tr>
<tr><td>

[layer?](./IPCB_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

[TPCB\_LayersOfComponent](../types/TPCB_LayersOfComponent.md)

</td><td>

_(Optional)_ 层

</td></tr>
<tr><td>

[manufacturer?](./IPCB_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 制造商，`null` 表示留空

</td></tr>
<tr><td>

[manufacturerId?](./IPCB_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 制造商编号，`null` 表示留空

</td></tr>
<tr><td>

[name?](./IPCB_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 名称，`null` 表示留空

</td></tr>
<tr><td>

[otherProperty?](./IPCB_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

Record&lt;string, any&gt;

</td><td>

_(Optional)_ 其它参数，键为属性名，值为属性值

</td></tr>
<tr><td>

[primitiveLock?](./IPCB_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否锁定

</td></tr>
<tr><td>

[rotation?](./IPCB_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 旋转角度

</td></tr>
<tr><td>

[supplier?](./IPCB_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 供应商，`null` 表示留空

</td></tr>
<tr><td>

[supplierId?](./IPCB_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 供应商编号，`null` 表示留空

</td></tr>
<tr><td>

[uniqueId?](./IPCB_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 唯一 ID，`null` 表示留空

</td></tr>
<tr><td>

[x?](./IPCB_PrimitiveComponentModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 坐标 X

</td></tr>
<tr><td>

[y?](./IPCB_PrimitiveComponentModifyOptions.md)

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

# IPCB\_PrimitiveComponentModifyOptions.addIntoBom property

是否加入 BOM

## Signature

```typescript
addIntoBom?: boolean;
```

### designator

# IPCB\_PrimitiveComponentModifyOptions.designator property

位号

## Signature

```typescript
designator?: string | null;
```

### layer

# IPCB\_PrimitiveComponentModifyOptions.layer property

层

## Signature

```typescript
layer?: TPCB_LayersOfComponent;
```

### manufacturer

# IPCB\_PrimitiveComponentModifyOptions.manufacturer property

制造商，`null` 表示留空

## Signature

```typescript
manufacturer?: string | null;
```

### manufacturerid

# IPCB\_PrimitiveComponentModifyOptions.manufacturerId property

制造商编号，`null` 表示留空

## Signature

```typescript
manufacturerId?: string | null;
```

### name

# IPCB\_PrimitiveComponentModifyOptions.name property

名称，`null` 表示留空

## Signature

```typescript
name?: string | null;
```

### otherproperty

# IPCB\_PrimitiveComponentModifyOptions.otherProperty property

其它参数，键为属性名，值为属性值

## Signature

```typescript
otherProperty?: Record<string, any>;
```

### primitivelock

# IPCB\_PrimitiveComponentModifyOptions.primitiveLock property

是否锁定

## Signature

```typescript
primitiveLock?: boolean;
```

### rotation

# IPCB\_PrimitiveComponentModifyOptions.rotation property

旋转角度

## Signature

```typescript
rotation?: number;
```

### supplier

# IPCB\_PrimitiveComponentModifyOptions.supplier property

供应商，`null` 表示留空

## Signature

```typescript
supplier?: string | null;
```

### supplierid

# IPCB\_PrimitiveComponentModifyOptions.supplierId property

供应商编号，`null` 表示留空

## Signature

```typescript
supplierId?: string | null;
```

### uniqueid

# IPCB\_PrimitiveComponentModifyOptions.uniqueId property

唯一 ID，`null` 表示留空

## Signature

```typescript
uniqueId?: string | null;
```

### x

# IPCB\_PrimitiveComponentModifyOptions.x property

坐标 X

## Signature

```typescript
x?: number;
```

### y

# IPCB\_PrimitiveComponentModifyOptions.y property

坐标 Y

## Signature

```typescript
y?: number;
```
