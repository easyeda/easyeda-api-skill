# ELIB\_SymbolWizardPinNumberDirection enum

符号向导的引脚编号方向

## Signature

```typescript
enum ELIB_SymbolWizardPinNumberDirection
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

COUNTER\_CLOCKWISE

</td><td>

`'counterClockwise'`

</td><td>

逆时针环绕编号：左列 1..N 顺序，右列接着 N+1..2N 反向给序，编号沿封装外圈转一圈

</td></tr>
<tr><td>

ROW\_BY\_ROW

</td><td>

`'rowByRow'`

</td><td>

从左到右、从上到下逐行编号：左列奇数 1,3,5…、右列偶数 2,4,6… 交错

</td></tr>
</tbody></table>

## Remarks

只对 `DIP` 生效，其它向导类型忽略该参数