# ISCH\_SourcePrimitiveComponentCbbFromFileOptions interface

从复用模块文件放置的公共选项

## Signature

```typescript
interface ISCH_SourcePrimitiveComponentCbbFromFileOptions extends ISCH_SourceIdentity
```
**Extends:** [ISCH\_SourceIdentity](./ISCH_SourceIdentity.md)

## Remarks

`source` 是复用模块工程归档（`.epro` / `.epro2`<!-- -->）

判重按模块工程 UUID（`cbbUuid`<!-- -->，省略时取归档内的值）加内容哈希进行；`libraryUuid` 不参与判重，只记录来源与来源绑定； 未传 `nameConflict` 时按 `REJECT` 处理（同名且内容不同会返回 `CBB_NAME_CONFLICT`<!-- -->，不是跳过冲突检查）

显式传入的 `cbbUuid` 与归档内的模块工程 UUID 不一致时，按 [PARAM\_CONFLICT](../enums/ESCH_SourceErrorCode.md) 拒绝； `libraryUuid` 指向不存在的库时按 [PARAM\_INVALID](../enums/ESCH_SourceErrorCode.md) 返回——该字段只记录来源， 不会触发工程库导入失败，[CBB\_IMPORT\_FAILED](../enums/ESCH_SourceErrorCode.md) 仅表示模块导入当前工程库失败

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

[cbbUuid?](./ISCH_SourcePrimitiveComponentCbbFromFileOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 来源模块工程 UUID：参与判重与来源绑定，省略时取归档内的模块工程 UUID

</td></tr>
<tr><td>

[libraryUuid?](./ISCH_SourcePrimitiveComponentCbbFromFileOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 来源库 UUID：仅记录来源与来源绑定（用于后续回链），不参与判重，也不改变落库位置（模块始终导入当前工程库）

</td></tr>
<tr><td>

[nameConflict?](./ISCH_SourcePrimitiveComponentCbbFromFileOptions.md)

</td><td>

</td><td>

[ESCH\_SourcePrimitiveComponentCbbNameConflict](../enums/ESCH_SourcePrimitiveComponentCbbNameConflict.md)

</td><td>

_(Optional)_ 同名模块处理策略，缺省 `REJECT`

</td></tr>
<tr><td>

[source](./ISCH_SourcePrimitiveComponentCbbFromFileOptions.md)

</td><td>

</td><td>

File

</td><td>

复用模块归档文件（`.epro` / `.epro2`<!-- -->）

</td></tr>
<tr><td>

[x](./ISCH_SourcePrimitiveComponentCbbFromFileOptions.md)

</td><td>

</td><td>

number

</td><td>

放置锚点 X 坐标（单位 10mil）：模块符号为符号锚点；电路为铺入内容包围盒左上角（`minX`<!-- -->）

</td></tr>
<tr><td>

[y](./ISCH_SourcePrimitiveComponentCbbFromFileOptions.md)

</td><td>

</td><td>

number

</td><td>

放置锚点 Y 坐标（单位 10mil）：模块符号为符号锚点；电路为铺入内容包围盒左上角（`maxY`<!-- -->，Y 轴向上）

</td></tr>
</tbody></table>

---

## Property Details

### cbbuuid

# ISCH\_SourcePrimitiveComponentCbbFromFileOptions.cbbUuid property

来源模块工程 UUID：参与判重与来源绑定，省略时取归档内的模块工程 UUID

## Signature

```typescript
cbbUuid?: string;
```

### libraryuuid

# ISCH\_SourcePrimitiveComponentCbbFromFileOptions.libraryUuid property

来源库 UUID：仅记录来源与来源绑定（用于后续回链），不参与判重，也不改变落库位置（模块始终导入当前工程库）

## Signature

```typescript
libraryUuid?: string;
```

### nameconflict

# ISCH\_SourcePrimitiveComponentCbbFromFileOptions.nameConflict property

同名模块处理策略，缺省 `REJECT`

## Signature

```typescript
nameConflict?: ESCH_SourcePrimitiveComponentCbbNameConflict;
```

### source

# ISCH\_SourcePrimitiveComponentCbbFromFileOptions.source property

复用模块归档文件（`.epro` / `.epro2`<!-- -->）

## Signature

```typescript
source: File;
```

### x

# ISCH\_SourcePrimitiveComponentCbbFromFileOptions.x property

放置锚点 X 坐标（单位 10mil）：模块符号为符号锚点；电路为铺入内容包围盒左上角（`minX`<!-- -->）

## Signature

```typescript
x: number;
```

### y

# ISCH\_SourcePrimitiveComponentCbbFromFileOptions.y property

放置锚点 Y 坐标（单位 10mil）：模块符号为符号锚点；电路为铺入内容包围盒左上角（`maxY`<!-- -->，Y 轴向上）

## Signature

```typescript
y: number;
```
