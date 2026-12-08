# ILIB\_SymbolWizardDipParams interface

双列直插符号的向导参数

## Signature

```typescript
interface ILIB_SymbolWizardDipParams extends ILIB_SymbolWizardCommonParams
```
**Extends:** [ILIB\_SymbolWizardCommonParams](./ILIB_SymbolWizardCommonParams.md)

## Remarks

引脚只生成在符号的左右两侧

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

[pinNumberDirection?](./ILIB_SymbolWizardDipParams.md)

</td><td>

</td><td>

[ELIB\_SymbolWizardPinNumberDirection](../enums/ELIB_SymbolWizardPinNumberDirection.md)

</td><td>

_(Optional)_ 引脚编号方向，缺省为 `ELIB_SymbolWizardPinNumberDirection.COUNTER_CLOCKWISE`

</td></tr>
<tr><td>

[pinsOnLeft](./ILIB_SymbolWizardDipParams.md)

</td><td>

</td><td>

number

</td><td>

左侧引脚数量

</td></tr>
<tr><td>

[pinsOnRight](./ILIB_SymbolWizardDipParams.md)

</td><td>

</td><td>

number

</td><td>

右侧引脚数量

</td></tr>
<tr><td>

[type](./ILIB_SymbolWizardDipParams.md)

</td><td>

</td><td>

[ELIB\_SymbolWizardType.DIP](../enums/ELIB_SymbolWizardType.md)

</td><td>

符号向导类型

</td></tr>
</tbody></table>

---

## Property Details

### pinnumberdirection

# ILIB\_SymbolWizardDipParams.pinNumberDirection property

引脚编号方向，缺省为 `ELIB_SymbolWizardPinNumberDirection.COUNTER_CLOCKWISE`

## Signature

```typescript
pinNumberDirection?: ELIB_SymbolWizardPinNumberDirection;
```

### pinsonleft

# ILIB\_SymbolWizardDipParams.pinsOnLeft property

左侧引脚数量

## Signature

```typescript
pinsOnLeft: number;
```

### pinsonright

# ILIB\_SymbolWizardDipParams.pinsOnRight property

右侧引脚数量

## Signature

```typescript
pinsOnRight: number;
```

### type

# ILIB\_SymbolWizardDipParams.type property

符号向导类型

## Signature

```typescript
type: ELIB_SymbolWizardType.DIP;
```
