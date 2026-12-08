# ISCH\_PrimitiveTextModifyOptions interface

文本图元修改参数

## Signature

```typescript
interface ISCH_PrimitiveTextModifyOptions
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

[alignMode?](./ISCH_PrimitiveTextModifyOptions.md)

</td><td>

</td><td>

[ESCH\_PrimitiveTextAlignMode](../enums/ESCH_PrimitiveTextAlignMode.md)

</td><td>

_(Optional)_ 对齐模式，`1`<!-- -->-`9` 对应九宫格方位

</td></tr>
<tr><td>

[bold?](./ISCH_PrimitiveTextModifyOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否加粗

</td></tr>
<tr><td>

[content?](./ISCH_PrimitiveTextModifyOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 文本内容

</td></tr>
<tr><td>

[fontName?](./ISCH_PrimitiveTextModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 字体名称，`null` 表示默认

</td></tr>
<tr><td>

[fontSize?](./ISCH_PrimitiveTextModifyOptions.md)

</td><td>

</td><td>

number \| null

</td><td>

_(Optional)_ 字体大小，单位与画布单位相同（0.01inch，100 = 1inch），`null` 表示默认

</td></tr>
<tr><td>

[italic?](./ISCH_PrimitiveTextModifyOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否斜体

</td></tr>
<tr><td>

[rotation?](./ISCH_PrimitiveTextModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 旋转角度，可选 `0` `90` `180` `270`

</td></tr>
<tr><td>

[textColor?](./ISCH_PrimitiveTextModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 文本颜色，`null` 表示默认

</td></tr>
<tr><td>

[underLine?](./ISCH_PrimitiveTextModifyOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否加下划线

</td></tr>
<tr><td>

[x?](./ISCH_PrimitiveTextModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 坐标 X（画布单位 10mil）

</td></tr>
<tr><td>

[y?](./ISCH_PrimitiveTextModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 坐标 Y（画布单位 10mil）

</td></tr>
</tbody></table>

---

## Property Details

### alignmode

# ISCH\_PrimitiveTextModifyOptions.alignMode property

对齐模式，`1`<!-- -->-`9` 对应九宫格方位

## Signature

```typescript
alignMode?: ESCH_PrimitiveTextAlignMode;
```

### bold

# ISCH\_PrimitiveTextModifyOptions.bold property

是否加粗

## Signature

```typescript
bold?: boolean;
```

### content

# ISCH\_PrimitiveTextModifyOptions.content property

文本内容

## Signature

```typescript
content?: string;
```

### fontname

# ISCH\_PrimitiveTextModifyOptions.fontName property

字体名称，`null` 表示默认

## Signature

```typescript
fontName?: string | null;
```

### fontsize

# ISCH\_PrimitiveTextModifyOptions.fontSize property

字体大小，单位与画布单位相同（0.01inch，100 = 1inch），`null` 表示默认

## Signature

```typescript
fontSize?: number | null;
```

### italic

# ISCH\_PrimitiveTextModifyOptions.italic property

是否斜体

## Signature

```typescript
italic?: boolean;
```

### rotation

# ISCH\_PrimitiveTextModifyOptions.rotation property

旋转角度，可选 `0` `90` `180` `270`

## Signature

```typescript
rotation?: number;
```

### textcolor

# ISCH\_PrimitiveTextModifyOptions.textColor property

文本颜色，`null` 表示默认

## Signature

```typescript
textColor?: string | null;
```

### underline

# ISCH\_PrimitiveTextModifyOptions.underLine property

是否加下划线

## Signature

```typescript
underLine?: boolean;
```

### x

# ISCH\_PrimitiveTextModifyOptions.x property

坐标 X（画布单位 10mil）

## Signature

```typescript
x?: number;
```

### y

# ISCH\_PrimitiveTextModifyOptions.y property

坐标 Y（画布单位 10mil）

## Signature

```typescript
y?: number;
```
