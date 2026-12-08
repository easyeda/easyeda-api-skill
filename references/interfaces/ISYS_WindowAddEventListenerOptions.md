# ISYS\_WindowAddEventListenerOptions interface

窗口事件监听参数

## Signature

```typescript
interface ISYS_WindowAddEventListenerOptions
```

## Remarks

本参数将直接传递给 DOM 的 `addEventListener`<!-- -->，语义与 [addEventListener 的 options 参数](https://developer.mozilla.org/docs/Web/API/EventTarget/addEventListener#options) 一致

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

[capture?](./ISYS_WindowAddEventListenerOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否在捕获阶段触发监听

</td></tr>
<tr><td>

[once?](./ISYS_WindowAddEventListenerOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否仅触发一次，触发后自动移除监听

</td></tr>
<tr><td>

[passive?](./ISYS_WindowAddEventListenerOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否为被动监听（监听回调内不调用 `preventDefault()`<!-- -->）

</td></tr>
<tr><td>

[signal?](./ISYS_WindowAddEventListenerOptions.md)

</td><td>

</td><td>

AbortSignal

</td><td>

_(Optional)_ 用于中止监听的 `AbortSignal`

</td></tr>
</tbody></table>

---

## Property Details

### capture

# ISYS\_WindowAddEventListenerOptions.capture property

是否在捕获阶段触发监听

## Signature

```typescript
capture?: boolean;
```

### once

# ISYS\_WindowAddEventListenerOptions.once property

是否仅触发一次，触发后自动移除监听

## Signature

```typescript
once?: boolean;
```

### passive

# ISYS\_WindowAddEventListenerOptions.passive property

是否为被动监听（监听回调内不调用 `preventDefault()`<!-- -->）

## Signature

```typescript
passive?: boolean;
```

### signal

# ISYS\_WindowAddEventListenerOptions.signal property

用于中止监听的 `AbortSignal`

## Signature

```typescript
signal?: AbortSignal;
```
