# ILIB\_ExtendLibraryDeviceFunctions interface

External library device functions

## Signature

```typescript
interface ILIB_ExtendLibraryDeviceFunctions extends ILIB_ExtendLibraryFunctions
```
**Extends:** [ILIB\_ExtendLibraryFunctions](./ILIB_ExtendLibraryFunctions.md)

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

[getList](./ILIB_ExtendLibraryDeviceFunctions.md)

</td><td>

</td><td>

(props: [ILIB\_ExtendLibrarySearchProperty](./ILIB_ExtendLibrarySearchProperty.md)<!-- -->&lt;{ attributes?: Record&lt;string, string&gt;; symbolType?: [ELIB\_SymbolType](../enums/ELIB_SymbolType.md) }&gt;) =&gt; Promise&lt;[ILIB\_ExtendLibrarySearchResult](./ILIB_ExtendLibrarySearchResult.md)<!-- -->&lt;[ILIB\_ExtendLibraryItemIndex](./ILIB_ExtendLibraryItemIndex.md) &amp; { classification?: [ILIB\_ExtendLibraryClassificationIndex](./ILIB_ExtendLibraryClassificationIndex.md) \| Array&lt;string&gt;; symbol?: [ILIB\_ExtendLibraryItem](./ILIB_ExtendLibraryItem.md) &amp; { symbolType: [ELIB\_SymbolType](../enums/ELIB_SymbolType.md) }; footprint?: [ILIB\_ExtendLibraryItem](./ILIB_ExtendLibraryItem.md)<!-- -->; symbols?: Array&lt;[ILIB\_ExtendLibraryItem](./ILIB_ExtendLibraryItem.md) &amp; { symbolType: [ELIB\_SymbolType](../enums/ELIB_SymbolType.md) }&gt;; footprints?: Array&lt;[ILIB\_ExtendLibraryItem](./ILIB_ExtendLibraryItem.md)<!-- -->&gt;; model3d?: [ILIB\_ExtendLibraryItemIndex](./ILIB_ExtendLibraryItemIndex.md) &amp; { adjustment?: { size?: { x: number; y: number; z: number }; rotation?: { x: number; y: number; z: number }; offset?: { x: number; y: number; z: number } } }; images?: Array&lt;[ILIB\_ExtendLibraryItem](./ILIB_ExtendLibraryItem.md)<!-- -->&gt;; value?: string; supplierPart?: string; manufacturer?: string; description?: string; updateTime?: number; createTime?: number; attributes?: Record&lt;string, string&gt;; }&gt;&gt;

</td><td>

</td></tr>
<tr><td>

[getSupportedPreviewTypes](./ILIB_ExtendLibraryDeviceFunctions.md)

</td><td>

</td><td>

() =&gt; Promise&lt;Array&lt;[ELIB\_PreviewType](../enums/ELIB_PreviewType.md)<!-- -->&gt;&gt;

</td><td>

获取支持的预览类型

</td></tr>
<tr><td>

[getSupportedSymbolTypes](./ILIB_ExtendLibraryDeviceFunctions.md)

</td><td>

</td><td>

() =&gt; Promise&lt;Array&lt;[ELIB\_SymbolType](../enums/ELIB_SymbolType.md)<!-- -->&gt;&gt;

</td><td>

获取支持的符号类型

</td></tr>
</tbody></table>

---

## Property Details

### getlist

# ILIB\_ExtendLibraryDeviceFunctions.getList property

## Signature

```typescript
getList: (
	props: ILIB_ExtendLibrarySearchProperty<{
		attributes?: Record<string, string>;
		symbolType?: ELIB_SymbolType;
	}>,
) =>
	Promise<
		ILIB_ExtendLibrarySearchResult<
			ILIB_ExtendLibraryItemIndex & {
				classification?: ILIB_ExtendLibraryClassificationIndex | Array<string>;
				symbol?: ILIB_ExtendLibraryItem & { symbolType: ELIB_SymbolType };
				footprint?: ILIB_ExtendLibraryItem;
				symbols?: Array<ILIB_ExtendLibraryItem & { symbolType: ELIB_SymbolType }>;
				footprints?: Array<ILIB_ExtendLibraryItem>;
				model3d?: ILIB_ExtendLibraryItemIndex & {
					adjustment?: {
						size?: { x: number; y: number; z: number };
						rotation?: { x: number; y: number; z: number };
						offset?: { x: number; y: number; z: number };
					};
				};
				images?: Array<ILIB_ExtendLibraryItem>;
				value?: string;
				supplierPart?: string;
				manufacturer?: string;
				description?: string;
				updateTime?: number;
				createTime?: number;
				attributes?: Record<string, string>;
			}
		>
	>;
```

### getsupportedpreviewtypes

# ILIB\_ExtendLibraryDeviceFunctions.getSupportedPreviewTypes property

获取支持的预览类型

## Signature

```typescript
getSupportedPreviewTypes: () => Promise<Array<ELIB_PreviewType>>;
```

### getsupportedsymboltypes

# ILIB\_ExtendLibraryDeviceFunctions.getSupportedSymbolTypes property

获取支持的符号类型

## Signature

```typescript
getSupportedSymbolTypes: () => Promise<Array<ELIB_SymbolType>>;
```
