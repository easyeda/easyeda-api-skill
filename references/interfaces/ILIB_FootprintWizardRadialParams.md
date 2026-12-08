# ILIB\_FootprintWizardRadialParams interface

径向引线封装的向导参数

## Signature

```typescript
interface ILIB_FootprintWizardRadialParams extends ILIB_FootprintWizardCommonParams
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

[bodyDiameter?](./ILIB_FootprintWizardRadialParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 本体直径

</td></tr>
<tr><td>

[componentType?](./ILIB_FootprintWizardRadialParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardComponentType](../enums/ELIB_FootprintWizardComponentType.md)

</td><td>

_(Optional)_ 器件类型

</td></tr>
<tr><td>

[entityColour?](./ILIB_FootprintWizardRadialParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardEntityColour](../enums/ELIB_FootprintWizardEntityColour.md)

</td><td>

_(Optional)_ 3D 模型本体颜色，当前版本不生效

</td></tr>
<tr><td>

[padExpansion?](./ILIB_FootprintWizardRadialParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 焊盘扩展

</td></tr>
<tr><td>

[padShape?](./ILIB_FootprintWizardRadialParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardPadShape](../enums/ELIB_FootprintWizardPadShape.md)

</td><td>

_(Optional)_ 焊盘形状

</td></tr>
<tr><td>

[pinDiameter?](./ILIB_FootprintWizardRadialParams.md)

</td><td>

</td><td>

[TLIB\_FootprintWizardDimension](../types/TLIB_FootprintWizardDimension.md)

</td><td>

_(Optional)_ 引脚直径

</td></tr>
<tr><td>

[pinPitch?](./ILIB_FootprintWizardRadialParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚间距

</td></tr>
<tr><td>

[type](./ILIB_FootprintWizardRadialParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardType.RADIAL](../enums/ELIB_FootprintWizardType.md)

</td><td>

封装向导类型

</td></tr>
</tbody></table>

---

## Property Details

### bodydiameter

# ILIB\_FootprintWizardRadialParams.bodyDiameter property

本体直径

## Signature

```typescript
bodyDiameter?: number;
```

### componenttype

# ILIB\_FootprintWizardRadialParams.componentType property

器件类型

## Signature

```typescript
componentType?: ELIB_FootprintWizardComponentType;
```

### entitycolour

# ILIB\_FootprintWizardRadialParams.entityColour property

3D 模型本体颜色，当前版本不生效

## Signature

```typescript
entityColour?: ELIB_FootprintWizardEntityColour;
```

### padexpansion

# ILIB\_FootprintWizardRadialParams.padExpansion property

焊盘扩展

## Signature

```typescript
padExpansion?: number;
```

### padshape

# ILIB\_FootprintWizardRadialParams.padShape property

焊盘形状

## Signature

```typescript
padShape?: ELIB_FootprintWizardPadShape;
```

### pindiameter

# ILIB\_FootprintWizardRadialParams.pinDiameter property

引脚直径

## Signature

```typescript
pinDiameter?: TLIB_FootprintWizardDimension;
```

### pinpitch

# ILIB\_FootprintWizardRadialParams.pinPitch property

引脚间距

## Signature

```typescript
pinPitch?: number;
```

### type

# ILIB\_FootprintWizardRadialParams.type property

封装向导类型

## Signature

```typescript
type: ELIB_FootprintWizardType.RADIAL;
```
