# IPCB\_LayerModifyOptions interface

图层属性修改参数

## Signature

```typescript
interface IPCB_LayerModifyOptions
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

[color?](./IPCB_LayerModifyOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 颜色（RGB HEX 格式）

</td></tr>
<tr><td>

[name?](./IPCB_LayerModifyOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 名称

</td></tr>
<tr><td>

[transparency?](./IPCB_LayerModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 透明度（%），仅支持 `0` - `100` 之间的数

</td></tr>
<tr><td>

[type?](./IPCB_LayerModifyOptions.md)

</td><td>

</td><td>

[TPCB\_LayerTypesOfInnerLayer](../types/TPCB_LayerTypesOfInnerLayer.md)

</td><td>

_(Optional)_ 类型

</td></tr>
</tbody></table>

---

## Property Details

### color

# IPCB\_LayerModifyOptions.color property

颜色（RGB HEX 格式）

## Signature

```typescript
color?: string;
```

### name

# IPCB\_LayerModifyOptions.name property

名称

## Signature

```typescript
name?: string;
```

### transparency

# IPCB\_LayerModifyOptions.transparency property

透明度（%），仅支持 `0` - `100` 之间的数

## Signature

```typescript
transparency?: number;
```

### type

# IPCB\_LayerModifyOptions.type property

类型

## Signature

```typescript
type?: TPCB_LayerTypesOfInnerLayer;
```
