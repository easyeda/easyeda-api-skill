# ISYS\_HeaderMenuInsertSystemMenuItemOptions interface

插入系统顶部菜单项参数

## Signature

```typescript
interface ISYS_HeaderMenuInsertSystemMenuItemOptions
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

[crossDividerWhenInsert?](./ISYS_HeaderMenuInsertSystemMenuItemOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 在插入时如若指定的菜单项前面存在分隔线，是否跨过该分隔线（即和 insertBefore 指定 ID 的菜单项之间是否可能存在分隔线，这和 insertDividerAfter 并不冲突，因为 insertDividerAfter 在菜单项插入完成后添加）

</td></tr>
<tr><td>

[icon?](./ISYS_HeaderMenuInsertSystemMenuItemOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 菜单项图标，SVG 数据

</td></tr>
<tr><td>

[insertBefore?](./ISYS_HeaderMenuInsertSystemMenuItemOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 在指定 ID 的菜单项的前面插入当前菜单项

</td></tr>
<tr><td>

[insertDividerAfter?](./ISYS_HeaderMenuInsertSystemMenuItemOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否在后面插入分隔线

</td></tr>
<tr><td>

[insertDividerBefore?](./ISYS_HeaderMenuInsertSystemMenuItemOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否在前面插入分隔线

</td></tr>
<tr><td>

[menuItems?](./ISYS_HeaderMenuInsertSystemMenuItemOptions.md)

</td><td>

</td><td>

Array&lt;[ISYS\_HeaderMenuSub1MenuItem](./ISYS_HeaderMenuSub1MenuItem.md) \| [ISYS\_HeaderMenuSub2MenuItem](./ISYS_HeaderMenuSub2MenuItem.md) \| null&gt;

</td><td>

_(Optional)_ 子菜单项

</td></tr>
<tr><td>

[registerFn?](./ISYS_HeaderMenuInsertSystemMenuItemOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 注册方法名称

</td></tr>
<tr><td>

[shortcutKey?](./ISYS_HeaderMenuInsertSystemMenuItemOptions.md)

</td><td>

</td><td>

[TSYS\_ShortcutKeys](../types/TSYS_ShortcutKeys.md)

</td><td>

_(Optional)_ 局部快捷键

</td></tr>
<tr><td>

[title](./ISYS_HeaderMenuInsertSystemMenuItemOptions.md)

</td><td>

</td><td>

string

</td><td>

菜单项的标题

</td></tr>
</tbody></table>

---

## Property Details

### crossdividerwheninsert

# ISYS\_HeaderMenuInsertSystemMenuItemOptions.crossDividerWhenInsert property

在插入时如若指定的菜单项前面存在分隔线，是否跨过该分隔线（即和 insertBefore 指定 ID 的菜单项之间是否可能存在分隔线，这和 insertDividerAfter 并不冲突，因为 insertDividerAfter 在菜单项插入完成后添加）

## Signature

```typescript
crossDividerWhenInsert?: boolean;
```

### icon

# ISYS\_HeaderMenuInsertSystemMenuItemOptions.icon property

菜单项图标，SVG 数据

## Signature

```typescript
icon?: string;
```

### insertbefore

# ISYS\_HeaderMenuInsertSystemMenuItemOptions.insertBefore property

在指定 ID 的菜单项的前面插入当前菜单项

## Signature

```typescript
insertBefore?: string;
```

### insertdividerafter

# ISYS\_HeaderMenuInsertSystemMenuItemOptions.insertDividerAfter property

是否在后面插入分隔线

## Signature

```typescript
insertDividerAfter?: boolean;
```

### insertdividerbefore

# ISYS\_HeaderMenuInsertSystemMenuItemOptions.insertDividerBefore property

是否在前面插入分隔线

## Signature

```typescript
insertDividerBefore?: boolean;
```

### menuitems

# ISYS\_HeaderMenuInsertSystemMenuItemOptions.menuItems property

子菜单项

## Signature

```typescript
menuItems?: Array<ISYS_HeaderMenuSub1MenuItem | ISYS_HeaderMenuSub2MenuItem | null>;
```

### shortcutkey

# ISYS\_HeaderMenuInsertSystemMenuItemOptions.shortcutKey property

局部快捷键

## Signature

```typescript
shortcutKey?: TSYS_ShortcutKeys;
```

### title

# ISYS\_HeaderMenuInsertSystemMenuItemOptions.title property

菜单项的标题

## Signature

```typescript
title: string;
```


---

## Method Details

### registerfn

# ISYS\_HeaderMenuInsertSystemMenuItemOptions.registerFn property

注册方法名称

## Signature

```typescript
registerFn?: string;
```
