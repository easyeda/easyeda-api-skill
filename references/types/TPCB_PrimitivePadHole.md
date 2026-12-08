# TPCB\_PrimitivePadHole type

Pad drilling

## Signature

```typescript
type TPCB_PrimitivePadHole
	= | [EPCB_PrimitivePadHoleType.ROUND, number]
		| [EPCB_PrimitivePadHoleType.SQUARE, number]
		| [EPCB_PrimitivePadHoleType.SLOT, number, number]
		| [EPCB_PrimitivePadHoleType.ROUND_RECT, number, number, number];
```
## References

[EPCB\_PrimitivePadHoleType.ROUND](../enums/EPCB_PrimitivePadHoleType.md)<!-- -->, [EPCB\_PrimitivePadHoleType.SQUARE](../enums/EPCB_PrimitivePadHoleType.md)<!-- -->, [EPCB\_PrimitivePadHoleType.SLOT](../enums/EPCB_PrimitivePadHoleType.md)<!-- -->, [EPCB\_PrimitivePadHoleType.ROUND\_RECT](../enums/EPCB_PrimitivePadHoleType.md)

## Remarks

Pad drilling currently has the following two [types](../enums/EPCB_PrimitivePadHoleType.md)<!-- -->:

1. Circle

`[EPCB_PrimitivePadHoleType.ROUND, diameter]`

- `{number}` `diameter` - diameter

2. Slot

`[EPCB_PrimitivePadHoleType.SLOT, diameter, length]`

- `{number}` `length` - Length. The length cannot be smaller than the diameter; if it is, the length value follows the diameter

- `{number}` `diameter` - diameter

- `{number}` `length` - 槽长，单位 `mil`<!-- -->；长度不能小于槽宽，小于时按槽宽处理

③ 方孔

`[EPCB_PrimitivePadHoleType.SQUARE, diameter]`

- `{number}` `diameter` - 边长，单位 `mil`

④ 圆角矩形孔

`[EPCB_PrimitivePadHoleType.ROUND_RECT, width, length, cornerRadius]`

- `{number}` `width` - 宽，单位 `mil`

- `{number}` `length` - 长，单位 `mil`

- `{number}` `cornerRadius` - 圆角半径，单位 `mil`