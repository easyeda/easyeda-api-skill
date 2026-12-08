# IPCB\_MathPolygonTraceImageResult interface

图片描摹结果

## Signature

```typescript
interface IPCB_MathPolygonTraceImageResult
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

[height](./IPCB_MathPolygonTraceImageResult.md)

</td><td>

</td><td>

number

</td><td>

描摹 bbox 高（基准同 `width`<!-- -->）

</td></tr>
<tr><td>

[path](./IPCB_MathPolygonTraceImageResult.md)

</td><td>

</td><td>

string

</td><td>

SVG D 字符串，放置时回传给临时接口 `eda.pcb_ImageTool.startPlaceVectorImage`

</td></tr>
<tr><td>

[previewUrl](./IPCB_MathPolygonTraceImageResult.md)

</td><td>

</td><td>

string

</td><td>

描摹结果预览图 dataURL（尺寸 ≤300×300）

</td></tr>
<tr><td>

[sourcePreviewUrl](./IPCB_MathPolygonTraceImageResult.md)

</td><td>

</td><td>

string

</td><td>

原图预览 dataURL（缩放居中 300×300，对应旧世界 SourceCanvasPreview）

</td></tr>
<tr><td>

[width](./IPCB_MathPolygonTraceImageResult.md)

</td><td>

</td><td>

number

</td><td>

描摹 bbox 宽（以最长边归一为 300 的基准，pixel 语义，与原图分辨率/缩放无关，作为放置尺寸默认值的换算基准）

</td></tr>
</tbody></table>

---

## Property Details

### height

# IPCB\_MathPolygonTraceImageResult.height property

描摹 bbox 高（基准同 `width`<!-- -->）

## Signature

```typescript
height: number;
```

### path

# IPCB\_MathPolygonTraceImageResult.path property

SVG D 字符串，放置时回传给临时接口 `eda.pcb_ImageTool.startPlaceVectorImage`

## Signature

```typescript
path: string;
```

### previewurl

# IPCB\_MathPolygonTraceImageResult.previewUrl property

描摹结果预览图 dataURL（尺寸 ≤300×300）

## Signature

```typescript
previewUrl: string;
```

### sourcepreviewurl

# IPCB\_MathPolygonTraceImageResult.sourcePreviewUrl property

原图预览 dataURL（缩放居中 300×300，对应旧世界 SourceCanvasPreview）

## Signature

```typescript
sourcePreviewUrl: string;
```

### width

# IPCB\_MathPolygonTraceImageResult.width property

描摹 bbox 宽（以最长边归一为 300 的基准，pixel 语义，与原图分辨率/缩放无关，作为放置尺寸默认值的换算基准）

## Signature

```typescript
width: number;
```
