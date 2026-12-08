# ISCH\_CbbSymbolInfo interface

关联复用模块符号信息

## Signature

```typescript
interface ISCH_CbbSymbolInfo
```

## Remarks

`libraryUuid` 是 CBB 工程所在库的 UUID，`cbbUuid` 是 CBB 工程的 UUID，`uuid` 是 CBB 工程内符号的 UUID，`name` 是符号的显示名称； 后两者在未指定时为 `undefined`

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

[cbbUuid](./ISCH_CbbSymbolInfo.md)

</td><td>

</td><td>

string

</td><td>

CBB 工程的 UUID

</td></tr>
<tr><td>

[libraryUuid](./ISCH_CbbSymbolInfo.md)

</td><td>

</td><td>

string

</td><td>

CBB 工程所在库的 UUID

</td></tr>
<tr><td>

[name?](./ISCH_CbbSymbolInfo.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 符号的显示名称，未指定时为 `undefined`

</td></tr>
<tr><td>

[uuid?](./ISCH_CbbSymbolInfo.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ CBB 工程内符号的 UUID，未指定时为 `undefined`

</td></tr>
</tbody></table>

---

## Property Details

### cbbuuid

# ISCH\_CbbSymbolInfo.cbbUuid property

CBB 工程的 UUID

## Signature

```typescript
cbbUuid: string;
```

### libraryuuid

# ISCH\_CbbSymbolInfo.libraryUuid property

CBB 工程所在库的 UUID

## Signature

```typescript
libraryUuid: string;
```

### name

# ISCH\_CbbSymbolInfo.name property

符号的显示名称，未指定时为 `undefined`

## Signature

```typescript
name?: string;
```

### uuid

# ISCH\_CbbSymbolInfo.uuid property

CBB 工程内符号的 UUID，未指定时为 `undefined`

## Signature

```typescript
uuid?: string;
```
