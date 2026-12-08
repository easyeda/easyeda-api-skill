# ILIB\_SymbolRenderImageSource interface

符号渲染图来源

## Signature

```typescript
interface ILIB_SymbolRenderImageSource
```

## Remarks

用于指定要导出渲染图的符号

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

[imageType?](./ILIB_SymbolRenderImageSource.md)

</td><td>

</td><td>

'png' \| 'svg'

</td><td>

_(Optional)_ 输出图片类型，缺省为 `png`

</td></tr>
<tr><td>

[libraryUuid](./ILIB_SymbolRenderImageSource.md)

</td><td>

</td><td>

string

</td><td>

符号所属库 UUID，可以使用 [LIB\_LibrariesList](../classes/LIB_LibrariesList.md) 内的接口获取

</td></tr>
<tr><td>

[subPartName?](./ILIB_SymbolRenderImageSource.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 子部件名称，多子部件符号用于指定部件，省略时取第一个部件

</td></tr>
<tr><td>

[symbolUuid](./ILIB_SymbolRenderImageSource.md)

</td><td>

</td><td>

string

</td><td>

符号 UUID

</td></tr>
</tbody></table>

---

## Property Details

### imagetype

# ILIB\_SymbolRenderImageSource.imageType property

输出图片类型，缺省为 `png`

## Signature

```typescript
imageType?: 'png' | 'svg';
```

### libraryuuid

# ILIB\_SymbolRenderImageSource.libraryUuid property

符号所属库 UUID，可以使用 [LIB\_LibrariesList](../classes/LIB_LibrariesList.md) 内的接口获取

## Signature

```typescript
libraryUuid: string;
```

### subpartname

# ILIB\_SymbolRenderImageSource.subPartName property

子部件名称，多子部件符号用于指定部件，省略时取第一个部件

## Signature

```typescript
subPartName?: string;
```

### symboluuid

# ILIB\_SymbolRenderImageSource.symbolUuid property

符号 UUID

## Signature

```typescript
symbolUuid: string;
```
