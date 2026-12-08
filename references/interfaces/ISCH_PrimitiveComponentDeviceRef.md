# ISCH\_PrimitiveComponentDeviceRef interface

关联库器件标识

## Signature

```typescript
interface ISCH_PrimitiveComponentDeviceRef
```

## Remarks

用于 [create](../classes/SCH_PrimitiveComponent.md)<!-- -->，`libraryType` 省略时按器件处理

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

[libraryType?](./ISCH_PrimitiveComponentDeviceRef.md)

</td><td>

</td><td>

[ELIB\_LibraryType.DEVICE](../enums/ELIB_LibraryType.md)

</td><td>

_(Optional)_ 库类型，固定为 `ELIB_LibraryType.DEVICE`<!-- -->，省略时按器件处理

</td></tr>
<tr><td>

[libraryUuid](./ISCH_PrimitiveComponentDeviceRef.md)

</td><td>

</td><td>

string

</td><td>

所属库 UUID

</td></tr>
<tr><td>

[symbol?](./ISCH_PrimitiveComponentDeviceRef.md)

</td><td>

</td><td>

[ISCH\_PrimitiveComponentSymbolTarget](./ISCH_PrimitiveComponentSymbolTarget.md)

</td><td>

_(Optional)_ 指定使用的符号（[ISCH\_PrimitiveComponentSymbolTarget](./ISCH_PrimitiveComponentSymbolTarget.md)<!-- -->）

</td></tr>
<tr><td>

[symbolName?](./ISCH_PrimitiveComponentDeviceRef.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 指定使用的符号名称（纯文本）

</td></tr>
<tr><td>

[uuid](./ISCH_PrimitiveComponentDeviceRef.md)

</td><td>

</td><td>

string

</td><td>

器件 UUID

</td></tr>
</tbody></table>

---

## Property Details

### librarytype

# ISCH\_PrimitiveComponentDeviceRef.libraryType property

库类型，固定为 `ELIB_LibraryType.DEVICE`<!-- -->，省略时按器件处理

## Signature

```typescript
libraryType?: ELIB_LibraryType.DEVICE;
```

### libraryuuid

# ISCH\_PrimitiveComponentDeviceRef.libraryUuid property

所属库 UUID

## Signature

```typescript
libraryUuid: string;
```

### symbol

# ISCH\_PrimitiveComponentDeviceRef.symbol property

指定使用的符号（[ISCH\_PrimitiveComponentSymbolTarget](./ISCH_PrimitiveComponentSymbolTarget.md)<!-- -->）

## Signature

```typescript
symbol?: ISCH_PrimitiveComponentSymbolTarget;
```

## Remarks

`uuid` 与 `libraryUuid` 成对给出，指向库中确定符号；与 `symbolName` 同时给出时以本字段为准

ADD since EDA v5

### symbolname

# ISCH\_PrimitiveComponentDeviceRef.symbolName property

指定使用的符号名称（纯文本）

## Signature

```typescript
symbolName?: string;
```

## Remarks

省略 `symbol` 时按设置内的优先库路径依次匹配库中同名符号，首个命中项即为实际符号；两者均省略时使用器件的主符号

ADD since EDA v5

### uuid

# ISCH\_PrimitiveComponentDeviceRef.uuid property

器件 UUID

## Signature

```typescript
uuid: string;
```
