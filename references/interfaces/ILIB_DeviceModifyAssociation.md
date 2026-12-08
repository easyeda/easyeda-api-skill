# ILIB\_DeviceModifyAssociation interface

器件修改关联参数

## Signature

```typescript
interface ILIB_DeviceModifyAssociation
```

## Remarks

如希望清除某项关联，则将其的值设置为 `null`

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

[footprint?](./ILIB_DeviceModifyAssociation.md)

</td><td>

</td><td>

[ILIB\_DeviceAssociationItemIndex](./ILIB_DeviceAssociationItemIndex.md) \| null

</td><td>

_(Optional)_ 关联的已有封装

</td></tr>
<tr><td>

[footprints?](./ILIB_DeviceModifyAssociation.md)

</td><td>

</td><td>

Array&lt;[ILIB\_DeviceFootprintAssociationItem](./ILIB_DeviceFootprintAssociationItem.md)<!-- -->&gt; \| null

</td><td>

_(Optional)_ 重设绑定的全部封装

</td></tr>
<tr><td>

[footprintUuid?](./ILIB_DeviceModifyAssociation.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 关联的已有封装 UUID

</td></tr>
<tr><td>

[imageData?](./ILIB_DeviceModifyAssociation.md)

</td><td>

</td><td>

File \| Blob \| null

</td><td>

_(Optional)_ 器件图像数据

</td></tr>
<tr><td>

[model3D?](./ILIB_DeviceModifyAssociation.md)

</td><td>

</td><td>

[ILIB\_DeviceAssociationItemIndex](./ILIB_DeviceAssociationItemIndex.md) \| null

</td><td>

_(Optional)_ 关联的已有 3D 模型

</td></tr>
<tr><td>

[symbol?](./ILIB_DeviceModifyAssociation.md)

</td><td>

</td><td>

[ILIB\_DeviceAssociationItemIndex](./ILIB_DeviceAssociationItemIndex.md)

</td><td>

_(Optional)_ 关联的已有符号

</td></tr>
<tr><td>

[symbols?](./ILIB_DeviceModifyAssociation.md)

</td><td>

</td><td>

Array&lt;[ILIB\_DeviceSymbolAssociationItem](./ILIB_DeviceSymbolAssociationItem.md)<!-- -->&gt; \| null

</td><td>

_(Optional)_ 重设绑定的全部符号

</td></tr>
<tr><td>

[symbolUuid?](./ILIB_DeviceModifyAssociation.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 关联的已有符号 UUID

</td></tr>
</tbody></table>

---

## Property Details

### footprint

# ILIB\_DeviceModifyAssociation.footprint property

关联的已有封装

## Signature

```typescript
footprint?: ILIB_DeviceAssociationItemIndex | null;
```

### footprints

# ILIB\_DeviceModifyAssociation.footprints property

重设绑定的全部封装

## Signature

```typescript
footprints?: Array<ILIB_DeviceFootprintAssociationItem> | null;
```

## Remarks

给出时\*\*整表替换\*\*原有封装绑定；传 `null` 或空数组表示清除全部封装绑定

ADD since EDA v5

### footprintuuid

# ILIB\_DeviceModifyAssociation.footprintUuid property

关联的已有封装 UUID

## Signature

```typescript
footprintUuid?: string | null;
```

### imagedata

# ILIB\_DeviceModifyAssociation.imageData property

器件图像数据

## Signature

```typescript
imageData?: File | Blob | null;
```

### model3d

# ILIB\_DeviceModifyAssociation.model3D property

关联的已有 3D 模型

## Signature

```typescript
model3D?: ILIB_DeviceAssociationItemIndex | null;
```

### symbol

# ILIB\_DeviceModifyAssociation.symbol property

关联的已有符号

## Signature

```typescript
symbol?: ILIB_DeviceAssociationItemIndex;
```

### symbols

# ILIB\_DeviceModifyAssociation.symbols property

重设绑定的全部符号

## Signature

```typescript
symbols?: Array<ILIB_DeviceSymbolAssociationItem> | null;
```

## Remarks

给出时\*\*整表替换\*\*原有符号绑定（不是增量追加），数组顺序即展示顺序； `isPrimary` 为 `true` 的项成为主符号。传空数组表示清除全部符号绑定。 纯文本项（只给 `name`<!-- -->）将按优先库路径匹配

ADD since EDA v5

### symboluuid

# ILIB\_DeviceModifyAssociation.symbolUuid property

关联的已有符号 UUID

## Signature

```typescript
symbolUuid?: string;
```
