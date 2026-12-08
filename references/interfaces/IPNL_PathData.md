# IPNL\_PathData interface

复合路径图元数据

## Signature

```typescript
interface IPNL_PathData
```

## Remarks

本地声明而非外部 import：.d.ts 聚合产物无法解析外部模块类型（bundleDts 语义错误）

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

[close?](./IPNL_PathData.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否闭合；点集创建的图元返回创建时的 close 值，SVG 路径字符串创建的返回 undefined（闭合状态在 d 的 Z 指令里）

</td></tr>
<tr><td>

[d](./IPNL_PathData.md)

</td><td>

</td><td>

string

</td><td>

SVG 路径字符串（d，画布坐标）

</td></tr>
<tr><td>

[fillColor?](./IPNL_PathData.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_

</td></tr>
<tr><td>

[layer](./IPNL_PathData.md)

</td><td>

</td><td>

number

</td><td>

</td></tr>
<tr><td>

[primitiveId](./IPNL_PathData.md)

</td><td>

</td><td>

string

</td><td>

</td></tr>
<tr><td>

[primitiveLock](./IPNL_PathData.md)

</td><td>

</td><td>

boolean

</td><td>

</td></tr>
<tr><td>

[rotation](./IPNL_PathData.md)

</td><td>

</td><td>

number

</td><td>

</td></tr>
<tr><td>

[strokeColor?](./IPNL_PathData.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_

</td></tr>
<tr><td>

[strokeWidth?](./IPNL_PathData.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_

</td></tr>
</tbody></table>

---

## Property Details

### close

# IPNL\_PathData.close property

是否闭合；点集创建的图元返回创建时的 close 值，SVG 路径字符串创建的返回 undefined（闭合状态在 d 的 Z 指令里）

## Signature

```typescript
close?: boolean;
```

### d

# IPNL\_PathData.d property

SVG 路径字符串（d，画布坐标）

## Signature

```typescript
d: string;
```

### fillcolor

# IPNL\_PathData.fillColor property

## Signature

```typescript
fillColor?: string;
```

### layer

# IPNL\_PathData.layer property

## Signature

```typescript
layer: number;
```

### primitiveid

# IPNL\_PathData.primitiveId property

## Signature

```typescript
primitiveId: string;
```

### primitivelock

# IPNL\_PathData.primitiveLock property

## Signature

```typescript
primitiveLock: boolean;
```

### rotation

# IPNL\_PathData.rotation property

## Signature

```typescript
rotation: number;
```

### strokecolor

# IPNL\_PathData.strokeColor property

## Signature

```typescript
strokeColor?: string;
```

### strokewidth

# IPNL\_PathData.strokeWidth property

## Signature

```typescript
strokeWidth?: number;
```
