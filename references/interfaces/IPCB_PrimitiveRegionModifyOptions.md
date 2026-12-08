# IPCB\_PrimitiveRegionModifyOptions interface

区域图元修改参数

## Signature

```typescript
interface IPCB_PrimitiveRegionModifyOptions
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

[complexPolygon?](./IPCB_PrimitiveRegionModifyOptions.md)

</td><td>

</td><td>

[IPCB\_Polygon](../classes/IPCB_Polygon.md)

</td><td>

_(Optional)_ 复杂多边形

</td></tr>
<tr><td>

[layer?](./IPCB_PrimitiveRegionModifyOptions.md)

</td><td>

</td><td>

[TPCB\_LayersOfRegion](../types/TPCB_LayersOfRegion.md)

</td><td>

_(Optional)_ 层

</td></tr>
<tr><td>

[lineWidth?](./IPCB_PrimitiveRegionModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 线宽

</td></tr>
<tr><td>

[primitiveLock?](./IPCB_PrimitiveRegionModifyOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否锁定

</td></tr>
<tr><td>

[regionName?](./IPCB_PrimitiveRegionModifyOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 区域名称

</td></tr>
<tr><td>

[ruleType?](./IPCB_PrimitiveRegionModifyOptions.md)

</td><td>

</td><td>

Array&lt;[EPCB\_PrimitiveRegionRuleType](../enums/EPCB_PrimitiveRegionRuleType.md)<!-- -->&gt;

</td><td>

_(Optional)_ 区域规则类型

</td></tr>
</tbody></table>

---

## Property Details

### complexpolygon

# IPCB\_PrimitiveRegionModifyOptions.complexPolygon property

复杂多边形

## Signature

```typescript
complexPolygon?: IPCB_Polygon;
```

### layer

# IPCB\_PrimitiveRegionModifyOptions.layer property

层

## Signature

```typescript
layer?: TPCB_LayersOfRegion;
```

### linewidth

# IPCB\_PrimitiveRegionModifyOptions.lineWidth property

线宽

## Signature

```typescript
lineWidth?: number;
```

### primitivelock

# IPCB\_PrimitiveRegionModifyOptions.primitiveLock property

是否锁定

## Signature

```typescript
primitiveLock?: boolean;
```

### regionname

# IPCB\_PrimitiveRegionModifyOptions.regionName property

区域名称

## Signature

```typescript
regionName?: string;
```

### ruletype

# IPCB\_PrimitiveRegionModifyOptions.ruleType property

区域规则类型

## Signature

```typescript
ruleType?: Array<EPCB_PrimitiveRegionRuleType>;
```
