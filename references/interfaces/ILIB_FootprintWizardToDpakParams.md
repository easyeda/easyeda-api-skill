# ILIB\_FootprintWizardToDpakParams interface

TO-DPAK 功率封装的向导参数

## Signature

```typescript
interface ILIB_FootprintWizardToDpakParams extends ILIB_FootprintWizardCommonParams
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

[bodyLength?](./ILIB_FootprintWizardToDpakParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 本体长度

</td></tr>
<tr><td>

[bodyWidth?](./ILIB_FootprintWizardToDpakParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 本体宽度

</td></tr>
<tr><td>

[customPasteMask?](./ILIB_FootprintWizardToDpakParams.md)

</td><td>

</td><td>

false \| [ILIB\_FootprintWizardCustomPasteMask](./ILIB_FootprintWizardCustomPasteMask.md)

</td><td>

_(Optional)_ 自定义锡膏层，`false` 表示不自定义

</td></tr>
<tr><td>

[leadSpan?](./ILIB_FootprintWizardToDpakParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 引脚跨距

</td></tr>
<tr><td>

[pinLength?](./ILIB_FootprintWizardToDpakParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚长度

</td></tr>
<tr><td>

[pinLength1?](./ILIB_FootprintWizardToDpakParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 引脚实际长度

</td></tr>
<tr><td>

[pinLength2?](./ILIB_FootprintWizardToDpakParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚长度（3D 模型参数），当前版本不生效

</td></tr>
<tr><td>

[pinPitch?](./ILIB_FootprintWizardToDpakParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚间距

</td></tr>
<tr><td>

[pins?](./ILIB_FootprintWizardToDpakParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚总数

</td></tr>
<tr><td>

[pinWidth?](./ILIB_FootprintWizardToDpakParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚宽度

</td></tr>
<tr><td>

[pinWidth1?](./ILIB_FootprintWizardToDpakParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 引脚高度

</td></tr>
<tr><td>

[type](./ILIB_FootprintWizardToDpakParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardType.TO\_DPAK](../enums/ELIB_FootprintWizardType.md)

</td><td>

封装向导类型

</td></tr>
</tbody></table>

---

## Property Details

### bodylength

# ILIB\_FootprintWizardToDpakParams.bodyLength property

本体长度

## Signature

```typescript
bodyLength?: TLIB_FootprintWizardDimension;
```

### bodywidth

# ILIB\_FootprintWizardToDpakParams.bodyWidth property

本体宽度

## Signature

```typescript
bodyWidth?: TLIB_FootprintWizardDimension;
```

### custompastemask

# ILIB\_FootprintWizardToDpakParams.customPasteMask property

自定义锡膏层，`false` 表示不自定义

## Signature

```typescript
customPasteMask?: false | ILIB_FootprintWizardCustomPasteMask;
```

### leadspan

# ILIB\_FootprintWizardToDpakParams.leadSpan property

引脚跨距

## Signature

```typescript
leadSpan?: TLIB_FootprintWizardDimension;
```

### pinlength

# ILIB\_FootprintWizardToDpakParams.pinLength property

引脚长度

## Signature

```typescript
pinLength?: number;
```

### pinlength1

# ILIB\_FootprintWizardToDpakParams.pinLength1 property

引脚实际长度

## Signature

```typescript
pinLength1?: TLIB_FootprintWizardDimension;
```

### pinlength2

# ILIB\_FootprintWizardToDpakParams.pinLength2 property

引脚长度（3D 模型参数），当前版本不生效

## Signature

```typescript
pinLength2?: number;
```

### pinpitch

# ILIB\_FootprintWizardToDpakParams.pinPitch property

引脚间距

## Signature

```typescript
pinPitch?: number;
```

### pins

# ILIB\_FootprintWizardToDpakParams.pins property

引脚总数

## Signature

```typescript
pins?: number;
```

### pinwidth

# ILIB\_FootprintWizardToDpakParams.pinWidth property

引脚宽度

## Signature

```typescript
pinWidth?: number;
```

### pinwidth1

# ILIB\_FootprintWizardToDpakParams.pinWidth1 property

引脚高度

## Signature

```typescript
pinWidth1?: TLIB_FootprintWizardDimension;
```

### type

# ILIB\_FootprintWizardToDpakParams.type property

封装向导类型

## Signature

```typescript
type: ELIB_FootprintWizardType.TO_DPAK;
```
