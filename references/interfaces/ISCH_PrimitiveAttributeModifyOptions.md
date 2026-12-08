# ISCH\_PrimitiveAttributeModifyOptions interface

属性图元修改参数

## Signature

```typescript
interface ISCH_PrimitiveAttributeModifyOptions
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

[alignMode?](./ISCH_PrimitiveAttributeModifyOptions.md)

</td><td>

</td><td>

[ESCH\_PrimitiveTextAlignMode](../enums/ESCH_PrimitiveTextAlignMode.md) \| null

</td><td>

_(Optional)_ 对齐模式，`null` 表示跟随默认样式

</td></tr>
<tr><td>

[bold?](./ISCH_PrimitiveAttributeModifyOptions.md)

</td><td>

</td><td>

boolean \| null

</td><td>

_(Optional)_ 是否加粗

</td></tr>
<tr><td>

[color?](./ISCH_PrimitiveAttributeModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 文本颜色，`null` 表示跟随默认颜色

</td></tr>
<tr><td>

[fillColor?](./ISCH_PrimitiveAttributeModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 填充颜色（底色），`null` 表示无底色

</td></tr>
<tr><td>

[fontName?](./ISCH_PrimitiveAttributeModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 字体名称，`null` 表示跟随默认字体

</td></tr>
<tr><td>

[fontSize?](./ISCH_PrimitiveAttributeModifyOptions.md)

</td><td>

</td><td>

number \| null

</td><td>

_(Optional)_ 字体大小，单位与画布单位相同（0.01inch，100 = 1inch），`null` 表示跟随默认字号

</td></tr>
<tr><td>

[italic?](./ISCH_PrimitiveAttributeModifyOptions.md)

</td><td>

</td><td>

boolean \| null

</td><td>

_(Optional)_ 是否斜体

</td></tr>
<tr><td>

[key?](./ISCH_PrimitiveAttributeModifyOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 属性键

</td></tr>
<tr><td>

[keyVisible?](./ISCH_PrimitiveAttributeModifyOptions.md)

</td><td>

</td><td>

boolean \| null

</td><td>

_(Optional)_ 键是否显示

</td></tr>
<tr><td>

[rotation?](./ISCH_PrimitiveAttributeModifyOptions.md)

</td><td>

</td><td>

number \| null

</td><td>

_(Optional)_ 旋转角度（单位：度）

</td></tr>
<tr><td>

[underLine?](./ISCH_PrimitiveAttributeModifyOptions.md)

</td><td>

</td><td>

boolean \| null

</td><td>

_(Optional)_ 是否加下划线

</td></tr>
<tr><td>

[value?](./ISCH_PrimitiveAttributeModifyOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 属性值

</td></tr>
<tr><td>

[valueVisible?](./ISCH_PrimitiveAttributeModifyOptions.md)

</td><td>

</td><td>

boolean \| null

</td><td>

_(Optional)_ 值是否显示

</td></tr>
<tr><td>

[x?](./ISCH_PrimitiveAttributeModifyOptions.md)

</td><td>

</td><td>

number \| null

</td><td>

_(Optional)_ 坐标 X（画布单位 10mil）

</td></tr>
<tr><td>

[y?](./ISCH_PrimitiveAttributeModifyOptions.md)

</td><td>

</td><td>

number \| null

</td><td>

_(Optional)_ 坐标 Y（画布单位 10mil）

</td></tr>
</tbody></table>

---

## Property Details

### alignmode

# ISCH\_PrimitiveAttributeModifyOptions.alignMode property

对齐模式，`null` 表示跟随默认样式

## Signature

```typescript
alignMode?: ESCH_PrimitiveTextAlignMode | null;
```

### bold

# ISCH\_PrimitiveAttributeModifyOptions.bold property

是否加粗

## Signature

```typescript
bold?: boolean | null;
```

### color

# ISCH\_PrimitiveAttributeModifyOptions.color property

文本颜色，`null` 表示跟随默认颜色

## Signature

```typescript
color?: string | null;
```

### fillcolor

# ISCH\_PrimitiveAttributeModifyOptions.fillColor property

填充颜色（底色），`null` 表示无底色

## Signature

```typescript
fillColor?: string | null;
```

### fontname

# ISCH\_PrimitiveAttributeModifyOptions.fontName property

字体名称，`null` 表示跟随默认字体

## Signature

```typescript
fontName?: string | null;
```

### fontsize

# ISCH\_PrimitiveAttributeModifyOptions.fontSize property

字体大小，单位与画布单位相同（0.01inch，100 = 1inch），`null` 表示跟随默认字号

## Signature

```typescript
fontSize?: number | null;
```

### italic

# ISCH\_PrimitiveAttributeModifyOptions.italic property

是否斜体

## Signature

```typescript
italic?: boolean | null;
```

### key

# ISCH\_PrimitiveAttributeModifyOptions.key property

属性键

## Signature

```typescript
key?: string;
```

### keyvisible

# ISCH\_PrimitiveAttributeModifyOptions.keyVisible property

键是否显示

## Signature

```typescript
keyVisible?: boolean | null;
```

### rotation

# ISCH\_PrimitiveAttributeModifyOptions.rotation property

旋转角度（单位：度）

## Signature

```typescript
rotation?: number | null;
```

### underline

# ISCH\_PrimitiveAttributeModifyOptions.underLine property

是否加下划线

## Signature

```typescript
underLine?: boolean | null;
```

### value

# ISCH\_PrimitiveAttributeModifyOptions.value property

属性值

## Signature

```typescript
value?: string;
```

### valuevisible

# ISCH\_PrimitiveAttributeModifyOptions.valueVisible property

值是否显示

## Signature

```typescript
valueVisible?: boolean | null;
```

### x

# ISCH\_PrimitiveAttributeModifyOptions.x property

坐标 X（画布单位 10mil）

## Signature

```typescript
x?: number | null;
```

### y

# ISCH\_PrimitiveAttributeModifyOptions.y property

坐标 Y（画布单位 10mil）

## Signature

```typescript
y?: number | null;
```
