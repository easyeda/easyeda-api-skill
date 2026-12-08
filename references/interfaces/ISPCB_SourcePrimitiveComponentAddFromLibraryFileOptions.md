# ISPCB\_SourcePrimitiveComponentAddFromLibraryFileOptions interface

从库文件放置器件选项

## Signature

```typescript
interface ISPCB_SourcePrimitiveComponentAddFromLibraryFileOptions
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

[branchUuid?](./ISPCB_SourcePrimitiveComponentAddFromLibraryFileOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 分支 UUID

</td></tr>
<tr><td>

[layer?](./ISPCB_SourcePrimitiveComponentAddFromLibraryFileOptions.md)

</td><td>

</td><td>

[TPCB\_LayersOfComponent](../types/TPCB_LayersOfComponent.md)

</td><td>

_(Optional)_ 层，缺省按编辑器默认（顶层）

</td></tr>
<tr><td>

[pcbName](./ISPCB_SourcePrimitiveComponentAddFromLibraryFileOptions.md)

</td><td>

</td><td>

string

</td><td>

PCB 名称，在工程内唯一

</td></tr>
<tr><td>

[projectId](./ISPCB_SourcePrimitiveComponentAddFromLibraryFileOptions.md)

</td><td>

</td><td>

string

</td><td>

工程 UUID

</td></tr>
<tr><td>

[rotation?](./ISPCB_SourcePrimitiveComponentAddFromLibraryFileOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 旋转角度，单位为度，缺省为 `0`

</td></tr>
<tr><td>

[source](./ISPCB_SourcePrimitiveComponentAddFromLibraryFileOptions.md)

</td><td>

</td><td>

File

</td><td>

elibz / elibz2 库文件

</td></tr>
<tr><td>

[x](./ISPCB_SourcePrimitiveComponentAddFromLibraryFileOptions.md)

</td><td>

</td><td>

number

</td><td>

坐标 X

</td></tr>
<tr><td>

[y](./ISPCB_SourcePrimitiveComponentAddFromLibraryFileOptions.md)

</td><td>

</td><td>

number

</td><td>

坐标 Y

</td></tr>
</tbody></table>

---

## Property Details

### branchuuid

# ISPCB\_SourcePrimitiveComponentAddFromLibraryFileOptions.branchUuid property

分支 UUID

## Signature

```typescript
branchUuid?: string;
```

## Remarks

显式给出时优先；省略时回退当前激活工程的当前分支。 v2 / 无分支工程请显式传 `''`<!-- -->（缺省与「无分支」在通道名上不可区分）

### layer

# ISPCB\_SourcePrimitiveComponentAddFromLibraryFileOptions.layer property

层，缺省按编辑器默认（顶层）

## Signature

```typescript
layer?: TPCB_LayersOfComponent;
```

### pcbname

# ISPCB\_SourcePrimitiveComponentAddFromLibraryFileOptions.pcbName property

PCB 名称，在工程内唯一

## Signature

```typescript
pcbName: string;
```

### projectid

# ISPCB\_SourcePrimitiveComponentAddFromLibraryFileOptions.projectId property

工程 UUID

## Signature

```typescript
projectId: string;
```

### rotation

# ISPCB\_SourcePrimitiveComponentAddFromLibraryFileOptions.rotation property

旋转角度，单位为度，缺省为 `0`

## Signature

```typescript
rotation?: number;
```

### source

# ISPCB\_SourcePrimitiveComponentAddFromLibraryFileOptions.source property

elibz / elibz2 库文件

## Signature

```typescript
source: File;
```

### x

# ISPCB\_SourcePrimitiveComponentAddFromLibraryFileOptions.x property

坐标 X

## Signature

```typescript
x: number;
```

### y

# ISPCB\_SourcePrimitiveComponentAddFromLibraryFileOptions.y property

坐标 Y

## Signature

```typescript
y: number;
```
