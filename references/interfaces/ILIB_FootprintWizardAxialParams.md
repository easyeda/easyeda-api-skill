# ILIB\_FootprintWizardAxialParams interface

轴向引线封装的向导参数

## Signature

```typescript
interface ILIB_FootprintWizardAxialParams extends ILIB_FootprintWizardCommonParams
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

[bodyLength?](./ILIB_FootprintWizardAxialParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 本体长度

</td></tr>
<tr><td>

[bodyWidth?](./ILIB_FootprintWizardAxialParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 本体宽度

</td></tr>
<tr><td>

[componentType?](./ILIB_FootprintWizardAxialParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardComponentType](../enums/ELIB_FootprintWizardComponentType.md)

</td><td>

_(Optional)_ 器件类型

</td></tr>
<tr><td>

[padShape?](./ILIB_FootprintWizardAxialParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardPadShape](../enums/ELIB_FootprintWizardPadShape.md)

</td><td>

_(Optional)_ 焊盘形状

</td></tr>
<tr><td>

[pinDiameter?](./ILIB_FootprintWizardAxialParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 引脚直径

</td></tr>
<tr><td>

[pinPitch?](./ILIB_FootprintWizardAxialParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚间距

</td></tr>
<tr><td>

[type](./ILIB_FootprintWizardAxialParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardType.AXIAL](../enums/ELIB_FootprintWizardType.md)

</td><td>

封装向导类型

</td></tr>
</tbody></table>

---

## Property Details

### bodylength

# ILIB\_FootprintWizardAxialParams.bodyLength property

本体长度

## Signature

```typescript
bodyLength?: TLIB_FootprintWizardDimension;
```

### bodywidth

# ILIB\_FootprintWizardAxialParams.bodyWidth property

本体宽度

## Signature

```typescript
bodyWidth?: TLIB_FootprintWizardDimension;
```

### componenttype

# ILIB\_FootprintWizardAxialParams.componentType property

器件类型

## Signature

```typescript
componentType?: ELIB_FootprintWizardComponentType;
```

### padshape

# ILIB\_FootprintWizardAxialParams.padShape property

焊盘形状

## Signature

```typescript
padShape?: ELIB_FootprintWizardPadShape;
```

### pindiameter

# ILIB\_FootprintWizardAxialParams.pinDiameter property

引脚直径

## Signature

```typescript
pinDiameter?: TLIB_FootprintWizardDimension;
```

### pinpitch

# ILIB\_FootprintWizardAxialParams.pinPitch property

引脚间距

## Signature

```typescript
pinPitch?: number;
```

### type

# ILIB\_FootprintWizardAxialParams.type property

封装向导类型

## Signature

```typescript
type: ELIB_FootprintWizardType.AXIAL;
```
