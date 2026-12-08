# IPCB\_ImageToolStartPlaceTrueColorPictureOptions interface

真彩图片放置入参

## Signature

```typescript
interface IPCB_ImageToolStartPlaceTrueColorPictureOptions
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

[fileName](./IPCB_ImageToolStartPlaceTrueColorPictureOptions.md)

</td><td>

</td><td>

string

</td><td>

文件名

</td></tr>
<tr><td>

[height](./IPCB_ImageToolStartPlaceTrueColorPictureOptions.md)

</td><td>

</td><td>

number

</td><td>

放置高度

</td></tr>
<tr><td>

[imageBlob](./IPCB_ImageToolStartPlaceTrueColorPictureOptions.md)

</td><td>

</td><td>

Blob

</td><td>

图片文件（来源同 `traceImage`<!-- -->：`fileInfo.file` 或 `processImage` 返回的压缩后 File）

</td></tr>
<tr><td>

[unit?](./IPCB_ImageToolStartPlaceTrueColorPictureOptions.md)

</td><td>

</td><td>

'mm' \| 'mil'

</td><td>

_(Optional)_ 单位，默认 `mm`

</td></tr>
<tr><td>

[width](./IPCB_ImageToolStartPlaceTrueColorPictureOptions.md)

</td><td>

</td><td>

number

</td><td>

放置宽度

</td></tr>
</tbody></table>

---

## Property Details

### filename

# IPCB\_ImageToolStartPlaceTrueColorPictureOptions.fileName property

文件名

## Signature

```typescript
fileName: string;
```

### height

# IPCB\_ImageToolStartPlaceTrueColorPictureOptions.height property

放置高度

## Signature

```typescript
height: number;
```

### imageblob

# IPCB\_ImageToolStartPlaceTrueColorPictureOptions.imageBlob property

图片文件（来源同 `traceImage`<!-- -->：`fileInfo.file` 或 `processImage` 返回的压缩后 File）

## Signature

```typescript
imageBlob: Blob;
```

### unit

# IPCB\_ImageToolStartPlaceTrueColorPictureOptions.unit property

单位，默认 `mm`

## Signature

```typescript
unit?: 'mm' | 'mil';
```

### width

# IPCB\_ImageToolStartPlaceTrueColorPictureOptions.width property

放置宽度

## Signature

```typescript
width: number;
```
