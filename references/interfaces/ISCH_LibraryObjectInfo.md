# ISCH\_LibraryObjectInfo interface

关联库对象信息

## Signature

```typescript
interface ISCH_LibraryObjectInfo
```

## Remarks

关联库器件 / 符号 / 封装三者结构相同，共用本类型；`name` 为库中的显示名称， 以最小 UUID 对（`libraryUuid` + `uuid`<!-- -->）创建图元时可能为 `undefined`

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

[libraryUuid](./ISCH_LibraryObjectInfo.md)

</td><td>

</td><td>

string

</td><td>

所属库 UUID

</td></tr>
<tr><td>

[name?](./ISCH_LibraryObjectInfo.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 库对象名称（显示名称）

</td></tr>
<tr><td>

[uuid](./ISCH_LibraryObjectInfo.md)

</td><td>

</td><td>

string

</td><td>

库对象 UUID（器件 / 符号 / 封装的 UUID）

</td></tr>
</tbody></table>

---

## Property Details

### libraryuuid

# ISCH\_LibraryObjectInfo.libraryUuid property

所属库 UUID

## Signature

```typescript
libraryUuid: string;
```

### name

# ISCH\_LibraryObjectInfo.name property

库对象名称（显示名称）

## Signature

```typescript
name?: string;
```

### uuid

# ISCH\_LibraryObjectInfo.uuid property

库对象 UUID（器件 / 符号 / 封装的 UUID）

## Signature

```typescript
uuid: string;
```
