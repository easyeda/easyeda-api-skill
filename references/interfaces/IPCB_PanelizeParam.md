# IPCB\_PanelizeParam interface

拼板参数

## Signature

```typescript
interface IPCB_PanelizeParam
```

## Remarks

所有字段均可选，未传入的字段使用默认值；长度类字段的单位为 `mil`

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

[borderAtLeftRight?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否添加左右工艺边，默认为 `false`

</td></tr>
<tr><td>

[borderAtTopBottom?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否添加上下工艺边，默认为 `true`

</td></tr>
<tr><td>

[borderHeight?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 工艺边高度，默认为 `236.22mil`<!-- -->（`6mm`<!-- -->）

</td></tr>
<tr><td>

[borderRadius?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 工艺边圆角半径，默认为 `39.37mil`<!-- -->（`1mm`<!-- -->）

</td></tr>
<tr><td>

[centerPercentCol?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

Array&lt;number&gt;

</td><td>

_(Optional)_ 垂直分板线上各邮票孔组的位置：占单个板子高度的百分比，自上向下排列；未传入时自动均分

</td></tr>
<tr><td>

[centerPercentRow?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

Array&lt;number&gt;

</td><td>

_(Optional)_ 水平分板线上各邮票孔组的位置：占单个板子宽度的百分比，自左向右排列；未传入时自动均分

</td></tr>
<tr><td>

[column?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 列数：画布横向（X 方向）的板子数量，默认为 `1`

</td></tr>
<tr><td>

[columnSpacing?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 列间距：X 方向相邻板子的间距，默认为 `0`

</td></tr>
<tr><td>

[connectType?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

[EPCB\_PanelizeConnectType](../enums/EPCB_PanelizeConnectType.md)

</td><td>

_(Optional)_ 拼板连接类型：V 割、邮票孔或 V 割 + 邮票孔，默认为 V 割

</td></tr>
<tr><td>

[createMark?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否创建 Mark 点，默认为 `true`

</td></tr>
<tr><td>

[createPositionHole?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否创建定位孔，默认为 `true`

</td></tr>
<tr><td>

[customHeight?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 自定义拼板高度，仅 `useCustomSize` 为 `true` 时生效，默认为 `393.7mil`<!-- -->（`100mm`<!-- -->）

</td></tr>
<tr><td>

[customWidth?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 自定义拼板宽度，仅 `useCustomSize` 为 `true` 时生效，默认为 `393.7mil`<!-- -->（`100mm`<!-- -->）

</td></tr>
<tr><td>

[evenColRotation?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 偶数列的旋转角度，默认为 `0`

</td></tr>
<tr><td>

[evenRowRotation?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 偶数行的旋转角度，默认为 `0`

</td></tr>
<tr><td>

[flipOrigin?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 原始拼板是否旋转 180 度后拼板，默认为 `false`

</td></tr>
<tr><td>

[flipX?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ X 方向倒扣：板子在 X 方向旋转 180 度后拼板，默认为 `false`

</td></tr>
<tr><td>

[flipY?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ Y 方向倒扣：板子在 Y 方向旋转 180 度后拼板，默认为 `false`

</td></tr>
<tr><td>

[markDiameter?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ Mark 点直径，默认为 `39.37mil`<!-- -->（`1mm`<!-- -->）

</td></tr>
<tr><td>

[markExpansion?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ Mark 点的阻焊扩展，默认为 `19.69mil`<!-- -->（`0.5mm`<!-- -->）

</td></tr>
<tr><td>

[markPosition?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

Array&lt;Array&lt;number&gt;&gt;

</td><td>

_(Optional)_ Mark 点位置：四个 Mark 点的中心到拼板最外侧边框的距离，未传入时使用默认位置

</td></tr>
<tr><td>

[mirrorBoard?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 阴阳板：拼板时生成阴阳板，默认为 `false`

</td></tr>
<tr><td>

[mirrorEvenCol?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 偶数列是否翻面，默认为 `false`

</td></tr>
<tr><td>

[mirrorEvenRow?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 偶数行是否翻面，默认为 `false`

</td></tr>
<tr><td>

[onlyOutline?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 只拼边框：仅拼板框线条，不复制板框内的器件等图元，默认为 `true`

</td></tr>
<tr><td>

[positionHoleDiameter?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 定位孔直径，默认为 `78.74mil`<!-- -->（`2mm`<!-- -->）

</td></tr>
<tr><td>

[positionHolePosition?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

Array&lt;Array&lt;number&gt;&gt;

</td><td>

_(Optional)_ 定位孔位置：四个定位孔的中心到拼板最外侧边框的距离，未传入时使用默认位置

</td></tr>
<tr><td>

[row?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 行数：画布纵向（Y 方向）的板子数量，默认为 `1`

</td></tr>
<tr><td>

[rowSpacing?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 行间距：Y 方向相邻板子的间距，默认为 `0`

</td></tr>
<tr><td>

[showVCutIndicator?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否显示 V 割标识线，默认为 `true`<!-- -->；拼板连接类型为邮票孔时不生效

</td></tr>
<tr><td>

[stampHoleDiameter?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 邮票孔直径，默认为 `21.65mil`<!-- -->（`0.55mm`<!-- -->）

</td></tr>
<tr><td>

[stampHoleDirection?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

[EPCB\_PanelizeDirection](../enums/EPCB_PanelizeDirection.md)

</td><td>

_(Optional)_ 邮票孔方向：仅拼板连接类型为 V 割 + 邮票孔时生效，默认为水平方向

</td></tr>
<tr><td>

[stampHolePerGroup?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 每组邮票孔的数量，默认为 `8`

</td></tr>
<tr><td>

[stampHoleSpacing?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 邮票孔间距：同一组内相邻邮票孔的中心距，默认为 `33.46mil`<!-- -->（`0.85mm`<!-- -->）

</td></tr>
<tr><td>

[stampPerColumn?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 每条垂直分板线上的邮票孔组数，默认为 `1`

</td></tr>
<tr><td>

[stampPerRow?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 每条水平分板线上的邮票孔组数，默认为 `1`

</td></tr>
<tr><td>

[useCustomSize?](./IPCB_PanelizeParam.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否自定义拼板尺寸，默认为 `false`<!-- -->；为 `true` 时使用 `customWidth` 与 `customHeight`

</td></tr>
</tbody></table>

---

## Property Details

### borderatleftright

# IPCB\_PanelizeParam.borderAtLeftRight property

是否添加左右工艺边，默认为 `false`

## Signature

```typescript
borderAtLeftRight?: boolean;
```

### borderattopbottom

# IPCB\_PanelizeParam.borderAtTopBottom property

是否添加上下工艺边，默认为 `true`

## Signature

```typescript
borderAtTopBottom?: boolean;
```

### borderheight

# IPCB\_PanelizeParam.borderHeight property

工艺边高度，默认为 `236.22mil`<!-- -->（`6mm`<!-- -->）

## Signature

```typescript
borderHeight?: number;
```

### borderradius

# IPCB\_PanelizeParam.borderRadius property

工艺边圆角半径，默认为 `39.37mil`<!-- -->（`1mm`<!-- -->）

## Signature

```typescript
borderRadius?: number;
```

### centerpercentcol

# IPCB\_PanelizeParam.centerPercentCol property

垂直分板线上各邮票孔组的位置：占单个板子高度的百分比，自上向下排列；未传入时自动均分

## Signature

```typescript
centerPercentCol?: Array<number>;
```

### centerpercentrow

# IPCB\_PanelizeParam.centerPercentRow property

水平分板线上各邮票孔组的位置：占单个板子宽度的百分比，自左向右排列；未传入时自动均分

## Signature

```typescript
centerPercentRow?: Array<number>;
```

### column

# IPCB\_PanelizeParam.column property

列数：画布横向（X 方向）的板子数量，默认为 `1`

## Signature

```typescript
column?: number;
```

### columnspacing

# IPCB\_PanelizeParam.columnSpacing property

列间距：X 方向相邻板子的间距，默认为 `0`

## Signature

```typescript
columnSpacing?: number;
```

### connecttype

# IPCB\_PanelizeParam.connectType property

拼板连接类型：V 割、邮票孔或 V 割 + 邮票孔，默认为 V 割

## Signature

```typescript
connectType?: EPCB_PanelizeConnectType;
```

### createmark

# IPCB\_PanelizeParam.createMark property

是否创建 Mark 点，默认为 `true`

## Signature

```typescript
createMark?: boolean;
```

### createpositionhole

# IPCB\_PanelizeParam.createPositionHole property

是否创建定位孔，默认为 `true`

## Signature

```typescript
createPositionHole?: boolean;
```

### customheight

# IPCB\_PanelizeParam.customHeight property

自定义拼板高度，仅 `useCustomSize` 为 `true` 时生效，默认为 `393.7mil`<!-- -->（`100mm`<!-- -->）

## Signature

```typescript
customHeight?: number;
```

### customwidth

# IPCB\_PanelizeParam.customWidth property

自定义拼板宽度，仅 `useCustomSize` 为 `true` 时生效，默认为 `393.7mil`<!-- -->（`100mm`<!-- -->）

## Signature

```typescript
customWidth?: number;
```

### evencolrotation

# IPCB\_PanelizeParam.evenColRotation property

偶数列的旋转角度，默认为 `0`

## Signature

```typescript
evenColRotation?: number;
```

### evenrowrotation

# IPCB\_PanelizeParam.evenRowRotation property

偶数行的旋转角度，默认为 `0`

## Signature

```typescript
evenRowRotation?: number;
```

### fliporigin

# IPCB\_PanelizeParam.flipOrigin property

原始拼板是否旋转 180 度后拼板，默认为 `false`

## Signature

```typescript
flipOrigin?: boolean;
```

### flipx

# IPCB\_PanelizeParam.flipX property

X 方向倒扣：板子在 X 方向旋转 180 度后拼板，默认为 `false`

## Signature

```typescript
flipX?: boolean;
```

### flipy

# IPCB\_PanelizeParam.flipY property

Y 方向倒扣：板子在 Y 方向旋转 180 度后拼板，默认为 `false`

## Signature

```typescript
flipY?: boolean;
```

### markdiameter

# IPCB\_PanelizeParam.markDiameter property

Mark 点直径，默认为 `39.37mil`<!-- -->（`1mm`<!-- -->）

## Signature

```typescript
markDiameter?: number;
```

### markexpansion

# IPCB\_PanelizeParam.markExpansion property

Mark 点的阻焊扩展，默认为 `19.69mil`<!-- -->（`0.5mm`<!-- -->）

## Signature

```typescript
markExpansion?: number;
```

### markposition

# IPCB\_PanelizeParam.markPosition property

Mark 点位置：四个 Mark 点的中心到拼板最外侧边框的距离，未传入时使用默认位置

## Signature

```typescript
markPosition?: Array<Array<number>>;
```

## Remarks

数组每项为 `[x, y]`<!-- -->，顺序为左上、右上、左下、右下

### mirrorboard

# IPCB\_PanelizeParam.mirrorBoard property

阴阳板：拼板时生成阴阳板，默认为 `false`

## Signature

```typescript
mirrorBoard?: boolean;
```

### mirrorevencol

# IPCB\_PanelizeParam.mirrorEvenCol property

偶数列是否翻面，默认为 `false`

## Signature

```typescript
mirrorEvenCol?: boolean;
```

### mirrorevenrow

# IPCB\_PanelizeParam.mirrorEvenRow property

偶数行是否翻面，默认为 `false`

## Signature

```typescript
mirrorEvenRow?: boolean;
```

### onlyoutline

# IPCB\_PanelizeParam.onlyOutline property

只拼边框：仅拼板框线条，不复制板框内的器件等图元，默认为 `true`

## Signature

```typescript
onlyOutline?: boolean;
```

### positionholediameter

# IPCB\_PanelizeParam.positionHoleDiameter property

定位孔直径，默认为 `78.74mil`<!-- -->（`2mm`<!-- -->）

## Signature

```typescript
positionHoleDiameter?: number;
```

### positionholeposition

# IPCB\_PanelizeParam.positionHolePosition property

定位孔位置：四个定位孔的中心到拼板最外侧边框的距离，未传入时使用默认位置

## Signature

```typescript
positionHolePosition?: Array<Array<number>>;
```

## Remarks

数组每项为 `[x, y]`<!-- -->，顺序为左上、右上、左下、右下

### row

# IPCB\_PanelizeParam.row property

行数：画布纵向（Y 方向）的板子数量，默认为 `1`

## Signature

```typescript
row?: number;
```

### rowspacing

# IPCB\_PanelizeParam.rowSpacing property

行间距：Y 方向相邻板子的间距，默认为 `0`

## Signature

```typescript
rowSpacing?: number;
```

### showvcutindicator

# IPCB\_PanelizeParam.showVCutIndicator property

是否显示 V 割标识线，默认为 `true`<!-- -->；拼板连接类型为邮票孔时不生效

## Signature

```typescript
showVCutIndicator?: boolean;
```

### stampholediameter

# IPCB\_PanelizeParam.stampHoleDiameter property

邮票孔直径，默认为 `21.65mil`<!-- -->（`0.55mm`<!-- -->）

## Signature

```typescript
stampHoleDiameter?: number;
```

### stampholedirection

# IPCB\_PanelizeParam.stampHoleDirection property

邮票孔方向：仅拼板连接类型为 V 割 + 邮票孔时生效，默认为水平方向

## Signature

```typescript
stampHoleDirection?: EPCB_PanelizeDirection;
```

### stampholepergroup

# IPCB\_PanelizeParam.stampHolePerGroup property

每组邮票孔的数量，默认为 `8`

## Signature

```typescript
stampHolePerGroup?: number;
```

### stampholespacing

# IPCB\_PanelizeParam.stampHoleSpacing property

邮票孔间距：同一组内相邻邮票孔的中心距，默认为 `33.46mil`<!-- -->（`0.85mm`<!-- -->）

## Signature

```typescript
stampHoleSpacing?: number;
```

### stamppercolumn

# IPCB\_PanelizeParam.stampPerColumn property

每条垂直分板线上的邮票孔组数，默认为 `1`

## Signature

```typescript
stampPerColumn?: number;
```

### stampperrow

# IPCB\_PanelizeParam.stampPerRow property

每条水平分板线上的邮票孔组数，默认为 `1`

## Signature

```typescript
stampPerRow?: number;
```

### usecustomsize

# IPCB\_PanelizeParam.useCustomSize property

是否自定义拼板尺寸，默认为 `false`<!-- -->；为 `true` 时使用 `customWidth` 与 `customHeight`

## Signature

```typescript
useCustomSize?: boolean;
```
