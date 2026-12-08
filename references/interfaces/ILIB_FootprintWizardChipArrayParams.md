# ILIB\_FootprintWizardChipArrayParams interface

片式阵列元件封装的向导参数

## Signature

```typescript
interface ILIB_FootprintWizardChipArrayParams extends ILIB_FootprintWizardCommonParams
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

[bodyLength?](./ILIB_FootprintWizardChipArrayParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 本体长度

</td></tr>
<tr><td>

[bodyWidth?](./ILIB_FootprintWizardChipArrayParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 本体宽度

</td></tr>
<tr><td>

[componentType?](./ILIB_FootprintWizardChipArrayParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardComponentType](../enums/ELIB_FootprintWizardComponentType.md)

</td><td>

_(Optional)_ 器件类型

</td></tr>
<tr><td>

[customPasteMask?](./ILIB_FootprintWizardChipArrayParams.md)

</td><td>

</td><td>

false \| [ILIB\_FootprintWizardCustomPasteMask](./ILIB_FootprintWizardCustomPasteMask.md)

</td><td>

_(Optional)_ 自定义锡膏层，`false` 表示不自定义

</td></tr>
<tr><td>

[firstPinAt?](./ILIB_FootprintWizardChipArrayParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardFirstPinPosition](../enums/ELIB_FootprintWizardFirstPinPosition.md)

</td><td>

_(Optional)_ 第一引脚位置

</td></tr>
<tr><td>

[pinLength?](./ILIB_FootprintWizardChipArrayParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚长度

</td></tr>
<tr><td>

[pinPitch?](./ILIB_FootprintWizardChipArrayParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚间距

</td></tr>
<tr><td>

[pins?](./ILIB_FootprintWizardChipArrayParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚总数

</td></tr>
<tr><td>

[pinWidth?](./ILIB_FootprintWizardChipArrayParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚宽度

</td></tr>
<tr><td>

[type](./ILIB_FootprintWizardChipArrayParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardType.CHIP\_ARRAY](../enums/ELIB_FootprintWizardType.md)

</td><td>

封装向导类型

</td></tr>
</tbody></table>

---

## Property Details

### bodylength

# ILIB\_FootprintWizardChipArrayParams.bodyLength property

本体长度

## Signature

```typescript
bodyLength?: TLIB_FootprintWizardDimension;
```

### bodywidth

# ILIB\_FootprintWizardChipArrayParams.bodyWidth property

本体宽度

## Signature

```typescript
bodyWidth?: TLIB_FootprintWizardDimension;
```

### componenttype

# ILIB\_FootprintWizardChipArrayParams.componentType property

器件类型

## Signature

```typescript
componentType?: ELIB_FootprintWizardComponentType;
```

### custompastemask

# ILIB\_FootprintWizardChipArrayParams.customPasteMask property

自定义锡膏层，`false` 表示不自定义

## Signature

```typescript
customPasteMask?: false | ILIB_FootprintWizardCustomPasteMask;
```

### firstpinat

# ILIB\_FootprintWizardChipArrayParams.firstPinAt property

第一引脚位置

## Signature

```typescript
firstPinAt?: ELIB_FootprintWizardFirstPinPosition;
```

### pinlength

# ILIB\_FootprintWizardChipArrayParams.pinLength property

引脚长度

## Signature

```typescript
pinLength?: number;
```

### pinpitch

# ILIB\_FootprintWizardChipArrayParams.pinPitch property

引脚间距

## Signature

```typescript
pinPitch?: number;
```

### pins

# ILIB\_FootprintWizardChipArrayParams.pins property

引脚总数

## Signature

```typescript
pins?: number;
```

### pinwidth

# ILIB\_FootprintWizardChipArrayParams.pinWidth property

引脚宽度

## Signature

```typescript
pinWidth?: number;
```

### type

# ILIB\_FootprintWizardChipArrayParams.type property

封装向导类型

## Signature

```typescript
type: ELIB_FootprintWizardType.CHIP_ARRAY;
```
