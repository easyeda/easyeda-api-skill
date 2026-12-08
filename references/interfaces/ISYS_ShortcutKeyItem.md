# ISYS\_ShortcutKeyItem interface

快捷键列表项

## Signature

```typescript
interface ISYS_ShortcutKeyItem
```

## Remarks

本结构为 [getShortcutKeys](../classes/SYS_ShortcutKey.md) 的返回项；与 [ISYS\_ShortcutKeyData](./ISYS_ShortcutKeyData.md) 的区别：生效页面范围字段名为 `documentType`<!-- -->（既有结构为 `range`<!-- -->），且不含 `remark`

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

[documentType](./ISYS_ShortcutKeyItem.md)

</td><td>

</td><td>

Array&lt;[ESYS\_ShortcutKeyEffectiveEditorRange](../enums/ESYS_ShortcutKeyEffectiveEditorRange.md)<!-- -->&gt;

</td><td>

生效的编辑器文档类型

</td></tr>
<tr><td>

[scene](./ISYS_ShortcutKeyItem.md)

</td><td>

</td><td>

Array&lt;[ESYS\_ShortcutKeyEffectiveEditorScene](../enums/ESYS_ShortcutKeyEffectiveEditorScene.md)<!-- -->&gt;

</td><td>

生效场景

</td></tr>
<tr><td>

[shortcutKey](./ISYS_ShortcutKeyItem.md)

</td><td>

</td><td>

[TSYS\_ShortcutKeys](../types/TSYS_ShortcutKeys.md)

</td><td>

快捷键，数组中包含多个元素则表示组合快捷键

</td></tr>
<tr><td>

[title](./ISYS_ShortcutKeyItem.md)

</td><td>

</td><td>

string

</td><td>

快捷键标题（友好名称）

</td></tr>
</tbody></table>

---

## Property Details

### documenttype

# ISYS\_ShortcutKeyItem.documentType property

生效的编辑器文档类型

## Signature

```typescript
documentType: Array<ESYS_ShortcutKeyEffectiveEditorRange>;
```

### scene

# ISYS\_ShortcutKeyItem.scene property

生效场景

## Signature

```typescript
scene: Array<ESYS_ShortcutKeyEffectiveEditorScene>;
```

### shortcutkey

# ISYS\_ShortcutKeyItem.shortcutKey property

快捷键，数组中包含多个元素则表示组合快捷键

## Signature

```typescript
shortcutKey: TSYS_ShortcutKeys;
```

### title

# ISYS\_ShortcutKeyItem.title property

快捷键标题（友好名称）

## Signature

```typescript
title: string;
```
