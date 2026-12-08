# IPCB\_PrimitiveComponentFootprintLibraryItem interface

以封装身份放置的库项定位

## Signature

```typescript
interface IPCB_PrimitiveComponentFootprintLibraryItem
```

## Remarks

传入  时，`libraryType` 固定为 `ELIB_LibraryType.FOOTPRINT`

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

[libraryType](./IPCB_PrimitiveComponentFootprintLibraryItem.md)

</td><td>

</td><td>

[ELIB\_LibraryType.FOOTPRINT](../enums/ELIB_LibraryType.md)

</td><td>

库类型，固定为 `ELIB_LibraryType.FOOTPRINT`<!-- -->，表示按封装身份放置

</td></tr>
<tr><td>

[libraryUuid](./IPCB_PrimitiveComponentFootprintLibraryItem.md)

</td><td>

</td><td>

string

</td><td>

关联库的 UUID

</td></tr>
<tr><td>

[uuid](./IPCB_PrimitiveComponentFootprintLibraryItem.md)

</td><td>

</td><td>

string

</td><td>

库封装的 UUID

</td></tr>
</tbody></table>

---

## Property Details

### librarytype

# IPCB\_PrimitiveComponentFootprintLibraryItem.libraryType property

库类型，固定为 `ELIB_LibraryType.FOOTPRINT`<!-- -->，表示按封装身份放置

## Signature

```typescript
libraryType: ELIB_LibraryType.FOOTPRINT;
```

### libraryuuid

# IPCB\_PrimitiveComponentFootprintLibraryItem.libraryUuid property

关联库的 UUID

## Signature

```typescript
libraryUuid: string;
```

### uuid

# IPCB\_PrimitiveComponentFootprintLibraryItem.uuid property

库封装的 UUID

## Signature

```typescript
uuid: string;
```
