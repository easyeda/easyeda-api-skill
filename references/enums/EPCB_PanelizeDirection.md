# EPCB\_PanelizeDirection enum

拼板分板方向

## Signature

```typescript
enum EPCB_PanelizeDirection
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

HORIZONTAL

</td><td>

`'horizontal'`

</td><td>

水平：上下板之间（水平分板线）使用邮票孔连接，左右板之间使用 V 割

</td></tr>
<tr><td>

VERTICAL

</td><td>

`'vertical'`

</td><td>

垂直：左右板之间（垂直分板线）使用邮票孔连接，上下板之间使用 V 割

</td></tr>
</tbody></table>

## Remarks

仅拼板连接类型为 V 割 + 邮票孔时，用于指定邮票孔所在的方向