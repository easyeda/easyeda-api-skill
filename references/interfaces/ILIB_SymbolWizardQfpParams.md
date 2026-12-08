# ILIB\_SymbolWizardQfpParams interface

四边出脚符号的向导参数

## Signature

```typescript
interface ILIB_SymbolWizardQfpParams extends ILIB_SymbolWizardCommonParams
```
**Extends:** [ILIB\_SymbolWizardCommonParams](./ILIB_SymbolWizardCommonParams.md)

## Remarks

引脚生成在符号的四条边上，编号固定按逆时针方向环绕（左边 → 下边 → 右边 → 上边）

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

[pinsOnBottom](./ILIB_SymbolWizardQfpParams.md)

</td><td>

</td><td>

number

</td><td>

下侧引脚数量

</td></tr>
<tr><td>

[pinsOnLeft](./ILIB_SymbolWizardQfpParams.md)

</td><td>

</td><td>

number

</td><td>

左侧引脚数量

</td></tr>
<tr><td>

[pinsOnRight](./ILIB_SymbolWizardQfpParams.md)

</td><td>

</td><td>

number

</td><td>

右侧引脚数量

</td></tr>
<tr><td>

[pinsOnTop](./ILIB_SymbolWizardQfpParams.md)

</td><td>

</td><td>

number

</td><td>

上侧引脚数量

</td></tr>
<tr><td>

[type](./ILIB_SymbolWizardQfpParams.md)

</td><td>

</td><td>

[ELIB\_SymbolWizardType.QFP](../enums/ELIB_SymbolWizardType.md)

</td><td>

符号向导类型

</td></tr>
</tbody></table>

---

## Property Details

### pinsonbottom

# ILIB\_SymbolWizardQfpParams.pinsOnBottom property

下侧引脚数量

## Signature

```typescript
pinsOnBottom: number;
```

### pinsonleft

# ILIB\_SymbolWizardQfpParams.pinsOnLeft property

左侧引脚数量

## Signature

```typescript
pinsOnLeft: number;
```

### pinsonright

# ILIB\_SymbolWizardQfpParams.pinsOnRight property

右侧引脚数量

## Signature

```typescript
pinsOnRight: number;
```

### pinsontop

# ILIB\_SymbolWizardQfpParams.pinsOnTop property

上侧引脚数量

## Signature

```typescript
pinsOnTop: number;
```

### type

# ILIB\_SymbolWizardQfpParams.type property

符号向导类型

## Signature

```typescript
type: ELIB_SymbolWizardType.QFP;
```
