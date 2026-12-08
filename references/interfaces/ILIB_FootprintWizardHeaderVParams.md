# ILIB\_FootprintWizardHeaderVParams interface

立式排针封装的向导参数

## Signature

```typescript
interface ILIB_FootprintWizardHeaderVParams extends ILIB_FootprintWizardCommonParams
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

[bodyLength?](./ILIB_FootprintWizardHeaderVParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 本体长度

</td></tr>
<tr><td>

[bodyWidth?](./ILIB_FootprintWizardHeaderVParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 本体宽度

</td></tr>
<tr><td>

[columnsPins?](./ILIB_FootprintWizardHeaderVParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚列数

</td></tr>
<tr><td>

[height1?](./ILIB_FootprintWizardHeaderVParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 底部高度（3D 模型参数），当前版本不生效

</td></tr>
<tr><td>

[height2?](./ILIB_FootprintWizardHeaderVParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 顶部高度（3D 模型参数），当前版本不生效

</td></tr>
<tr><td>

[padShape?](./ILIB_FootprintWizardHeaderVParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardPadShape](../enums/ELIB_FootprintWizardPadShape.md)

</td><td>

_(Optional)_ 焊盘形状

</td></tr>
<tr><td>

[pinDiameter?](./ILIB_FootprintWizardHeaderVParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 引脚直径

</td></tr>
<tr><td>

[pinPitch?](./ILIB_FootprintWizardHeaderVParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚间距

</td></tr>
<tr><td>

[pinSpacing?](./ILIB_FootprintWizardHeaderVParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚纵向间距

</td></tr>
<tr><td>

[rowsPins?](./ILIB_FootprintWizardHeaderVParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚行数

</td></tr>
<tr><td>

[type](./ILIB_FootprintWizardHeaderVParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardType.HEADER\_V](../enums/ELIB_FootprintWizardType.md)

</td><td>

封装向导类型

</td></tr>
</tbody></table>

---

## Property Details

### bodylength

# ILIB\_FootprintWizardHeaderVParams.bodyLength property

本体长度

## Signature

```typescript
bodyLength?: TLIB_FootprintWizardDimension;
```

### bodywidth

# ILIB\_FootprintWizardHeaderVParams.bodyWidth property

本体宽度

## Signature

```typescript
bodyWidth?: TLIB_FootprintWizardDimension;
```

### columnspins

# ILIB\_FootprintWizardHeaderVParams.columnsPins property

引脚列数

## Signature

```typescript
columnsPins?: number;
```

### height1

# ILIB\_FootprintWizardHeaderVParams.height1 property

底部高度（3D 模型参数），当前版本不生效

## Signature

```typescript
height1?: number;
```

### height2

# ILIB\_FootprintWizardHeaderVParams.height2 property

顶部高度（3D 模型参数），当前版本不生效

## Signature

```typescript
height2?: number;
```

### padshape

# ILIB\_FootprintWizardHeaderVParams.padShape property

焊盘形状

## Signature

```typescript
padShape?: ELIB_FootprintWizardPadShape;
```

### pindiameter

# ILIB\_FootprintWizardHeaderVParams.pinDiameter property

引脚直径

## Signature

```typescript
pinDiameter?: TLIB_FootprintWizardDimension;
```

### pinpitch

# ILIB\_FootprintWizardHeaderVParams.pinPitch property

引脚间距

## Signature

```typescript
pinPitch?: number;
```

### pinspacing

# ILIB\_FootprintWizardHeaderVParams.pinSpacing property

引脚纵向间距

## Signature

```typescript
pinSpacing?: number;
```

### rowspins

# ILIB\_FootprintWizardHeaderVParams.rowsPins property

引脚行数

## Signature

```typescript
rowsPins?: number;
```

### type

# ILIB\_FootprintWizardHeaderVParams.type property

封装向导类型

## Signature

```typescript
type: ELIB_FootprintWizardType.HEADER_V;
```
