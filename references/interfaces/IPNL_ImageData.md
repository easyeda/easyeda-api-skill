# IPNL\_ImageData interface

图片图元数据

## Signature

```typescript
interface IPNL_ImageData
```

## Remarks

图片内容（data URL）经 `content` 字段随返回数据携带；`x` / `y` / `width` / `height` / `rotation` 为由内核 matrix 反推的\*\*未旋转底座语义\*\*，与创建 / 修改入参同向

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

[content?](./IPNL_ImageData.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 图片内容（data URL 字符串）

</td></tr>
<tr><td>

[height](./IPNL_ImageData.md)

</td><td>

</td><td>

number

</td><td>

未旋转底座高度（px）

</td></tr>
<tr><td>

[layer](./IPNL_ImageData.md)

</td><td>

</td><td>

number

</td><td>

图层

</td></tr>
<tr><td>

[primitiveId](./IPNL_ImageData.md)

</td><td>

</td><td>

string

</td><td>

图元 ID

</td></tr>
<tr><td>

[primitiveLock](./IPNL_ImageData.md)

</td><td>

</td><td>

boolean

</td><td>

是否锁定

</td></tr>
<tr><td>

[rotation](./IPNL_ImageData.md)

</td><td>

</td><td>

number

</td><td>

旋转角度（度，绕底座中心逆时针为正）

</td></tr>
<tr><td>

[width](./IPNL_ImageData.md)

</td><td>

</td><td>

number

</td><td>

未旋转底座宽度（px）

</td></tr>
<tr><td>

[x](./IPNL_ImageData.md)

</td><td>

</td><td>

number

</td><td>

未旋转底座左上角 X 坐标

</td></tr>
<tr><td>

[y](./IPNL_ImageData.md)

</td><td>

</td><td>

number

</td><td>

未旋转底座左上角 Y 坐标（笛卡尔向上为正）

</td></tr>
</tbody></table>

---

## Property Details

### content

# IPNL\_ImageData.content property

图片内容（data URL 字符串）

## Signature

```typescript
content?: string;
```

### height

# IPNL\_ImageData.height property

未旋转底座高度（px）

## Signature

```typescript
height: number;
```

### layer

# IPNL\_ImageData.layer property

图层

## Signature

```typescript
layer: number;
```

### primitiveid

# IPNL\_ImageData.primitiveId property

图元 ID

## Signature

```typescript
primitiveId: string;
```

### primitivelock

# IPNL\_ImageData.primitiveLock property

是否锁定

## Signature

```typescript
primitiveLock: boolean;
```

### rotation

# IPNL\_ImageData.rotation property

旋转角度（度，绕底座中心逆时针为正）

## Signature

```typescript
rotation: number;
```

### width

# IPNL\_ImageData.width property

未旋转底座宽度（px）

## Signature

```typescript
width: number;
```

### x

# IPNL\_ImageData.x property

未旋转底座左上角 X 坐标

## Signature

```typescript
x: number;
```

### y

# IPNL\_ImageData.y property

未旋转底座左上角 Y 坐标（笛卡尔向上为正）

## Signature

```typescript
y: number;
```
