# ISYS\_IFrameOpenOptions interface

内联框架窗口打开参数

## Signature

```typescript
interface ISYS_IFrameOpenOptions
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

[buttonCallbackFn?](./ISYS_IFrameOpenOptions.md)

</td><td>

</td><td>

(button: 'close' \| 'minimize' \| 'maximize') =&gt; void \| Promise&lt;void&gt;

</td><td>

_(Optional)_ 按钮点击回调

</td></tr>
<tr><td>

[grayscaleMask?](./ISYS_IFrameOpenOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否背景置灰

</td></tr>
<tr><td>

[maximizeButton?](./ISYS_IFrameOpenOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否显示最大化按钮

</td></tr>
<tr><td>

[minimizeButton?](./ISYS_IFrameOpenOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否显示最小化按钮

</td></tr>
<tr><td>

[minimizeStyle?](./ISYS_IFrameOpenOptions.md)

</td><td>

</td><td>

'collapsed' \| 'constricted'

</td><td>

_(Optional)_ 最小化风格：折叠（`collapsed`<!-- -->）或收缩（`constricted`<!-- -->）

</td></tr>
<tr><td>

[onBeforeCloseCallFn?](./ISYS_IFrameOpenOptions.md)

</td><td>

</td><td>

() =&gt; boolean \| undefined \| Promise&lt;boolean \| undefined&gt;

</td><td>

_(Optional)_ 关闭前回调：回调返回 `false` 时阻止按钮触发

</td></tr>
<tr><td>

[title?](./ISYS_IFrameOpenOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ IFrame 标题

</td></tr>
<tr><td>

[x?](./ISYS_IFrameOpenOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 窗口左上点所处页面视口坐标 X（单位：像素）

</td></tr>
<tr><td>

[y?](./ISYS_IFrameOpenOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 窗口左上点所处页面视口坐标 Y（单位：像素）

</td></tr>
</tbody></table>

---

## Property Details

### buttoncallbackfn

# ISYS\_IFrameOpenOptions.buttonCallbackFn property

按钮点击回调

## Signature

```typescript
buttonCallbackFn?: (button: 'close' | 'minimize' | 'maximize') => void | Promise<void>;
```

### grayscalemask

# ISYS\_IFrameOpenOptions.grayscaleMask property

是否背景置灰

## Signature

```typescript
grayscaleMask?: boolean;
```

### maximizebutton

# ISYS\_IFrameOpenOptions.maximizeButton property

是否显示最大化按钮

## Signature

```typescript
maximizeButton?: boolean;
```

### minimizebutton

# ISYS\_IFrameOpenOptions.minimizeButton property

是否显示最小化按钮

## Signature

```typescript
minimizeButton?: boolean;
```

### minimizestyle

# ISYS\_IFrameOpenOptions.minimizeStyle property

最小化风格：折叠（`collapsed`<!-- -->）或收缩（`constricted`<!-- -->）

## Signature

```typescript
minimizeStyle?: 'collapsed' | 'constricted';
```

### onbeforeclosecallfn

# ISYS\_IFrameOpenOptions.onBeforeCloseCallFn property

关闭前回调：回调返回 `false` 时阻止按钮触发

## Signature

```typescript
onBeforeCloseCallFn?: () => boolean | undefined | Promise<boolean | undefined>;
```

### title

# ISYS\_IFrameOpenOptions.title property

IFrame 标题

## Signature

```typescript
title?: string;
```

### x

# ISYS\_IFrameOpenOptions.x property

窗口左上点所处页面视口坐标 X（单位：像素）

## Signature

```typescript
x?: number;
```

## Remarks

ADD since EDA v4

### y

# ISYS\_IFrameOpenOptions.y property

窗口左上点所处页面视口坐标 Y（单位：像素）

## Signature

```typescript
y?: number;
```

## Remarks

ADD since EDA v4
