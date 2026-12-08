# IPCB\_ImageToolStartPlaceVectorImageOptions interface

矢量图片放置入参

## Signature

```typescript
interface IPCB_ImageToolStartPlaceVectorImageOptions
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

[height](./IPCB_ImageToolStartPlaceVectorImageOptions.md)

</td><td>

</td><td>

number

</td><td>

放置高度（用户配置，非自动）

</td></tr>
<tr><td>

[path](./IPCB_ImageToolStartPlaceVectorImageOptions.md)

</td><td>

</td><td>

string

</td><td>

来自 `eda.pcb_MathPolygon.traceImage` 返回的 SVG D 字符串

</td></tr>
<tr><td>

[unit?](./IPCB_ImageToolStartPlaceVectorImageOptions.md)

</td><td>

</td><td>

'mm' \| 'mil'

</td><td>

_(Optional)_ 单位，默认 `mm`

</td></tr>
<tr><td>

[width](./IPCB_ImageToolStartPlaceVectorImageOptions.md)

</td><td>

</td><td>

number

</td><td>

放置宽度（用户配置，非自动）

</td></tr>
</tbody></table>

---

## Property Details

### height

# IPCB\_ImageToolStartPlaceVectorImageOptions.height property

放置高度（用户配置，非自动）

## Signature

```typescript
height: number;
```

### path

# IPCB\_ImageToolStartPlaceVectorImageOptions.path property

来自 `eda.pcb_MathPolygon.traceImage` 返回的 SVG D 字符串

## Signature

```typescript
path: string;
```

### unit

# IPCB\_ImageToolStartPlaceVectorImageOptions.unit property

单位，默认 `mm`

## Signature

```typescript
unit?: 'mm' | 'mil';
```

### width

# IPCB\_ImageToolStartPlaceVectorImageOptions.width property

放置宽度（用户配置，非自动）

## Signature

```typescript
width: number;
```
