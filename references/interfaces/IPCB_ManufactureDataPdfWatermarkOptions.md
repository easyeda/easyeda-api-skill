# IPCB\_ManufactureDataPdfWatermarkOptions interface

PDF 水印配置

## Signature

```typescript
interface IPCB_ManufactureDataPdfWatermarkOptions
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

[content?](./IPCB_ManufactureDataPdfWatermarkOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 水印内容，支持 `{Project Name}`<!-- -->、`{Document Name}` 占位符

</td></tr>
<tr><td>

[show?](./IPCB_ManufactureDataPdfWatermarkOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否显示水印

</td></tr>
<tr><td>

[styleConfig?](./IPCB_ManufactureDataPdfWatermarkOptions.md)

</td><td>

</td><td>

[IPCB\_ManufactureDataPdfWatermarkStyleConfig](./IPCB_ManufactureDataPdfWatermarkStyleConfig.md)

</td><td>

_(Optional)_ 水印样式（`IPCB_ManufactureDataPdfWatermarkStyleConfig`<!-- -->）

</td></tr>
</tbody></table>

---

## Property Details

### content

# IPCB\_ManufactureDataPdfWatermarkOptions.content property

水印内容，支持 `{Project Name}`<!-- -->、`{Document Name}` 占位符

## Signature

```typescript
content?: string;
```

### show

# IPCB\_ManufactureDataPdfWatermarkOptions.show property

是否显示水印

## Signature

```typescript
show?: boolean;
```

### styleconfig

# IPCB\_ManufactureDataPdfWatermarkOptions.styleConfig property

水印样式（`IPCB_ManufactureDataPdfWatermarkStyleConfig`<!-- -->）

## Signature

```typescript
styleConfig?: IPCB_ManufactureDataPdfWatermarkStyleConfig;
```
