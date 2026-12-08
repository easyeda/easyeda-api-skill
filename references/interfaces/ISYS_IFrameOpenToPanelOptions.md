# ISYS\_IFrameOpenToPanelOptions interface

内联框架面板窗口打开参数

## Signature

```typescript
interface ISYS_IFrameOpenToPanelOptions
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

[buttonCallbackFn?](./ISYS_IFrameOpenToPanelOptions.md)

</td><td>

</td><td>

(button: 'close') =&gt; void \| Promise&lt;void&gt;

</td><td>

_(Optional)_ 按钮点击回调

</td></tr>
<tr><td>

[closeButton?](./ISYS_IFrameOpenToPanelOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否显示关闭按钮

</td></tr>
<tr><td>

[onBeforeCloseCallFn?](./ISYS_IFrameOpenToPanelOptions.md)

</td><td>

</td><td>

() =&gt; boolean \| undefined \| Promise&lt;boolean \| undefined&gt;

</td><td>

_(Optional)_ 关闭前回调：回调返回 `false` 时阻止按钮触发

</td></tr>
<tr><td>

[title?](./ISYS_IFrameOpenToPanelOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ IFrame 标题

</td></tr>
</tbody></table>

---

## Property Details

### buttoncallbackfn

# ISYS\_IFrameOpenToPanelOptions.buttonCallbackFn property

按钮点击回调

## Signature

```typescript
buttonCallbackFn?: (button: 'close') => void | Promise<void>;
```

### closebutton

# ISYS\_IFrameOpenToPanelOptions.closeButton property

是否显示关闭按钮

## Signature

```typescript
closeButton?: boolean;
```

### onbeforeclosecallfn

# ISYS\_IFrameOpenToPanelOptions.onBeforeCloseCallFn property

关闭前回调：回调返回 `false` 时阻止按钮触发

## Signature

```typescript
onBeforeCloseCallFn?: () => boolean | undefined | Promise<boolean | undefined>;
```

### title

# ISYS\_IFrameOpenToPanelOptions.title property

IFrame 标题

## Signature

```typescript
title?: string;
```
