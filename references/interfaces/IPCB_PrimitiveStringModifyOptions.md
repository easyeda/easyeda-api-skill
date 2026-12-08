# IPCB\_PrimitiveStringModifyOptions interface

文本图元修改参数

## Signature

```typescript
interface IPCB_PrimitiveStringModifyOptions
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

[alignMode?](./IPCB_PrimitiveStringModifyOptions.md)

</td><td>

</td><td>

[EPCB\_PrimitiveStringAlignMode](../enums/EPCB_PrimitiveStringAlignMode.md)

</td><td>

_(Optional)_ 对齐模式

</td></tr>
<tr><td>

[expansion?](./IPCB_PrimitiveStringModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 反相扩展

</td></tr>
<tr><td>

[fontFamily?](./IPCB_PrimitiveStringModifyOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 字体，需要预先导入嘉立创 EDA，字体不存在时修改将抛错

</td></tr>
<tr><td>

[fontSize?](./IPCB_PrimitiveStringModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 字号

</td></tr>
<tr><td>

[layer?](./IPCB_PrimitiveStringModifyOptions.md)

</td><td>

</td><td>

[TPCB\_LayersOfImage](../types/TPCB_LayersOfImage.md)

</td><td>

_(Optional)_ 层

</td></tr>
<tr><td>

[lineWidth?](./IPCB_PrimitiveStringModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 线宽

</td></tr>
<tr><td>

[mirror?](./IPCB_PrimitiveStringModifyOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否镜像

</td></tr>
<tr><td>

[primitiveLock?](./IPCB_PrimitiveStringModifyOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否锁定

</td></tr>
<tr><td>

[reverse?](./IPCB_PrimitiveStringModifyOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否反相

</td></tr>
<tr><td>

[rotation?](./IPCB_PrimitiveStringModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 旋转角度

</td></tr>
<tr><td>

[text?](./IPCB_PrimitiveStringModifyOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 文本内容

</td></tr>
<tr><td>

[x?](./IPCB_PrimitiveStringModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 坐标 X

</td></tr>
<tr><td>

[y?](./IPCB_PrimitiveStringModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 坐标 Y

</td></tr>
</tbody></table>

---

## Property Details

### alignmode

# IPCB\_PrimitiveStringModifyOptions.alignMode property

对齐模式

## Signature

```typescript
alignMode?: EPCB_PrimitiveStringAlignMode;
```

### expansion

# IPCB\_PrimitiveStringModifyOptions.expansion property

反相扩展

## Signature

```typescript
expansion?: number;
```

### fontfamily

# IPCB\_PrimitiveStringModifyOptions.fontFamily property

字体，需要预先导入嘉立创 EDA，字体不存在时修改将抛错

## Signature

```typescript
fontFamily?: string;
```

### fontsize

# IPCB\_PrimitiveStringModifyOptions.fontSize property

字号

## Signature

```typescript
fontSize?: number;
```

### layer

# IPCB\_PrimitiveStringModifyOptions.layer property

层

## Signature

```typescript
layer?: TPCB_LayersOfImage;
```

### linewidth

# IPCB\_PrimitiveStringModifyOptions.lineWidth property

线宽

## Signature

```typescript
lineWidth?: number;
```

### mirror

# IPCB\_PrimitiveStringModifyOptions.mirror property

是否镜像

## Signature

```typescript
mirror?: boolean;
```

### primitivelock

# IPCB\_PrimitiveStringModifyOptions.primitiveLock property

是否锁定

## Signature

```typescript
primitiveLock?: boolean;
```

### reverse

# IPCB\_PrimitiveStringModifyOptions.reverse property

是否反相

## Signature

```typescript
reverse?: boolean;
```

### rotation

# IPCB\_PrimitiveStringModifyOptions.rotation property

旋转角度

## Signature

```typescript
rotation?: number;
```

### text

# IPCB\_PrimitiveStringModifyOptions.text property

文本内容

## Signature

```typescript
text?: string;
```

### x

# IPCB\_PrimitiveStringModifyOptions.x property

坐标 X

## Signature

```typescript
x?: number;
```

### y

# IPCB\_PrimitiveStringModifyOptions.y property

坐标 Y

## Signature

```typescript
y?: number;
```
