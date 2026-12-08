# ISCH\_PrimitiveComponentModifyFootprintOptions interface

器件封装切换参数

## Signature

```typescript
interface ISCH_PrimitiveComponentModifyFootprintOptions
```

## Remarks

给出 `uuid` + `libraryUuid` 时切换到该库内封装；只给 `name`<!-- -->（纯文本）时按优先库路径匹配同名封装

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

[libraryUuid?](./ISCH_PrimitiveComponentModifyFootprintOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 封装所属库 UUID，与 `uuid` 成对给出时切换到该库内封装

</td></tr>
<tr><td>

[name?](./ISCH_PrimitiveComponentModifyFootprintOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 封装名称（纯文本），`uuid` / `libraryUuid` 均省略时按优先库路径匹配同名封装

</td></tr>
<tr><td>

[uuid?](./ISCH_PrimitiveComponentModifyFootprintOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 封装 UUID，与 `libraryUuid` 成对给出时切换到该库内封装

</td></tr>
</tbody></table>

---

## Property Details

### libraryuuid

# ISCH\_PrimitiveComponentModifyFootprintOptions.libraryUuid property

封装所属库 UUID，与 `uuid` 成对给出时切换到该库内封装

## Signature

```typescript
libraryUuid?: string;
```

### name

# ISCH\_PrimitiveComponentModifyFootprintOptions.name property

封装名称（纯文本），`uuid` / `libraryUuid` 均省略时按优先库路径匹配同名封装

## Signature

```typescript
name?: string;
```

### uuid

# ISCH\_PrimitiveComponentModifyFootprintOptions.uuid property

封装 UUID，与 `libraryUuid` 成对给出时切换到该库内封装

## Signature

```typescript
uuid?: string;
```
