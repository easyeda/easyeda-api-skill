# ILIB\_FootprintWizardDipParams interface

双列直插封装的向导参数

## Signature

```typescript
interface ILIB_FootprintWizardDipParams extends ILIB_FootprintWizardCommonParams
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

[bodyLength?](./ILIB_FootprintWizardDipParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 本体长度

</td></tr>
<tr><td>

[bodyWidth?](./ILIB_FootprintWizardDipParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 本体宽度

</td></tr>
<tr><td>

[firstPinAt?](./ILIB_FootprintWizardDipParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardFirstPinPosition](../enums/ELIB_FootprintWizardFirstPinPosition.md)

</td><td>

_(Optional)_ 第一引脚位置

</td></tr>
<tr><td>

[height1?](./ILIB_FootprintWizardDipParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚悬空高度（3D 模型参数），当前版本不生效

</td></tr>
<tr><td>

[height2?](./ILIB_FootprintWizardDipParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 底部高度（3D 模型参数），当前版本不生效

</td></tr>
<tr><td>

[leadSpan?](./ILIB_FootprintWizardDipParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚跨距

</td></tr>
<tr><td>

[padShape?](./ILIB_FootprintWizardDipParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardPadShape](../enums/ELIB_FootprintWizardPadShape.md)

</td><td>

_(Optional)_ 焊盘形状

</td></tr>
<tr><td>

[pinDiameter?](./ILIB_FootprintWizardDipParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 引脚直径

</td></tr>
<tr><td>

[pinPitch?](./ILIB_FootprintWizardDipParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚间距

</td></tr>
<tr><td>

[pins?](./ILIB_FootprintWizardDipParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚总数，向导界面要求为偶数

</td></tr>
<tr><td>

[pinThickness?](./ILIB_FootprintWizardDipParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚厚度（3D 模型参数），当前版本不生效

</td></tr>
<tr><td>

[type](./ILIB_FootprintWizardDipParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardType.DIP](../enums/ELIB_FootprintWizardType.md)

</td><td>

封装向导类型

</td></tr>
</tbody></table>

---

## Property Details

### bodylength

# ILIB\_FootprintWizardDipParams.bodyLength property

本体长度

## Signature

```typescript
bodyLength?: number;
```

### bodywidth

# ILIB\_FootprintWizardDipParams.bodyWidth property

本体宽度

## Signature

```typescript
bodyWidth?: TLIB_FootprintWizardDimension;
```

### firstpinat

# ILIB\_FootprintWizardDipParams.firstPinAt property

第一引脚位置

## Signature

```typescript
firstPinAt?: ELIB_FootprintWizardFirstPinPosition;
```

### height1

# ILIB\_FootprintWizardDipParams.height1 property

引脚悬空高度（3D 模型参数），当前版本不生效

## Signature

```typescript
height1?: number;
```

### height2

# ILIB\_FootprintWizardDipParams.height2 property

底部高度（3D 模型参数），当前版本不生效

## Signature

```typescript
height2?: number;
```

### leadspan

# ILIB\_FootprintWizardDipParams.leadSpan property

引脚跨距

## Signature

```typescript
leadSpan?: number;
```

### padshape

# ILIB\_FootprintWizardDipParams.padShape property

焊盘形状

## Signature

```typescript
padShape?: ELIB_FootprintWizardPadShape;
```

### pindiameter

# ILIB\_FootprintWizardDipParams.pinDiameter property

引脚直径

## Signature

```typescript
pinDiameter?: TLIB_FootprintWizardDimension;
```

### pinpitch

# ILIB\_FootprintWizardDipParams.pinPitch property

引脚间距

## Signature

```typescript
pinPitch?: number;
```

### pins

# ILIB\_FootprintWizardDipParams.pins property

引脚总数，向导界面要求为偶数

## Signature

```typescript
pins?: number;
```

### pinthickness

# ILIB\_FootprintWizardDipParams.pinThickness property

引脚厚度（3D 模型参数），当前版本不生效

## Signature

```typescript
pinThickness?: number;
```

### type

# ILIB\_FootprintWizardDipParams.type property

封装向导类型

## Signature

```typescript
type: ELIB_FootprintWizardType.DIP;
```
