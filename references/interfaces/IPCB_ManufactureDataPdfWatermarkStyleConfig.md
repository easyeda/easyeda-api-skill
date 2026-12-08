# IPCB\_ManufactureDataPdfWatermarkStyleConfig interface

PDF 水印样式配置

## Signature

```typescript
interface IPCB_ManufactureDataPdfWatermarkStyleConfig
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

[color](./IPCB_ManufactureDataPdfWatermarkStyleConfig.md)

</td><td>

</td><td>

string

</td><td>

颜色（RGB HEX 格式）

</td></tr>
<tr><td>

[denseness](./IPCB_ManufactureDataPdfWatermarkStyleConfig.md)

</td><td>

</td><td>

'Single' \| 'Sparse' \| 'Std' \| 'Dense'

</td><td>

疏密程度，取值 `'Single'`<!-- -->、`'Sparse'`<!-- -->、`'Std'`<!-- -->、`'Dense'`

</td></tr>
<tr><td>

[font](./IPCB_ManufactureDataPdfWatermarkStyleConfig.md)

</td><td>

</td><td>

string

</td><td>

字体名称

</td></tr>
<tr><td>

[fontSize](./IPCB_ManufactureDataPdfWatermarkStyleConfig.md)

</td><td>

</td><td>

[IPCB\_ManufactureDataPdfWatermarkFontSize](./IPCB_ManufactureDataPdfWatermarkFontSize.md)

</td><td>

字号（`IPCB_ManufactureDataPdfWatermarkFontSize`<!-- -->）

</td></tr>
<tr><td>

[slope](./IPCB_ManufactureDataPdfWatermarkStyleConfig.md)

</td><td>

</td><td>

0 \| 45 \| 90

</td><td>

倾斜角度，取值 `0`<!-- -->、`45`<!-- -->、`90`

</td></tr>
<tr><td>

[style](./IPCB_ManufactureDataPdfWatermarkStyleConfig.md)

</td><td>

</td><td>

[IPCB\_ManufactureDataPdfWatermarkFontStyle](./IPCB_ManufactureDataPdfWatermarkFontStyle.md)

</td><td>

字体样式（`IPCB_ManufactureDataPdfWatermarkFontStyle`<!-- -->）

</td></tr>
<tr><td>

[transparency](./IPCB_ManufactureDataPdfWatermarkStyleConfig.md)

</td><td>

</td><td>

'Opaque' \| '75%' \| '50%' \| '25%'

</td><td>

透明度，取值 `'Opaque'`<!-- -->、`'75%'`<!-- -->、`'50%'`<!-- -->、`'25%'`

</td></tr>
</tbody></table>

---

## Property Details

### color

# IPCB\_ManufactureDataPdfWatermarkStyleConfig.color property

颜色（RGB HEX 格式）

## Signature

```typescript
color: string;
```

### denseness

# IPCB\_ManufactureDataPdfWatermarkStyleConfig.denseness property

疏密程度，取值 `'Single'`<!-- -->、`'Sparse'`<!-- -->、`'Std'`<!-- -->、`'Dense'`

## Signature

```typescript
denseness: 'Single' | 'Sparse' | 'Std' | 'Dense';
```

### font

# IPCB\_ManufactureDataPdfWatermarkStyleConfig.font property

字体名称

## Signature

```typescript
font: string;
```

### fontsize

# IPCB\_ManufactureDataPdfWatermarkStyleConfig.fontSize property

字号（`IPCB_ManufactureDataPdfWatermarkFontSize`<!-- -->）

## Signature

```typescript
fontSize: IPCB_ManufactureDataPdfWatermarkFontSize;
```

### slope

# IPCB\_ManufactureDataPdfWatermarkStyleConfig.slope property

倾斜角度，取值 `0`<!-- -->、`45`<!-- -->、`90`

## Signature

```typescript
slope: 0 | 45 | 90;
```

### style

# IPCB\_ManufactureDataPdfWatermarkStyleConfig.style property

字体样式（`IPCB_ManufactureDataPdfWatermarkFontStyle`<!-- -->）

## Signature

```typescript
style: IPCB_ManufactureDataPdfWatermarkFontStyle;
```

### transparency

# IPCB\_ManufactureDataPdfWatermarkStyleConfig.transparency property

透明度，取值 `'Opaque'`<!-- -->、`'75%'`<!-- -->、`'50%'`<!-- -->、`'25%'`

## Signature

```typescript
transparency: 'Opaque' | '75%' | '50%' | '25%';
```
