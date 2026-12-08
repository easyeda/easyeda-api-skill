# ELIB\_FootprintWizardPadShape enum

封装向导的焊盘形状

## Signature

```typescript
enum ELIB_FootprintWizardPadShape
```

## Enumeration Members

<table><thead><tr><th>

Member

</th><th>

Value

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

OVAL

</td><td>

`'OVAL'`

</td><td>

长圆形

</td></tr>
<tr><td>

RECTANGLE

</td><td>

`'RECT'`

</td><td>

矩形

</td></tr>
<tr><td>

ROUND

</td><td>

`'ELLIPSE'`

</td><td>

圆形

</td></tr>
</tbody></table>

## Remarks

支持的取值随封装向导类型而定：`Axial`<!-- -->、`Radial`<!-- -->、`DIP` 与 `Header-H`<!-- -->、`Header-V` 支持圆形与矩形；`QFN`<!-- -->、`QFP`<!-- -->、`SOD`<!-- -->、`SOIC_SOP` 支持矩形与长圆形