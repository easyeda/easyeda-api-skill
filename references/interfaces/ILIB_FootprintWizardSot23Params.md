# ILIB\_FootprintWizardSot23Params interface

小外形晶体管封装的向导参数

## Signature

```typescript
interface ILIB_FootprintWizardSot23Params extends ILIB_FootprintWizardCommonParams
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

[bodyLength?](./ILIB_FootprintWizardSot23Params.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 本体长度

</td></tr>
<tr><td>

[bodyWidth?](./ILIB_FootprintWizardSot23Params.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 本体宽度

</td></tr>
<tr><td>

[customPasteMask?](./ILIB_FootprintWizardSot23Params.md)

</td><td>

</td><td>

false \| [ILIB\_FootprintWizardCustomPasteMask](./ILIB_FootprintWizardCustomPasteMask.md)

</td><td>

_(Optional)_ 自定义锡膏层，`false` 表示不自定义

</td></tr>
<tr><td>

[firstPinAt?](./ILIB_FootprintWizardSot23Params.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardFirstPinPosition](../enums/ELIB_FootprintWizardFirstPinPosition.md)

</td><td>

_(Optional)_ 第一引脚位置

</td></tr>
<tr><td>

[height1?](./ILIB_FootprintWizardSot23Params.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚悬空高度（3D 模型参数），当前版本不生效

</td></tr>
<tr><td>

[leadSpan?](./ILIB_FootprintWizardSot23Params.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 引脚跨距

</td></tr>
<tr><td>

[pinLength?](./ILIB_FootprintWizardSot23Params.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚长度

</td></tr>
<tr><td>

[pinPitch?](./ILIB_FootprintWizardSot23Params.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚间距

</td></tr>
<tr><td>

[pins?](./ILIB_FootprintWizardSot23Params.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚总数

</td></tr>
<tr><td>

[pinWidth?](./ILIB_FootprintWizardSot23Params.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚宽度

</td></tr>
<tr><td>

[type](./ILIB_FootprintWizardSot23Params.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardType.SOT23](../enums/ELIB_FootprintWizardType.md)

</td><td>

封装向导类型

</td></tr>
</tbody></table>

---

## Property Details

### bodylength

# ILIB\_FootprintWizardSot23Params.bodyLength property

本体长度

## Signature

```typescript
bodyLength?: TLIB_FootprintWizardDimension;
```

### bodywidth

# ILIB\_FootprintWizardSot23Params.bodyWidth property

本体宽度

## Signature

```typescript
bodyWidth?: TLIB_FootprintWizardDimension;
```

### custompastemask

# ILIB\_FootprintWizardSot23Params.customPasteMask property

自定义锡膏层，`false` 表示不自定义

## Signature

```typescript
customPasteMask?: false | ILIB_FootprintWizardCustomPasteMask;
```

### firstpinat

# ILIB\_FootprintWizardSot23Params.firstPinAt property

第一引脚位置

## Signature

```typescript
firstPinAt?: ELIB_FootprintWizardFirstPinPosition;
```

### height1

# ILIB\_FootprintWizardSot23Params.height1 property

引脚悬空高度（3D 模型参数），当前版本不生效

## Signature

```typescript
height1?: number;
```

### leadspan

# ILIB\_FootprintWizardSot23Params.leadSpan property

引脚跨距

## Signature

```typescript
leadSpan?: TLIB_FootprintWizardDimension;
```

### pinlength

# ILIB\_FootprintWizardSot23Params.pinLength property

引脚长度

## Signature

```typescript
pinLength?: number;
```

### pinpitch

# ILIB\_FootprintWizardSot23Params.pinPitch property

引脚间距

## Signature

```typescript
pinPitch?: number;
```

### pins

# ILIB\_FootprintWizardSot23Params.pins property

引脚总数

## Signature

```typescript
pins?: number;
```

### pinwidth

# ILIB\_FootprintWizardSot23Params.pinWidth property

引脚宽度

## Signature

```typescript
pinWidth?: number;
```

### type

# ILIB\_FootprintWizardSot23Params.type property

封装向导类型

## Signature

```typescript
type: ELIB_FootprintWizardType.SOT23;
```
