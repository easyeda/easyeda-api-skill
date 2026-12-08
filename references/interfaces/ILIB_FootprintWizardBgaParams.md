# ILIB\_FootprintWizardBgaParams interface

球栅阵列封装的向导参数

## Signature

```typescript
interface ILIB_FootprintWizardBgaParams extends ILIB_FootprintWizardCommonParams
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

[bodyLength?](./ILIB_FootprintWizardBgaParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 本体长度

</td></tr>
<tr><td>

[bodyWidth?](./ILIB_FootprintWizardBgaParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 本体宽度

</td></tr>
<tr><td>

[columnsPins?](./ILIB_FootprintWizardBgaParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚列数

</td></tr>
<tr><td>

[customPasteMask?](./ILIB_FootprintWizardBgaParams.md)

</td><td>

</td><td>

false \| [ILIB\_FootprintWizardCustomPasteMask](./ILIB_FootprintWizardCustomPasteMask.md)

</td><td>

_(Optional)_ 自定义锡膏层，`false` 表示不自定义

</td></tr>
<tr><td>

[firstPinAt?](./ILIB_FootprintWizardBgaParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardFirstPinPosition](../enums/ELIB_FootprintWizardFirstPinPosition.md)

</td><td>

_(Optional)_ 第一引脚位置

</td></tr>
<tr><td>

[pinDiameter?](./ILIB_FootprintWizardBgaParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 引脚直径

</td></tr>
<tr><td>

[pinPitch?](./ILIB_FootprintWizardBgaParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚间距

</td></tr>
<tr><td>

[pinSpacing?](./ILIB_FootprintWizardBgaParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚纵向间距

</td></tr>
<tr><td>

[rowsPins?](./ILIB_FootprintWizardBgaParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚行数

</td></tr>
<tr><td>

[type](./ILIB_FootprintWizardBgaParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardType.BGA](../enums/ELIB_FootprintWizardType.md)

</td><td>

封装向导类型

</td></tr>
</tbody></table>

---

## Property Details

### bodylength

# ILIB\_FootprintWizardBgaParams.bodyLength property

本体长度

## Signature

```typescript
bodyLength?: TLIB_FootprintWizardDimension;
```

### bodywidth

# ILIB\_FootprintWizardBgaParams.bodyWidth property

本体宽度

## Signature

```typescript
bodyWidth?: TLIB_FootprintWizardDimension;
```

### columnspins

# ILIB\_FootprintWizardBgaParams.columnsPins property

引脚列数

## Signature

```typescript
columnsPins?: number;
```

### custompastemask

# ILIB\_FootprintWizardBgaParams.customPasteMask property

自定义锡膏层，`false` 表示不自定义

## Signature

```typescript
customPasteMask?: false | ILIB_FootprintWizardCustomPasteMask;
```

### firstpinat

# ILIB\_FootprintWizardBgaParams.firstPinAt property

第一引脚位置

## Signature

```typescript
firstPinAt?: ELIB_FootprintWizardFirstPinPosition;
```

### pindiameter

# ILIB\_FootprintWizardBgaParams.pinDiameter property

引脚直径

## Signature

```typescript
pinDiameter?: TLIB_FootprintWizardDimension;
```

### pinpitch

# ILIB\_FootprintWizardBgaParams.pinPitch property

引脚间距

## Signature

```typescript
pinPitch?: number;
```

### pinspacing

# ILIB\_FootprintWizardBgaParams.pinSpacing property

引脚纵向间距

## Signature

```typescript
pinSpacing?: number;
```

### rowspins

# ILIB\_FootprintWizardBgaParams.rowsPins property

引脚行数

## Signature

```typescript
rowsPins?: number;
```

### type

# ILIB\_FootprintWizardBgaParams.type property

封装向导类型

## Signature

```typescript
type: ELIB_FootprintWizardType.BGA;
```
