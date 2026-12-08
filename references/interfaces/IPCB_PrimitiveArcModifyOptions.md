# IPCB\_PrimitiveArcModifyOptions interface

圆弧线图元修改参数

## Signature

```typescript
interface IPCB_PrimitiveArcModifyOptions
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

[arcAngle?](./IPCB_PrimitiveArcModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 圆弧角度，合法域为 `0 < |arcAngle| < 360`<!-- -->，不支持 0° 或 ±360° 整圆

</td></tr>
<tr><td>

[endX?](./IPCB_PrimitiveArcModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 终止位置 X

</td></tr>
<tr><td>

[endY?](./IPCB_PrimitiveArcModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 终止位置 Y

</td></tr>
<tr><td>

[interactiveMode?](./IPCB_PrimitiveArcModifyOptions.md)

</td><td>

</td><td>

[EPCB\_PrimitiveArcInteractiveMode](../enums/EPCB_PrimitiveArcInteractiveMode.md)

</td><td>

_(Optional)_ 交互模式

</td></tr>
<tr><td>

[layer?](./IPCB_PrimitiveArcModifyOptions.md)

</td><td>

</td><td>

[TPCB\_LayersOfLine](../types/TPCB_LayersOfLine.md)

</td><td>

_(Optional)_ 层

</td></tr>
<tr><td>

[lineWidth?](./IPCB_PrimitiveArcModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 线宽

</td></tr>
<tr><td>

[net?](./IPCB_PrimitiveArcModifyOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 网络名称

</td></tr>
<tr><td>

[primitiveLock?](./IPCB_PrimitiveArcModifyOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否锁定

</td></tr>
<tr><td>

[startX?](./IPCB_PrimitiveArcModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 起始位置 X

</td></tr>
<tr><td>

[startY?](./IPCB_PrimitiveArcModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 起始位置 Y

</td></tr>
</tbody></table>

---

## Property Details

### arcangle

# IPCB\_PrimitiveArcModifyOptions.arcAngle property

圆弧角度，合法域为 `0 < |arcAngle| < 360`<!-- -->，不支持 0° 或 ±360° 整圆

## Signature

```typescript
arcAngle?: number;
```

### endx

# IPCB\_PrimitiveArcModifyOptions.endX property

终止位置 X

## Signature

```typescript
endX?: number;
```

### endy

# IPCB\_PrimitiveArcModifyOptions.endY property

终止位置 Y

## Signature

```typescript
endY?: number;
```

### interactivemode

# IPCB\_PrimitiveArcModifyOptions.interactiveMode property

交互模式

## Signature

```typescript
interactiveMode?: EPCB_PrimitiveArcInteractiveMode;
```

### layer

# IPCB\_PrimitiveArcModifyOptions.layer property

层

## Signature

```typescript
layer?: TPCB_LayersOfLine;
```

### linewidth

# IPCB\_PrimitiveArcModifyOptions.lineWidth property

线宽

## Signature

```typescript
lineWidth?: number;
```

### net

# IPCB\_PrimitiveArcModifyOptions.net property

网络名称

## Signature

```typescript
net?: string;
```

### primitivelock

# IPCB\_PrimitiveArcModifyOptions.primitiveLock property

是否锁定

## Signature

```typescript
primitiveLock?: boolean;
```

### startx

# IPCB\_PrimitiveArcModifyOptions.startX property

起始位置 X

## Signature

```typescript
startX?: number;
```

### starty

# IPCB\_PrimitiveArcModifyOptions.startY property

起始位置 Y

## Signature

```typescript
startY?: number;
```
