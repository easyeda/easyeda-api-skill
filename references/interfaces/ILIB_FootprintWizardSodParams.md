# ILIB\_FootprintWizardSodParams interface

小外形二极管封装的向导参数

## Signature

```typescript
interface ILIB_FootprintWizardSodParams extends ILIB_FootprintWizardCommonParams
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

[bodyLength?](./ILIB_FootprintWizardSodParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 本体长度

</td></tr>
<tr><td>

[bodyWidth?](./ILIB_FootprintWizardSodParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 本体宽度

</td></tr>
<tr><td>

[customPasteMask?](./ILIB_FootprintWizardSodParams.md)

</td><td>

</td><td>

false \| [ILIB\_FootprintWizardCustomPasteMask](./ILIB_FootprintWizardCustomPasteMask.md)

</td><td>

_(Optional)_ 自定义锡膏层，`false` 表示不自定义

</td></tr>
<tr><td>

[height1?](./ILIB_FootprintWizardSodParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚悬空高度（3D 模型参数），当前版本不生效

</td></tr>
<tr><td>

[leadSpan?](./ILIB_FootprintWizardSodParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 引脚跨距

</td></tr>
<tr><td>

[padShape?](./ILIB_FootprintWizardSodParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardPadShape](../enums/ELIB_FootprintWizardPadShape.md)

</td><td>

_(Optional)_ 焊盘形状

</td></tr>
<tr><td>

[pinLength?](./ILIB_FootprintWizardSodParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚长度

</td></tr>
<tr><td>

[pinWidth?](./ILIB_FootprintWizardSodParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚宽度

</td></tr>
<tr><td>

[type](./ILIB_FootprintWizardSodParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardType.SOD](../enums/ELIB_FootprintWizardType.md)

</td><td>

封装向导类型

</td></tr>
</tbody></table>

---

## Property Details

### bodylength

# ILIB\_FootprintWizardSodParams.bodyLength property

本体长度

## Signature

```typescript
bodyLength?: TLIB_FootprintWizardDimension;
```

### bodywidth

# ILIB\_FootprintWizardSodParams.bodyWidth property

本体宽度

## Signature

```typescript
bodyWidth?: TLIB_FootprintWizardDimension;
```

### custompastemask

# ILIB\_FootprintWizardSodParams.customPasteMask property

自定义锡膏层，`false` 表示不自定义

## Signature

```typescript
customPasteMask?: false | ILIB_FootprintWizardCustomPasteMask;
```

### height1

# ILIB\_FootprintWizardSodParams.height1 property

引脚悬空高度（3D 模型参数），当前版本不生效

## Signature

```typescript
height1?: number;
```

### leadspan

# ILIB\_FootprintWizardSodParams.leadSpan property

引脚跨距

## Signature

```typescript
leadSpan?: TLIB_FootprintWizardDimension;
```

### padshape

# ILIB\_FootprintWizardSodParams.padShape property

焊盘形状

## Signature

```typescript
padShape?: ELIB_FootprintWizardPadShape;
```

### pinlength

# ILIB\_FootprintWizardSodParams.pinLength property

引脚长度

## Signature

```typescript
pinLength?: number;
```

### pinwidth

# ILIB\_FootprintWizardSodParams.pinWidth property

引脚宽度

## Signature

```typescript
pinWidth?: number;
```

### type

# ILIB\_FootprintWizardSodParams.type property

封装向导类型

## Signature

```typescript
type: ELIB_FootprintWizardType.SOD;
```
