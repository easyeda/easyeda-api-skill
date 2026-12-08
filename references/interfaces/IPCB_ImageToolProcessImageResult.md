# IPCB\_ImageToolProcessImageResult interface

图片处理结果

## Signature

```typescript
interface IPCB_ImageToolProcessImageResult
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

[actualFormat](./IPCB_ImageToolProcessImageResult.md)

</td><td>

</td><td>

string

</td><td>

原图实际格式（服务端 magic bytes 探测用户所选原始文件，如 `jpg` / `png` / `gif`<!-- -->；识别失败为空串）。mime 与文件名后缀不可信，需按实际格式判断的调用（如真彩可勾选判定）以本字段为准

</td></tr>
<tr><td>

[dataURL](./IPCB_ImageToolProcessImageResult.md)

</td><td>

</td><td>

string

</td><td>

预览图 dataURL（decode 失败为空字符串）

</td></tr>
<tr><td>

[file](./IPCB_ImageToolProcessImageResult.md)

</td><td>

</td><td>

File

</td><td>

压缩后的文件

</td></tr>
<tr><td>

[height](./IPCB_ImageToolProcessImageResult.md)

</td><td>

</td><td>

number

</td><td>

原始自然高度

</td></tr>
<tr><td>

[msg](./IPCB_ImageToolProcessImageResult.md)

</td><td>

</td><td>

string

</td><td>

提示消息（服务端已内部 toast；扩展侧无需重复弹出，仅自绘提示时消费）

</td></tr>
<tr><td>

[width](./IPCB_ImageToolProcessImageResult.md)

</td><td>

</td><td>

number

</td><td>

原始自然宽度

</td></tr>
</tbody></table>

---

## Property Details

### actualformat

# IPCB\_ImageToolProcessImageResult.actualFormat property

原图实际格式（服务端 magic bytes 探测用户所选原始文件，如 `jpg` / `png` / `gif`<!-- -->；识别失败为空串）。mime 与文件名后缀不可信，需按实际格式判断的调用（如真彩可勾选判定）以本字段为准

## Signature

```typescript
actualFormat: string;
```

### dataurl

# IPCB\_ImageToolProcessImageResult.dataURL property

预览图 dataURL（decode 失败为空字符串）

## Signature

```typescript
dataURL: string;
```

### file

# IPCB\_ImageToolProcessImageResult.file property

压缩后的文件

## Signature

```typescript
file: File;
```

### height

# IPCB\_ImageToolProcessImageResult.height property

原始自然高度

## Signature

```typescript
height: number;
```

### msg

# IPCB\_ImageToolProcessImageResult.msg property

提示消息（服务端已内部 toast；扩展侧无需重复弹出，仅自绘提示时消费）

## Signature

```typescript
msg: string;
```

### width

# IPCB\_ImageToolProcessImageResult.width property

原始自然宽度

## Signature

```typescript
width: number;
```
