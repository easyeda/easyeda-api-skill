# ILIB\_FootprintWizardHeaderHParams interface

卧式排针封装的向导参数

## Signature

```typescript
interface ILIB_FootprintWizardHeaderHParams extends ILIB_FootprintWizardCommonParams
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

[bodyLength?](./ILIB_FootprintWizardHeaderHParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 本体长度

</td></tr>
<tr><td>

[bodyWidth?](./ILIB_FootprintWizardHeaderHParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 本体宽度

</td></tr>
<tr><td>

[columnsPins?](./ILIB_FootprintWizardHeaderHParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚列数

</td></tr>
<tr><td>

[height1?](./ILIB_FootprintWizardHeaderHParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 底部高度（3D 模型参数），当前版本不生效

</td></tr>
<tr><td>

[padShape?](./ILIB_FootprintWizardHeaderHParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardPadShape](../enums/ELIB_FootprintWizardPadShape.md)

</td><td>

_(Optional)_ 焊盘形状

</td></tr>
<tr><td>

[pinDiameter?](./ILIB_FootprintWizardHeaderHParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 引脚直径

</td></tr>
<tr><td>

[pinLength?](./ILIB_FootprintWizardHeaderHParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚长度

</td></tr>
<tr><td>

[pinPitch?](./ILIB_FootprintWizardHeaderHParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚间距

</td></tr>
<tr><td>

[pinSpacing?](./ILIB_FootprintWizardHeaderHParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚纵向间距

</td></tr>
<tr><td>

[pinWidth1?](./ILIB_FootprintWizardHeaderHParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 弯折间距

</td></tr>
<tr><td>

[rowsPins?](./ILIB_FootprintWizardHeaderHParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚行数

</td></tr>
<tr><td>

[type](./ILIB_FootprintWizardHeaderHParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardType.HEADER\_H](../enums/ELIB_FootprintWizardType.md)

</td><td>

封装向导类型

</td></tr>
</tbody></table>

---

## Property Details

### bodylength

# ILIB\_FootprintWizardHeaderHParams.bodyLength property

本体长度

## Signature

```typescript
bodyLength?: TLIB_FootprintWizardDimension;
```

### bodywidth

# ILIB\_FootprintWizardHeaderHParams.bodyWidth property

本体宽度

## Signature

```typescript
bodyWidth?: TLIB_FootprintWizardDimension;
```

### columnspins

# ILIB\_FootprintWizardHeaderHParams.columnsPins property

引脚列数

## Signature

```typescript
columnsPins?: number;
```

### height1

# ILIB\_FootprintWizardHeaderHParams.height1 property

底部高度（3D 模型参数），当前版本不生效

## Signature

```typescript
height1?: number;
```

### padshape

# ILIB\_FootprintWizardHeaderHParams.padShape property

焊盘形状

## Signature

```typescript
padShape?: ELIB_FootprintWizardPadShape;
```

### pindiameter

# ILIB\_FootprintWizardHeaderHParams.pinDiameter property

引脚直径

## Signature

```typescript
pinDiameter?: TLIB_FootprintWizardDimension;
```

### pinlength

# ILIB\_FootprintWizardHeaderHParams.pinLength property

引脚长度

## Signature

```typescript
pinLength?: number;
```

### pinpitch

# ILIB\_FootprintWizardHeaderHParams.pinPitch property

引脚间距

## Signature

```typescript
pinPitch?: number;
```

### pinspacing

# ILIB\_FootprintWizardHeaderHParams.pinSpacing property

引脚纵向间距

## Signature

```typescript
pinSpacing?: number;
```

### pinwidth1

# ILIB\_FootprintWizardHeaderHParams.pinWidth1 property

弯折间距

## Signature

```typescript
pinWidth1?: number;
```

### rowspins

# ILIB\_FootprintWizardHeaderHParams.rowsPins property

引脚行数

## Signature

```typescript
rowsPins?: number;
```

### type

# ILIB\_FootprintWizardHeaderHParams.type property

封装向导类型

## Signature

```typescript
type: ELIB_FootprintWizardType.HEADER_H;
```
