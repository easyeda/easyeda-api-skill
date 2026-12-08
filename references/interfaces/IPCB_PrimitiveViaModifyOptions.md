# IPCB\_PrimitiveViaModifyOptions interface

过孔图元修改参数

## Signature

```typescript
interface IPCB_PrimitiveViaModifyOptions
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

[designRuleBlindViaName?](./IPCB_PrimitiveViaModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 盲埋孔设计规则项名称，定义过孔的开始层与结束层，`null` 表示非盲埋孔

</td></tr>
<tr><td>

[diameter?](./IPCB_PrimitiveViaModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 外径

</td></tr>
<tr><td>

[holeDiameter?](./IPCB_PrimitiveViaModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 孔径

</td></tr>
<tr><td>

[net?](./IPCB_PrimitiveViaModifyOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 网络名称

</td></tr>
<tr><td>

[primitiveLock?](./IPCB_PrimitiveViaModifyOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否锁定

</td></tr>
<tr><td>

[solderMaskExpansion?](./IPCB_PrimitiveViaModifyOptions.md)

</td><td>

</td><td>

[IPCB\_PrimitiveSolderMaskAndPasteMaskExpansion](./IPCB_PrimitiveSolderMaskAndPasteMaskExpansion.md) \| null

</td><td>

_(Optional)_ 阻焊/助焊扩展，`null` 表示跟随规则

</td></tr>
<tr><td>

[viaType?](./IPCB_PrimitiveViaModifyOptions.md)

</td><td>

</td><td>

[EPCB\_PrimitiveViaType](../enums/EPCB_PrimitiveViaType.md)

</td><td>

_(Optional)_ 过孔类型

</td></tr>
<tr><td>

[x?](./IPCB_PrimitiveViaModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 坐标 X

</td></tr>
<tr><td>

[y?](./IPCB_PrimitiveViaModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 坐标 Y

</td></tr>
</tbody></table>

---

## Property Details

### designruleblindvianame

# IPCB\_PrimitiveViaModifyOptions.designRuleBlindViaName property

盲埋孔设计规则项名称，定义过孔的开始层与结束层，`null` 表示非盲埋孔

## Signature

```typescript
designRuleBlindViaName?: string | null;
```

### diameter

# IPCB\_PrimitiveViaModifyOptions.diameter property

外径

## Signature

```typescript
diameter?: number;
```

### holediameter

# IPCB\_PrimitiveViaModifyOptions.holeDiameter property

孔径

## Signature

```typescript
holeDiameter?: number;
```

### net

# IPCB\_PrimitiveViaModifyOptions.net property

网络名称

## Signature

```typescript
net?: string;
```

### primitivelock

# IPCB\_PrimitiveViaModifyOptions.primitiveLock property

是否锁定

## Signature

```typescript
primitiveLock?: boolean;
```

### soldermaskexpansion

# IPCB\_PrimitiveViaModifyOptions.solderMaskExpansion property

阻焊/助焊扩展，`null` 表示跟随规则

## Signature

```typescript
solderMaskExpansion?: IPCB_PrimitiveSolderMaskAndPasteMaskExpansion | null;
```

### viatype

# IPCB\_PrimitiveViaModifyOptions.viaType property

过孔类型

## Signature

```typescript
viaType?: EPCB_PrimitiveViaType;
```

### x

# IPCB\_PrimitiveViaModifyOptions.x property

坐标 X

## Signature

```typescript
x?: number;
```

### y

# IPCB\_PrimitiveViaModifyOptions.y property

坐标 Y

## Signature

```typescript
y?: number;
```
