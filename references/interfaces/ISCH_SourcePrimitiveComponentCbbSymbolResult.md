# ISCH\_SourcePrimitiveComponentCbbSymbolResult interface

模块符号放置结果

## Signature

```typescript
interface ISCH_SourcePrimitiveComponentCbbSymbolResult extends ISCH_SourcePrimitiveComponentAddResult
```
**Extends:** [ISCH\_SourcePrimitiveComponentAddResult](./ISCH_SourcePrimitiveComponentAddResult.md)

## Remarks

`designator` 由编辑器按用户偏好分配，未自动分配时为空字符串，不代表放置失败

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

[cbbUuid](./ISCH_SourcePrimitiveComponentCbbSymbolResult.md)

</td><td>

</td><td>

string

</td><td>

实际落库的模块工程 UUID

</td></tr>
<tr><td>

[landingLibraryUuid](./ISCH_SourcePrimitiveComponentCbbSymbolResult.md)

</td><td>

</td><td>

string

</td><td>

模块实际落库的库 UUID（模块始终导入当前工程库，因此为工程 UUID）

</td></tr>
<tr><td>

[moduleName](./ISCH_SourcePrimitiveComponentCbbSymbolResult.md)

</td><td>

</td><td>

string

</td><td>

模块名（落库后的实际名）

`RENAME` 时含新增的 `<序号>` 后缀；复用工程库已有模块时返回工程库中的名字

</td></tr>
<tr><td>

[symbolUuid](./ISCH_SourcePrimitiveComponentCbbSymbolResult.md)

</td><td>

</td><td>

string

</td><td>

使用的模块符号文档 UUID

</td></tr>
</tbody></table>

---

## Property Details

### cbbuuid

# ISCH\_SourcePrimitiveComponentCbbSymbolResult.cbbUuid property

实际落库的模块工程 UUID

## Signature

```typescript
cbbUuid: string;
```

### landinglibraryuuid

# ISCH\_SourcePrimitiveComponentCbbSymbolResult.landingLibraryUuid property

模块实际落库的库 UUID（模块始终导入当前工程库，因此为工程 UUID）

## Signature

```typescript
landingLibraryUuid: string;
```

### modulename

# ISCH\_SourcePrimitiveComponentCbbSymbolResult.moduleName property

模块名（落库后的实际名）

`RENAME` 时含新增的 `<序号>` 后缀；复用工程库已有模块时返回工程库中的名字

## Signature

```typescript
moduleName: string;
```

### symboluuid

# ISCH\_SourcePrimitiveComponentCbbSymbolResult.symbolUuid property

使用的模块符号文档 UUID

## Signature

```typescript
symbolUuid: string;
```
