# ILIB\_FootprintWizardCommonParams interface

封装向导的公共参数

## Signature

```typescript
interface ILIB_FootprintWizardCommonParams
```

## Remarks

所有尺寸的单位为毫米；未传入的字段使用该封装向导类型的默认值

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

[footprintName?](./ILIB_FootprintWizardCommonParams.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 封装名称，传入后写入封装的 `Footprint` 属性，缺省不修改该属性

</td></tr>
<tr><td>

[footprintOrigin?](./ILIB_FootprintWizardCommonParams.md)

</td><td>

</td><td>

[ELIB\_FootprintWizardOrigin](../enums/ELIB_FootprintWizardOrigin.md)

</td><td>

_(Optional)_ 封装原点位置，缺省为 `ELIB_FootprintWizardOrigin.PADS_CENTER`

</td></tr>
<tr><td>

[generate3D?](./ILIB_FootprintWizardCommonParams.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否在生成封装后生成 3D 模型并关联到封装属性，缺省为 `false`

</td></tr>
<tr><td>

[height?](./ILIB_FootprintWizardCommonParams.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 器件高度

</td></tr>
</tbody></table>

---

## Property Details

### footprintname

# ILIB\_FootprintWizardCommonParams.footprintName property

封装名称，传入后写入封装的 `Footprint` 属性，缺省不修改该属性

## Signature

```typescript
footprintName?: string;
```

### footprintorigin

# ILIB\_FootprintWizardCommonParams.footprintOrigin property

封装原点位置，缺省为 `ELIB_FootprintWizardOrigin.PADS_CENTER`

## Signature

```typescript
footprintOrigin?: ELIB_FootprintWizardOrigin;
```

### generate3d

# ILIB\_FootprintWizardCommonParams.generate3D property

是否在生成封装后生成 3D 模型并关联到封装属性，缺省为 `false`

## Signature

```typescript
generate3D?: boolean;
```

## Remarks

\*\*预留字段，当前版本仅透传、不会生成 3D 模型\*\*（3D 模型创建需指定归属库与分类，尚待评估）； 传 `true` 不会让任何 3D 模型参数生效

### height

# ILIB\_FootprintWizardCommonParams.height property

器件高度

## Signature

```typescript
height?: number;
```

## Remarks

3D 模型的体高；同时参与 `Chip` 封装焊盘锡膏填充量的计算，与 `generate3D` 无关
