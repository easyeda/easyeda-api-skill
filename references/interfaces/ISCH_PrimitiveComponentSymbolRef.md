# ISCH\_PrimitiveComponentSymbolRef interface

关联库符号标识

## Signature

```typescript
interface ISCH_PrimitiveComponentSymbolRef
```

## Remarks

用于 [create](../classes/SCH_PrimitiveComponent.md)<!-- -->，`libraryType` 必须为 `ELIB_LibraryType.SYMBOL`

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

[libraryType](./ISCH_PrimitiveComponentSymbolRef.md)

</td><td>

</td><td>

[ELIB\_LibraryType.SYMBOL](../enums/ELIB_LibraryType.md)

</td><td>

库类型，固定为 `ELIB_LibraryType.SYMBOL`

</td></tr>
<tr><td>

[libraryUuid](./ISCH_PrimitiveComponentSymbolRef.md)

</td><td>

</td><td>

string

</td><td>

所属库 UUID

</td></tr>
<tr><td>

[uuid](./ISCH_PrimitiveComponentSymbolRef.md)

</td><td>

</td><td>

string

</td><td>

符号 UUID

</td></tr>
</tbody></table>

---

## Property Details

### librarytype

# ISCH\_PrimitiveComponentSymbolRef.libraryType property

库类型，固定为 `ELIB_LibraryType.SYMBOL`

## Signature

```typescript
libraryType: ELIB_LibraryType.SYMBOL;
```

### libraryuuid

# ISCH\_PrimitiveComponentSymbolRef.libraryUuid property

所属库 UUID

## Signature

```typescript
libraryUuid: string;
```

### uuid

# ISCH\_PrimitiveComponentSymbolRef.uuid property

符号 UUID

## Signature

```typescript
uuid: string;
```
