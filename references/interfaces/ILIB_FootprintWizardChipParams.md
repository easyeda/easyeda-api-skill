# ILIB\_FootprintWizardChipParams interface

片式元件封装的向导参数

## Signature

```typescript
interface ILIB_FootprintWizardChipParams extends ILIB_FootprintWizardCommonParams
```
**Extends:** [ILIB\_FootprintWizardCommonParams](./ILIB_FootprintWizardCommonParams.md)

## Remarks

所有尺寸的单位为毫米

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

[bodyLength?](./ILIB_FootprintWizardChipParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 本体长度

</td></tr>
<tr><td>

[bodyWidth?](./ILIB_FootprintWizardChipParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 本体宽度

</td></tr>
<tr><td>

[componentType?](./ILIB_FootprintWizardChipParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardComponentType](../enums/ELIB_FootprintWizardComponentType.md)

</td><td>

_(Optional)_ 器件类型

</td></tr>
<tr><td>

[customPasteMask?](./ILIB_FootprintWizardChipParams.md)

</td><td>

</td><td>

false \| [ILIB\_FootprintWizardCustomPasteMask](./ILIB_FootprintWizardCustomPasteMask.md)

</td><td>

_(Optional)_ 自定义锡膏层，`false` 表示不自定义

</td></tr>
<tr><td>

[pinWidth?](./ILIB_FootprintWizardChipParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚宽度

</td></tr>
<tr><td>

[type](./ILIB_FootprintWizardChipParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardType.CHIP](../enums/ELIB_FootprintWizardType.md)

</td><td>

封装向导类型

</td></tr>
</tbody></table>

---

## Property Details

### bodylength

# ILIB\_FootprintWizardChipParams.bodyLength property

本体长度

## Signature

```typescript
bodyLength?: TLIB_FootprintWizardDimension;
```

### bodywidth

# ILIB\_FootprintWizardChipParams.bodyWidth property

本体宽度

## Signature

```typescript
bodyWidth?: TLIB_FootprintWizardDimension;
```

### componenttype

# ILIB\_FootprintWizardChipParams.componentType property

器件类型

## Signature

```typescript
componentType?: ELIB_FootprintWizardComponentType;
```

### custompastemask

# ILIB\_FootprintWizardChipParams.customPasteMask property

自定义锡膏层，`false` 表示不自定义

## Signature

```typescript
customPasteMask?: false | ILIB_FootprintWizardCustomPasteMask;
```

### pinwidth

# ILIB\_FootprintWizardChipParams.pinWidth property

引脚宽度

## Signature

```typescript
pinWidth?: number;
```

### type

# ILIB\_FootprintWizardChipParams.type property

封装向导类型

## Signature

```typescript
type: ELIB_FootprintWizardType.CHIP;
```
