# ISCH\_SourcePrimitiveComponentCbbCircuitResult interface

电路放置结果

## Signature

```typescript
interface ISCH_SourcePrimitiveComponentCbbCircuitResult
```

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

[cbbUuid](./ISCH_SourcePrimitiveComponentCbbCircuitResult.md)

</td><td>

</td><td>

string

</td><td>

实际落库的模块工程 UUID

</td></tr>
<tr><td>

[groupId](./ISCH_SourcePrimitiveComponentCbbCircuitResult.md)

</td><td>

</td><td>

string

</td><td>

本次铺入图元的复用图块分组编号，可用于识别同一次放置生成的图元

</td></tr>
<tr><td>

[groupName](./ISCH_SourcePrimitiveComponentCbbCircuitResult.md)

</td><td>

</td><td>

string

</td><td>

复用图块组合名，形如 `<模块名>_<序号>`<!-- -->；每次放置都分配新序号（与同名改名的序号相互独立），复用同一模块也各自成组

</td></tr>
<tr><td>

[landingLibraryUuid](./ISCH_SourcePrimitiveComponentCbbCircuitResult.md)

</td><td>

</td><td>

string

</td><td>

模块实际落库的库 UUID（模块始终导入当前工程库，因此为工程 UUID）

</td></tr>
<tr><td>

[moduleName](./ISCH_SourcePrimitiveComponentCbbCircuitResult.md)

</td><td>

</td><td>

string

</td><td>

模块名（落库后的实际名）

`RENAME` 时含新增的 `<序号>` 后缀；复用工程库已有模块时返回工程库中的名字

</td></tr>
<tr><td>

[primitiveIds](./ISCH_SourcePrimitiveComponentCbbCircuitResult.md)

</td><td>

</td><td>

Array&lt;string&gt;

</td><td>

本次铺入的全部图元 ID（符号、导线、网络标签等）

</td></tr>
</tbody></table>

---

## Property Details

### cbbuuid

# ISCH\_SourcePrimitiveComponentCbbCircuitResult.cbbUuid property

实际落库的模块工程 UUID

## Signature

```typescript
cbbUuid: string;
```

### groupid

# ISCH\_SourcePrimitiveComponentCbbCircuitResult.groupId property

本次铺入图元的复用图块分组编号，可用于识别同一次放置生成的图元

## Signature

```typescript
groupId: string;
```

### groupname

# ISCH\_SourcePrimitiveComponentCbbCircuitResult.groupName property

复用图块组合名，形如 `<模块名>_<序号>`<!-- -->；每次放置都分配新序号（与同名改名的序号相互独立），复用同一模块也各自成组

## Signature

```typescript
groupName: string;
```

### landinglibraryuuid

# ISCH\_SourcePrimitiveComponentCbbCircuitResult.landingLibraryUuid property

模块实际落库的库 UUID（模块始终导入当前工程库，因此为工程 UUID）

## Signature

```typescript
landingLibraryUuid: string;
```

### modulename

# ISCH\_SourcePrimitiveComponentCbbCircuitResult.moduleName property

模块名（落库后的实际名）

`RENAME` 时含新增的 `<序号>` 后缀；复用工程库已有模块时返回工程库中的名字

## Signature

```typescript
moduleName: string;
```

### primitiveids

# ISCH\_SourcePrimitiveComponentCbbCircuitResult.primitiveIds property

本次铺入的全部图元 ID（符号、导线、网络标签等）

## Signature

```typescript
primitiveIds: Array<string>;
```
