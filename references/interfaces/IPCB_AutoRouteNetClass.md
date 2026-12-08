# IPCB\_AutoRouteNetClass interface

极速引擎单端网络类

## Signature

```typescript
interface IPCB_AutoRouteNetClass
```

## Remarks

同优先级按数组顺序首匹配，命中即停，不叠加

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

[decouple?](./IPCB_AutoRouteNetClass.md)

</td><td>

</td><td>

boolean \| null

</td><td>

_(Optional)_ 是否参与去耦绑定

</td></tr>
<tr><td>

[layerCost?](./IPCB_AutoRouteNetClass.md)

</td><td>

</td><td>

Record&lt;string, number&gt;

</td><td>

_(Optional)_ 按层追加的长度代价，形如 `{ "2": 1.2 }`

</td></tr>
<tr><td>

[layers?](./IPCB_AutoRouteNetClass.md)

</td><td>

</td><td>

Array&lt;number&gt;

</td><td>

_(Optional)_ 允许参与布线的层 ID 数组

</td></tr>
<tr><td>

[name?](./IPCB_AutoRouteNetClass.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 类名标签

</td></tr>
<tr><td>

[neck?](./IPCB_AutoRouteNetClass.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 细间距颈缩线宽

</td></tr>
<tr><td>

[neckCost?](./IPCB_AutoRouteNetClass.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 降宽档的长度代价

</td></tr>
<tr><td>

[nets?](./IPCB_AutoRouteNetClass.md)

</td><td>

</td><td>

Array&lt;string&gt;

</td><td>

_(Optional)_ 网络名模式数组（支持 `*` / `?` glob 与 `/regex/flags`<!-- -->）

</td></tr>
<tr><td>

[priority?](./IPCB_AutoRouteNetClass.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 同阶段优先级，越大越先布线

</td></tr>
<tr><td>

[viaCost?](./IPCB_AutoRouteNetClass.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 换层代价

</td></tr>
<tr><td>

[width?](./IPCB_AutoRouteNetClass.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 期望线宽

</td></tr>
<tr><td>

[widths?](./IPCB_AutoRouteNetClass.md)

</td><td>

</td><td>

Array&lt;number&gt;

</td><td>

_(Optional)_ 宽度档数组，内部降序，优先于 `width`

</td></tr>
</tbody></table>

---

## Property Details

### decouple

# IPCB\_AutoRouteNetClass.decouple property

是否参与去耦绑定

## Signature

```typescript
decouple?: boolean | null;
```

### layercost

# IPCB\_AutoRouteNetClass.layerCost property

按层追加的长度代价，形如 `{ "2": 1.2 }`

## Signature

```typescript
layerCost?: Record<string, number>;
```

### layers

# IPCB\_AutoRouteNetClass.layers property

允许参与布线的层 ID 数组

## Signature

```typescript
layers?: Array<number>;
```

## Remarks

只接受数字数组；传对象（如 `{ '1': true }`<!-- -->）会让布线在启动阶段直接抛错，不会静默忽略

### name

# IPCB\_AutoRouteNetClass.name property

类名标签

## Signature

```typescript
name?: string;
```

### neck

# IPCB\_AutoRouteNetClass.neck property

细间距颈缩线宽

## Signature

```typescript
neck?: number;
```

### neckcost

# IPCB\_AutoRouteNetClass.neckCost property

降宽档的长度代价

## Signature

```typescript
neckCost?: number;
```

### nets

# IPCB\_AutoRouteNetClass.nets property

网络名模式数组（支持 `*` / `?` glob 与 `/regex/flags`<!-- -->）

## Signature

```typescript
nets?: Array<string>;
```

### priority

# IPCB\_AutoRouteNetClass.priority property

同阶段优先级，越大越先布线

## Signature

```typescript
priority?: number;
```

### viacost

# IPCB\_AutoRouteNetClass.viaCost property

换层代价

## Signature

```typescript
viaCost?: number;
```

### width

# IPCB\_AutoRouteNetClass.width property

期望线宽

## Signature

```typescript
width?: number;
```

### widths

# IPCB\_AutoRouteNetClass.widths property

宽度档数组，内部降序，优先于 `width`

## Signature

```typescript
widths?: Array<number>;
```
