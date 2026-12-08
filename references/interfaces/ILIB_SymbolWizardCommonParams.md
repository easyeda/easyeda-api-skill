# ILIB\_SymbolWizardCommonParams interface

符号向导参数中与引脚排布无关的部分

## Signature

```typescript
interface ILIB_SymbolWizardCommonParams
```

## Remarks

引脚间距与引脚长度的单位为原理图数据单位，1 个数据单位跨度等效 `0.01inch`<!-- -->（`10mil`<!-- -->）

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

[originType?](./ILIB_SymbolWizardCommonParams.md)

</td><td>

</td><td>

[ELIB\_SymbolWizardOrigin](../enums/ELIB_SymbolWizardOrigin.md)

</td><td>

_(Optional)_ 原点位置，缺省为 `ELIB_SymbolWizardOrigin.CENTER`

</td></tr>
<tr><td>

[pinDistance?](./ILIB_SymbolWizardCommonParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚间距，缺省为 `10`<!-- -->（0.1inch）

</td></tr>
<tr><td>

[pinLength?](./ILIB_SymbolWizardCommonParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚长度，缺省为 `20`<!-- -->（0.2inch）

</td></tr>
</tbody></table>

---

## Property Details

### origintype

# ILIB\_SymbolWizardCommonParams.originType property

原点位置，缺省为 `ELIB_SymbolWizardOrigin.CENTER`

## Signature

```typescript
originType?: ELIB_SymbolWizardOrigin;
```

### pindistance

# ILIB\_SymbolWizardCommonParams.pinDistance property

引脚间距，缺省为 `10`<!-- -->（0.1inch）

## Signature

```typescript
pinDistance?: number;
```

### pinlength

# ILIB\_SymbolWizardCommonParams.pinLength property

引脚长度，缺省为 `20`<!-- -->（0.2inch）

## Signature

```typescript
pinLength?: number;
```
