# ILIB\_FootprintWizardSoicSopParams interface

小外形集成电路封装的向导参数

## Signature

```typescript
interface ILIB_FootprintWizardSoicSopParams extends ILIB_FootprintWizardCommonParams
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

[bodyLength?](./ILIB_FootprintWizardSoicSopParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 本体长度

</td></tr>
<tr><td>

[bodyWidth?](./ILIB_FootprintWizardSoicSopParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 本体宽度

</td></tr>
<tr><td>

[customPasteMask?](./ILIB_FootprintWizardSoicSopParams.md)

</td><td>

</td><td>

false \| [ILIB\_FootprintWizardCustomPasteMask](./ILIB_FootprintWizardCustomPasteMask.md)

</td><td>

_(Optional)_ 自定义锡膏层，`false` 表示不自定义

</td></tr>
<tr><td>

[firstPinAt?](./ILIB_FootprintWizardSoicSopParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardFirstPinPosition](../enums/ELIB_FootprintWizardFirstPinPosition.md)

</td><td>

_(Optional)_ 第一引脚位置

</td></tr>
<tr><td>

[height1?](./ILIB_FootprintWizardSoicSopParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚悬空高度（3D 模型参数），当前版本不生效

</td></tr>
<tr><td>

[leadSpan?](./ILIB_FootprintWizardSoicSopParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 引脚跨距

</td></tr>
<tr><td>

[padShape?](./ILIB_FootprintWizardSoicSopParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardPadShape](../enums/ELIB_FootprintWizardPadShape.md)

</td><td>

_(Optional)_ 焊盘形状

</td></tr>
<tr><td>

[pinLength?](./ILIB_FootprintWizardSoicSopParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚长度

</td></tr>
<tr><td>

[pinPitch?](./ILIB_FootprintWizardSoicSopParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚间距

</td></tr>
<tr><td>

[pins?](./ILIB_FootprintWizardSoicSopParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚总数

</td></tr>
<tr><td>

[pinWidth?](./ILIB_FootprintWizardSoicSopParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚宽度

</td></tr>
<tr><td>

[thermalPad?](./ILIB_FootprintWizardSoicSopParams.md)

</td><td>

</td><td>

false \| [ILIB\_FootprintWizardThermalPad](./ILIB_FootprintWizardThermalPad.md)

</td><td>

_(Optional)_ 散热焊盘，`false` 表示不生成散热焊盘

</td></tr>
<tr><td>

[type](./ILIB_FootprintWizardSoicSopParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardType.SOIC\_SOP](../enums/ELIB_FootprintWizardType.md)

</td><td>

封装向导类型

</td></tr>
</tbody></table>

---

## Property Details

### bodylength

# ILIB\_FootprintWizardSoicSopParams.bodyLength property

本体长度

## Signature

```typescript
bodyLength?: TLIB_FootprintWizardDimension;
```

### bodywidth

# ILIB\_FootprintWizardSoicSopParams.bodyWidth property

本体宽度

## Signature

```typescript
bodyWidth?: TLIB_FootprintWizardDimension;
```

### custompastemask

# ILIB\_FootprintWizardSoicSopParams.customPasteMask property

自定义锡膏层，`false` 表示不自定义

## Signature

```typescript
customPasteMask?: false | ILIB_FootprintWizardCustomPasteMask;
```

### firstpinat

# ILIB\_FootprintWizardSoicSopParams.firstPinAt property

第一引脚位置

## Signature

```typescript
firstPinAt?: ELIB_FootprintWizardFirstPinPosition;
```

### height1

# ILIB\_FootprintWizardSoicSopParams.height1 property

引脚悬空高度（3D 模型参数），当前版本不生效

## Signature

```typescript
height1?: number;
```

### leadspan

# ILIB\_FootprintWizardSoicSopParams.leadSpan property

引脚跨距

## Signature

```typescript
leadSpan?: TLIB_FootprintWizardDimension;
```

### padshape

# ILIB\_FootprintWizardSoicSopParams.padShape property

焊盘形状

## Signature

```typescript
padShape?: ELIB_FootprintWizardPadShape;
```

### pinlength

# ILIB\_FootprintWizardSoicSopParams.pinLength property

引脚长度

## Signature

```typescript
pinLength?: number;
```

### pinpitch

# ILIB\_FootprintWizardSoicSopParams.pinPitch property

引脚间距

## Signature

```typescript
pinPitch?: number;
```

### pins

# ILIB\_FootprintWizardSoicSopParams.pins property

引脚总数

## Signature

```typescript
pins?: number;
```

### pinwidth

# ILIB\_FootprintWizardSoicSopParams.pinWidth property

引脚宽度

## Signature

```typescript
pinWidth?: number;
```

### thermalpad

# ILIB\_FootprintWizardSoicSopParams.thermalPad property

散热焊盘，`false` 表示不生成散热焊盘

## Signature

```typescript
thermalPad?: false | ILIB_FootprintWizardThermalPad;
```

### type

# ILIB\_FootprintWizardSoicSopParams.type property

封装向导类型

## Signature

```typescript
type: ELIB_FootprintWizardType.SOIC_SOP;
```
