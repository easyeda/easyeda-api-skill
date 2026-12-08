# ISCH\_CbbSymbolRef interface

关联库复用模块符号标识

## Signature

```typescript
interface ISCH_CbbSymbolRef
```

## Remarks

`libraryUuid` 是 CBB 工程所在库的 UUID，`cbbUuid` 是 CBB 工程的 UUID，`uuid` 是 CBB 工程内符号的 UUID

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

[cbbUuid](./ISCH_CbbSymbolRef.md)

</td><td>

</td><td>

string

</td><td>

CBB 工程的 UUID

</td></tr>
<tr><td>

[libraryUuid](./ISCH_CbbSymbolRef.md)

</td><td>

</td><td>

string

</td><td>

CBB 工程所在库的 UUID

</td></tr>
<tr><td>

[uuid?](./ISCH_CbbSymbolRef.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ CBB 工程内符号的 UUID，省略时使用模块默认符号

</td></tr>
</tbody></table>

---

## Property Details

### cbbuuid

# ISCH\_CbbSymbolRef.cbbUuid property

CBB 工程的 UUID

## Signature

```typescript
cbbUuid: string;
```

### libraryuuid

# ISCH\_CbbSymbolRef.libraryUuid property

CBB 工程所在库的 UUID

## Signature

```typescript
libraryUuid: string;
```

### uuid

# ISCH\_CbbSymbolRef.uuid property

CBB 工程内符号的 UUID，省略时使用模块默认符号

## Signature

```typescript
uuid?: string;
```
