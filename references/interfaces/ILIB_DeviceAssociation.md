# ILIB\_DeviceAssociation interface

器件创建关联参数

## Signature

```typescript
interface ILIB_DeviceAssociation
```

## Remarks

如同时传入 `symbol` 与 `symbolUuid`<!-- -->，则以 `symbol` 为准，`footprint` 与 `footprintUuid` 亦是如此； 多绑定字段 `symbols` / `footprints` 优先于 `symbol` / `symbolUuid` / `footprint` / `footprintUuid`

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

[footprint?](./ILIB_DeviceAssociation.md)

</td><td>

</td><td>

[ILIB\_DeviceAssociationItemIndex](./ILIB_DeviceAssociationItemIndex.md)

</td><td>

_(Optional)_ 关联的已有封装，在 `libraryUuid` 指定的库内关联；与 `footprintUuid` 同时传入时以本字段为准

</td></tr>
<tr><td>

[footprints?](./ILIB_DeviceAssociation.md)

</td><td>

</td><td>

Array&lt;[ILIB\_DeviceFootprintAssociationItem](./ILIB_DeviceFootprintAssociationItem.md)<!-- -->&gt;

</td><td>

_(Optional)_ 绑定的全部封装

</td></tr>
<tr><td>

[footprintUuid?](./ILIB_DeviceAssociation.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 关联的已有封装 UUID，与 `symbolUuid` 同时传入时仅在与所创建器件相同的库内关联

</td></tr>
<tr><td>

[imageData?](./ILIB_DeviceAssociation.md)

</td><td>

</td><td>

File \| Blob

</td><td>

_(Optional)_ 器件图像数据

</td></tr>
<tr><td>

[model3D?](./ILIB_DeviceAssociation.md)

</td><td>

</td><td>

[ILIB\_DeviceAssociationItemIndex](./ILIB_DeviceAssociationItemIndex.md)

</td><td>

_(Optional)_ 关联的已有 3D 模型

</td></tr>
<tr><td>

[symbol?](./ILIB_DeviceAssociation.md)

</td><td>

</td><td>

[ILIB\_DeviceAssociationItemIndex](./ILIB_DeviceAssociationItemIndex.md)

</td><td>

_(Optional)_ 关联的已有符号，在 `libraryUuid` 指定的库内关联；与 `symbolUuid` 同时传入时以本字段为准

</td></tr>
<tr><td>

[symbols?](./ILIB_DeviceAssociation.md)

</td><td>

</td><td>

Array&lt;[ILIB\_DeviceSymbolAssociationItem](./ILIB_DeviceSymbolAssociationItem.md)<!-- -->&gt;

</td><td>

_(Optional)_ 绑定的全部符号

</td></tr>
<tr><td>

[symbolType?](./ILIB_DeviceAssociation.md)

</td><td>

</td><td>

[ELIB\_SymbolType](../enums/ELIB_SymbolType.md)

</td><td>

_(Optional)_ 符号类型，仅在未传入 `symbol` 与 `symbolUuid` 时生效，此时将创建该类型的新符号

</td></tr>
<tr><td>

[symbolUuid?](./ILIB_DeviceAssociation.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 关联的已有符号 UUID，与 `footprintUuid` 同时传入时仅在与所创建器件相同的库内关联

</td></tr>
</tbody></table>

---

## Property Details

### footprint

# ILIB\_DeviceAssociation.footprint property

关联的已有封装，在 `libraryUuid` 指定的库内关联；与 `footprintUuid` 同时传入时以本字段为准

## Signature

```typescript
footprint?: ILIB_DeviceAssociationItemIndex;
```

### footprints

# ILIB\_DeviceAssociation.footprints property

绑定的全部封装

## Signature

```typescript
footprints?: Array<ILIB_DeviceFootprintAssociationItem>;
```

## Remarks

与 `footprint` / `footprintUuid` 同时给出时以本字段为准；允许为空数组以显式解绑全部封装

ADD since EDA v5

### footprintuuid

# ILIB\_DeviceAssociation.footprintUuid property

关联的已有封装 UUID，与 `symbolUuid` 同时传入时仅在与所创建器件相同的库内关联

## Signature

```typescript
footprintUuid?: string;
```

### imagedata

# ILIB\_DeviceAssociation.imageData property

器件图像数据

## Signature

```typescript
imageData?: File | Blob;
```

### model3d

# ILIB\_DeviceAssociation.model3D property

关联的已有 3D 模型

## Signature

```typescript
model3D?: ILIB_DeviceAssociationItemIndex;
```

### symbol

# ILIB\_DeviceAssociation.symbol property

关联的已有符号，在 `libraryUuid` 指定的库内关联；与 `symbolUuid` 同时传入时以本字段为准

## Signature

```typescript
symbol?: ILIB_DeviceAssociationItemIndex;
```

### symbols

# ILIB\_DeviceAssociation.symbols property

绑定的全部符号

## Signature

```typescript
symbols?: Array<ILIB_DeviceSymbolAssociationItem>;
```

## Remarks

与 `symbol` / `symbolUuid` 同时给出时以本字段为准；纯文本项（只给 `name`<!-- -->）将按优先库路径匹配

ADD since EDA v5

### symboltype

# ILIB\_DeviceAssociation.symbolType property

符号类型，仅在未传入 `symbol` 与 `symbolUuid` 时生效，此时将创建该类型的新符号

## Signature

```typescript
symbolType?: ELIB_SymbolType;
```

### symboluuid

# ILIB\_DeviceAssociation.symbolUuid property

关联的已有符号 UUID，与 `footprintUuid` 同时传入时仅在与所创建器件相同的库内关联

## Signature

```typescript
symbolUuid?: string;
```
