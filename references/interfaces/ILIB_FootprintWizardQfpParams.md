# ILIB\_FootprintWizardQfpParams interface

方形扁平封装的向导参数

## Signature

```typescript
interface ILIB_FootprintWizardQfpParams extends ILIB_FootprintWizardCommonParams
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

[bodyLength?](./ILIB_FootprintWizardQfpParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 本体长度

</td></tr>
<tr><td>

[bodyWidth?](./ILIB_FootprintWizardQfpParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 本体宽度

</td></tr>
<tr><td>

[columnsPins?](./ILIB_FootprintWizardQfpParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 上下两侧的引脚数量

</td></tr>
<tr><td>

[customPasteMask?](./ILIB_FootprintWizardQfpParams.md)

</td><td>

</td><td>

false \| [ILIB\_FootprintWizardCustomPasteMask](./ILIB_FootprintWizardCustomPasteMask.md)

</td><td>

_(Optional)_ 自定义锡膏层，`false` 表示不自定义

</td></tr>
<tr><td>

[firstPinAt?](./ILIB_FootprintWizardQfpParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardFirstPinPosition](../enums/ELIB_FootprintWizardFirstPinPosition.md)

</td><td>

_(Optional)_ 第一引脚位置

</td></tr>
<tr><td>

[height1?](./ILIB_FootprintWizardQfpParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚悬空高度（3D 模型参数），当前版本不生效

</td></tr>
<tr><td>

[leadSpan?](./ILIB_FootprintWizardQfpParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 引脚跨距

</td></tr>
<tr><td>

[leadSpan2?](./ILIB_FootprintWizardQfpParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 引脚纵向跨距

</td></tr>
<tr><td>

[padShape?](./ILIB_FootprintWizardQfpParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardPadShape](../enums/ELIB_FootprintWizardPadShape.md)

</td><td>

_(Optional)_ 焊盘形状

</td></tr>
<tr><td>

[pinLength?](./ILIB_FootprintWizardQfpParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚长度

</td></tr>
<tr><td>

[pinPitch?](./ILIB_FootprintWizardQfpParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚间距

</td></tr>
<tr><td>

[pinWidth?](./ILIB_FootprintWizardQfpParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚宽度

</td></tr>
<tr><td>

[rowsPins?](./ILIB_FootprintWizardQfpParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 左右两侧的引脚数量

</td></tr>
<tr><td>

[thermalPad?](./ILIB_FootprintWizardQfpParams.md)

</td><td>

</td><td>

false \| [ILIB\_FootprintWizardThermalPad](./ILIB_FootprintWizardThermalPad.md)

</td><td>

_(Optional)_ 散热焊盘，`false` 表示不生成散热焊盘

</td></tr>
<tr><td>

[type](./ILIB_FootprintWizardQfpParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardType.QFP](../enums/ELIB_FootprintWizardType.md)

</td><td>

封装向导类型

</td></tr>
</tbody></table>

---

## Property Details

### bodylength

# ILIB\_FootprintWizardQfpParams.bodyLength property

本体长度

## Signature

```typescript
bodyLength?: TLIB_FootprintWizardDimension;
```

### bodywidth

# ILIB\_FootprintWizardQfpParams.bodyWidth property

本体宽度

## Signature

```typescript
bodyWidth?: TLIB_FootprintWizardDimension;
```

### columnspins

# ILIB\_FootprintWizardQfpParams.columnsPins property

上下两侧的引脚数量

## Signature

```typescript
columnsPins?: number;
```

### custompastemask

# ILIB\_FootprintWizardQfpParams.customPasteMask property

自定义锡膏层，`false` 表示不自定义

## Signature

```typescript
customPasteMask?: false | ILIB_FootprintWizardCustomPasteMask;
```

### firstpinat

# ILIB\_FootprintWizardQfpParams.firstPinAt property

第一引脚位置

## Signature

```typescript
firstPinAt?: ELIB_FootprintWizardFirstPinPosition;
```

### height1

# ILIB\_FootprintWizardQfpParams.height1 property

引脚悬空高度（3D 模型参数），当前版本不生效

## Signature

```typescript
height1?: number;
```

### leadspan

# ILIB\_FootprintWizardQfpParams.leadSpan property

引脚跨距

## Signature

```typescript
leadSpan?: TLIB_FootprintWizardDimension;
```

### leadspan2

# ILIB\_FootprintWizardQfpParams.leadSpan2 property

引脚纵向跨距

## Signature

```typescript
leadSpan2?: TLIB_FootprintWizardDimension;
```

### padshape

# ILIB\_FootprintWizardQfpParams.padShape property

焊盘形状

## Signature

```typescript
padShape?: ELIB_FootprintWizardPadShape;
```

### pinlength

# ILIB\_FootprintWizardQfpParams.pinLength property

引脚长度

## Signature

```typescript
pinLength?: number;
```

### pinpitch

# ILIB\_FootprintWizardQfpParams.pinPitch property

引脚间距

## Signature

```typescript
pinPitch?: number;
```

### pinwidth

# ILIB\_FootprintWizardQfpParams.pinWidth property

引脚宽度

## Signature

```typescript
pinWidth?: number;
```

### rowspins

# ILIB\_FootprintWizardQfpParams.rowsPins property

左右两侧的引脚数量

## Signature

```typescript
rowsPins?: number;
```

### thermalpad

# ILIB\_FootprintWizardQfpParams.thermalPad property

散热焊盘，`false` 表示不生成散热焊盘

## Signature

```typescript
thermalPad?: false | ILIB_FootprintWizardThermalPad;
```

### type

# ILIB\_FootprintWizardQfpParams.type property

封装向导类型

## Signature

```typescript
type: ELIB_FootprintWizardType.QFP;
```
