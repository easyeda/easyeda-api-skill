# ISCH\_PrimitiveComponentModifySymbolOptions interface

器件符号切换参数

## Signature

```typescript
interface ISCH_PrimitiveComponentModifySymbolOptions
```

## Remarks

给出 `uuid` + `libraryUuid` 时切换到该库内符号；只给 `name`<!-- -->（纯文本）时按优先库路径匹配同名符号。 该项为\*\*主符号\*\*时，纯文本会被自动解析为库内 UUID；该项为\*\*备选符号\*\*时保留纯文本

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

[libraryUuid?](./ISCH_PrimitiveComponentModifySymbolOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 符号所属库 UUID，与 `uuid` 成对给出时切换到该库内符号

</td></tr>
<tr><td>

[name?](./ISCH_PrimitiveComponentModifySymbolOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 符号名称（纯文本），`uuid` / `libraryUuid` 均省略时按优先库路径匹配同名符号

</td></tr>
<tr><td>

[uuid?](./ISCH_PrimitiveComponentModifySymbolOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 符号 UUID，与 `libraryUuid` 成对给出时切换到该库内符号

</td></tr>
</tbody></table>

---

## Property Details

### libraryuuid

# ISCH\_PrimitiveComponentModifySymbolOptions.libraryUuid property

符号所属库 UUID，与 `uuid` 成对给出时切换到该库内符号

## Signature

```typescript
libraryUuid?: string;
```

### name

# ISCH\_PrimitiveComponentModifySymbolOptions.name property

符号名称（纯文本），`uuid` / `libraryUuid` 均省略时按优先库路径匹配同名符号

## Signature

```typescript
name?: string;
```

### uuid

# ISCH\_PrimitiveComponentModifySymbolOptions.uuid property

符号 UUID，与 `libraryUuid` 成对给出时切换到该库内符号

## Signature

```typescript
uuid?: string;
```
