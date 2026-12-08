# ISCH\_ExportDocumentTypeSpecificParams interface

导出文档类型特定参数

## Signature

```typescript
interface ISCH_ExportDocumentTypeSpecificParams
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

[displayAttributesAsMenu?](./ISCH_ExportDocumentTypeSpecificParams.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否将属性以菜单形式显示

</td></tr>
<tr><td>

[exportWithinFrameOnly?](./ISCH_ExportDocumentTypeSpecificParams.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否仅导出图框内

仅 `fileType` 为 `PDF` 时生效，`PNG` / `SVG` 忽略；缺省 `false`<!-- -->，保持原有行为

</td></tr>
<tr><td>

[lineWidth?](./ISCH_ExportDocumentTypeSpecificParams.md)

</td><td>

</td><td>

'Default' \| 'Always 1px' \| 'Follow the Zoom Change'

</td><td>

_(Optional)_ 线宽显示方式

</td></tr>
<tr><td>

[size?](./ISCH_ExportDocumentTypeSpecificParams.md)

</td><td>

</td><td>

'Original Size' \| string \| [ISCH\_ExportDocumentSize](./ISCH_ExportDocumentSize.md)

</td><td>

_(Optional)_ 导出尺寸，`'Original Size'` 表示按原始尺寸输出，或传入具体宽高与单位

</td></tr>
<tr><td>

[theme?](./ISCH_ExportDocumentTypeSpecificParams.md)

</td><td>

</td><td>

'Default' \| 'White on Black' \| 'Black on White'

</td><td>

_(Optional)_ 主题

</td></tr>
</tbody></table>

---

## Property Details

### displayattributesasmenu

# ISCH\_ExportDocumentTypeSpecificParams.displayAttributesAsMenu property

是否将属性以菜单形式显示

## Signature

```typescript
displayAttributesAsMenu?: boolean;
```

### exportwithinframeonly

# ISCH\_ExportDocumentTypeSpecificParams.exportWithinFrameOnly property

是否仅导出图框内

仅 `fileType` 为 `PDF` 时生效，`PNG` / `SVG` 忽略；缺省 `false`<!-- -->，保持原有行为

## Signature

```typescript
exportWithinFrameOnly?: boolean;
```

### linewidth

# ISCH\_ExportDocumentTypeSpecificParams.lineWidth property

线宽显示方式

## Signature

```typescript
lineWidth?: 'Default' | 'Always 1px' | 'Follow the Zoom Change';
```

### size

# ISCH\_ExportDocumentTypeSpecificParams.size property

导出尺寸，`'Original Size'` 表示按原始尺寸输出，或传入具体宽高与单位

## Signature

```typescript
size?: 'Original Size' | string | ISCH_ExportDocumentSize;
```

### theme

# ISCH\_ExportDocumentTypeSpecificParams.theme property

主题

## Signature

```typescript
theme?: 'Default' | 'White on Black' | 'Black on White';
```
