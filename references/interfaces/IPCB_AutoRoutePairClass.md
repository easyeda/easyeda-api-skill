# IPCB\_AutoRoutePairClass interface

极速引擎差分对类

## Signature

```typescript
interface IPCB_AutoRoutePairClass
```

## Remarks

按差分名或 P 网络名首匹配，命中即停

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

[gap?](./IPCB_AutoRoutePairClass.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 差分边缘距

</td></tr>
<tr><td>

[guard?](./IPCB_AutoRoutePairClass.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 对外保护带宽度

</td></tr>
<tr><td>

[layers?](./IPCB_AutoRoutePairClass.md)

</td><td>

</td><td>

Array&lt;number&gt;

</td><td>

_(Optional)_ 允许参与布线的层 ID 数组

</td></tr>
<tr><td>

[name?](./IPCB_AutoRoutePairClass.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 类名标签

</td></tr>
<tr><td>

[pairs?](./IPCB_AutoRoutePairClass.md)

</td><td>

</td><td>

Array&lt;string&gt;

</td><td>

_(Optional)_ 差分名 / P 网络名模式数组

</td></tr>
<tr><td>

[viaCost?](./IPCB_AutoRoutePairClass.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 换层代价

</td></tr>
<tr><td>

[width?](./IPCB_AutoRoutePairClass.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 单根线宽

</td></tr>
</tbody></table>

---

## Property Details

### gap

# IPCB\_AutoRoutePairClass.gap property

差分边缘距

## Signature

```typescript
gap?: number;
```

### guard

# IPCB\_AutoRoutePairClass.guard property

对外保护带宽度

## Signature

```typescript
guard?: number;
```

### layers

# IPCB\_AutoRoutePairClass.layers property

允许参与布线的层 ID 数组

## Signature

```typescript
layers?: Array<number>;
```

## Remarks

只接受数字数组；传对象会让布线在匹配到该差分对时直接抛错，不会静默忽略

### name

# IPCB\_AutoRoutePairClass.name property

类名标签

## Signature

```typescript
name?: string;
```

### pairs

# IPCB\_AutoRoutePairClass.pairs property

差分名 / P 网络名模式数组

## Signature

```typescript
pairs?: Array<string>;
```

### viacost

# IPCB\_AutoRoutePairClass.viaCost property

换层代价

## Signature

```typescript
viaCost?: number;
```

### width

# IPCB\_AutoRoutePairClass.width property

单根线宽

## Signature

```typescript
width?: number;
```
