# IPCB\_MathPolygonTraceImageOptions interface

图片描摹入参

## Signature

```typescript
interface IPCB_MathPolygonTraceImageOptions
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

[antiphase?](./IPCB_MathPolygonTraceImageOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 反相，默认 `false`

</td></tr>
<tr><td>

[despeckle?](./IPCB_MathPolygonTraceImageOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 去斑，取值范围 `0`<!-- -->-`5`<!-- -->，默认 `0`

</td></tr>
<tr><td>

[imageBlob?](./IPCB_MathPolygonTraceImageOptions.md)

</td><td>

</td><td>

Blob

</td><td>

_(Optional)_ 图片文件；仅首次调用传，之后拖动只传参数（服务端缓存像素）；服务端据此读原始尺寸

</td></tr>
<tr><td>

[imageHeight?](./IPCB_MathPolygonTraceImageOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 可选冗余，服务端优先用自己读到的原始尺寸；扩展侧无 `new Image()` 可不传

</td></tr>
<tr><td>

[imageWidth?](./IPCB_MathPolygonTraceImageOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 可选冗余，服务端优先用自己读到的原始尺寸；扩展侧无 `new Image()` 可不传

</td></tr>
<tr><td>

[quality?](./IPCB_MathPolygonTraceImageOptions.md)

</td><td>

</td><td>

'low' \| 'high'

</td><td>

_(Optional)_ 预览精度：`low` 快速（拖动中用）、`high` 清晰（松手后），默认 `high`

</td></tr>
<tr><td>

[simplify?](./IPCB_MathPolygonTraceImageOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 简化，取值范围 `0`<!-- -->-`1`<!-- -->，默认 `0`

</td></tr>
<tr><td>

[smoothness?](./IPCB_MathPolygonTraceImageOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 平滑，取值范围 `0`<!-- -->-`1.33`<!-- -->，默认 `0`

</td></tr>
<tr><td>

[tolerance?](./IPCB_MathPolygonTraceImageOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 容差，取值范围 `0`<!-- -->-`1`<!-- -->，默认 `0`

</td></tr>
<tr><td>

[whiteAsTransparent?](./IPCB_MathPolygonTraceImageOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 白色当作透明色，默认 `true`

</td></tr>
</tbody></table>

---

## Property Details

### antiphase

# IPCB\_MathPolygonTraceImageOptions.antiphase property

反相，默认 `false`

## Signature

```typescript
antiphase?: boolean;
```

### despeckle

# IPCB\_MathPolygonTraceImageOptions.despeckle property

去斑，取值范围 `0`<!-- -->-`5`<!-- -->，默认 `0`

## Signature

```typescript
despeckle?: number;
```

### imageblob

# IPCB\_MathPolygonTraceImageOptions.imageBlob property

图片文件；仅首次调用传，之后拖动只传参数（服务端缓存像素）；服务端据此读原始尺寸

## Signature

```typescript
imageBlob?: Blob;
```

### imageheight

# IPCB\_MathPolygonTraceImageOptions.imageHeight property

可选冗余，服务端优先用自己读到的原始尺寸；扩展侧无 `new Image()` 可不传

## Signature

```typescript
imageHeight?: number;
```

### imagewidth

# IPCB\_MathPolygonTraceImageOptions.imageWidth property

可选冗余，服务端优先用自己读到的原始尺寸；扩展侧无 `new Image()` 可不传

## Signature

```typescript
imageWidth?: number;
```

### quality

# IPCB\_MathPolygonTraceImageOptions.quality property

预览精度：`low` 快速（拖动中用）、`high` 清晰（松手后），默认 `high`

## Signature

```typescript
quality?: 'low' | 'high';
```

### simplify

# IPCB\_MathPolygonTraceImageOptions.simplify property

简化，取值范围 `0`<!-- -->-`1`<!-- -->，默认 `0`

## Signature

```typescript
simplify?: number;
```

### smoothness

# IPCB\_MathPolygonTraceImageOptions.smoothness property

平滑，取值范围 `0`<!-- -->-`1.33`<!-- -->，默认 `0`

## Signature

```typescript
smoothness?: number;
```

### tolerance

# IPCB\_MathPolygonTraceImageOptions.tolerance property

容差，取值范围 `0`<!-- -->-`1`<!-- -->，默认 `0`

## Signature

```typescript
tolerance?: number;
```

### whiteastransparent

# IPCB\_MathPolygonTraceImageOptions.whiteAsTransparent property

白色当作透明色，默认 `true`

## Signature

```typescript
whiteAsTransparent?: boolean;
```
