# IPCB\_PrimitivePourModifyOptions interface

覆铜边框图元修改参数

## Signature

```typescript
interface IPCB_PrimitivePourModifyOptions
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

[complexPolygon?](./IPCB_PrimitivePourModifyOptions.md)

</td><td>

</td><td>

[IPCB\_Polygon](../classes/IPCB_Polygon.md)

</td><td>

_(Optional)_ 复杂多边形

</td></tr>
<tr><td>

[layer?](./IPCB_PrimitivePourModifyOptions.md)

</td><td>

</td><td>

[TPCB\_LayersOfCopper](../types/TPCB_LayersOfCopper.md)

</td><td>

_(Optional)_ 层

</td></tr>
<tr><td>

[lineWidth?](./IPCB_PrimitivePourModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 线宽

</td></tr>
<tr><td>

[net?](./IPCB_PrimitivePourModifyOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 网络名称

</td></tr>
<tr><td>

[pourFillMethod?](./IPCB_PrimitivePourModifyOptions.md)

</td><td>

</td><td>

[EPCB\_PrimitivePourFillMethod](../enums/EPCB_PrimitivePourFillMethod.md)

</td><td>

_(Optional)_ 覆铜填充方法

</td></tr>
<tr><td>

[pourName?](./IPCB_PrimitivePourModifyOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 覆铜边框名称

</td></tr>
<tr><td>

[pourPriority?](./IPCB_PrimitivePourModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 覆铜优先级

</td></tr>
<tr><td>

[preserveSilos?](./IPCB_PrimitivePourModifyOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否保留孤岛

</td></tr>
<tr><td>

[primitiveLock?](./IPCB_PrimitivePourModifyOptions.md)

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

# IPCB\_PrimitivePourModifyOptions.complexPolygon property

复杂多边形

## Signature

```typescript
complexPolygon?: IPCB_Polygon;
```

### layer

# IPCB\_PrimitivePourModifyOptions.layer property

层

## Signature

```typescript
layer?: TPCB_LayersOfCopper;
```

### linewidth

# IPCB\_PrimitivePourModifyOptions.lineWidth property

线宽

## Signature

```typescript
lineWidth?: number;
```

### net

# IPCB\_PrimitivePourModifyOptions.net property

网络名称

## Signature

```typescript
net?: string;
```

### pourname

# IPCB\_PrimitivePourModifyOptions.pourName property

覆铜边框名称

## Signature

```typescript
pourName?: string;
```

### pourpriority

# IPCB\_PrimitivePourModifyOptions.pourPriority property

覆铜优先级

## Signature

```typescript
pourPriority?: number;
```

### preservesilos

# IPCB\_PrimitivePourModifyOptions.preserveSilos property

是否保留孤岛

## Signature

```typescript
preserveSilos?: boolean;
```

### primitivelock

# IPCB\_PrimitivePourModifyOptions.primitiveLock property

是否锁定

## Signature

```typescript
primitiveLock?: boolean;
```


---

## Method Details

### pourfillmethod

# IPCB\_PrimitivePourModifyOptions.pourFillMethod property

覆铜填充方法

## Signature

```typescript
pourFillMethod?: EPCB_PrimitivePourFillMethod;
```
