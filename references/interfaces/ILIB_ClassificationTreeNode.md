# ILIB\_ClassificationTreeNode interface

> Warning: This API is now obsolete.
>
> since EDA v3.2; dropped EDA v3.3

分类树节点（带 UUID）

## Signature

```typescript
interface ILIB_ClassificationTreeNode
```

## Remarks

与 [ILIB\_ClassificationNode](./ILIB_ClassificationNode.md) 的区别：本类型节点带分类 UUID，且 `children` 的元素不再嵌套 `children`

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

[children?](./ILIB_ClassificationTreeNode.md)

</td><td>

</td><td>

Array&lt;[ILIB\_ClassificationRef](./ILIB_ClassificationRef.md)<!-- -->&gt; \| undefined

</td><td>

_(Optional)_ 子分类节点数组，元素不再嵌套 `children`

</td></tr>
<tr><td>

[name](./ILIB_ClassificationTreeNode.md)

</td><td>

</td><td>

string

</td><td>

分类名称

</td></tr>
<tr><td>

[uuid](./ILIB_ClassificationTreeNode.md)

</td><td>

</td><td>

string

</td><td>

分类 UUID

</td></tr>
</tbody></table>

---

## Property Details

### children

# ILIB\_ClassificationTreeNode.children property

子分类节点数组，元素不再嵌套 `children`

## Signature

```typescript
children?: Array<ILIB_ClassificationRef> | undefined;
```

### name

# ILIB\_ClassificationTreeNode.name property

分类名称

## Signature

```typescript
name: string;
```

### uuid

# ILIB\_ClassificationTreeNode.uuid property

分类 UUID

## Signature

```typescript
uuid: string;
```
