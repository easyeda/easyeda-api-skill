# IPCB\_PrimitiveFillModifyOptions interface

填充图元修改参数

## Signature

```typescript
interface IPCB_PrimitiveFillModifyOptions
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

[complexPolygon?](./IPCB_PrimitiveFillModifyOptions.md)

</td><td>

</td><td>

[IPCB\_Polygon](../classes/IPCB_Polygon.md)

</td><td>

_(Optional)_ 复杂多边形

</td></tr>
<tr><td>

[fillMode?](./IPCB_PrimitiveFillModifyOptions.md)

</td><td>

</td><td>

[EPCB\_PrimitiveFillMode](../enums/EPCB_PrimitiveFillMode.md)

</td><td>

_(Optional)_ 填充模式

</td></tr>
<tr><td>

[layer?](./IPCB_PrimitiveFillModifyOptions.md)

</td><td>

</td><td>

[TPCB\_LayersOfFill](../types/TPCB_LayersOfFill.md)

</td><td>

_(Optional)_ 层

</td></tr>
<tr><td>

[lineWidth?](./IPCB_PrimitiveFillModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 线宽

</td></tr>
<tr><td>

[net?](./IPCB_PrimitiveFillModifyOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 网络名称

</td></tr>
<tr><td>

[primitiveLock?](./IPCB_PrimitiveFillModifyOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否锁定

</td></tr>
</tbody></table>

---

## Property Details

### complexpolygon

# IPCB\_PrimitiveFillModifyOptions.complexPolygon property

复杂多边形

## Signature

```typescript
complexPolygon?: IPCB_Polygon;
```

### fillmode

# IPCB\_PrimitiveFillModifyOptions.fillMode property

填充模式

## Signature

```typescript
fillMode?: EPCB_PrimitiveFillMode;
```

### layer

# IPCB\_PrimitiveFillModifyOptions.layer property

层

## Signature

```typescript
layer?: TPCB_LayersOfFill;
```

### linewidth

# IPCB\_PrimitiveFillModifyOptions.lineWidth property

线宽

## Signature

```typescript
lineWidth?: number;
```

### net

# IPCB\_PrimitiveFillModifyOptions.net property

网络名称

## Signature

```typescript
net?: string;
```

### primitivelock

# IPCB\_PrimitiveFillModifyOptions.primitiveLock property

是否锁定

## Signature

```typescript
primitiveLock?: boolean;
```
