# TLIB\_FootprintWizardParams type

封装向导参数

## Signature

```typescript
type TLIB_FootprintWizardParams
	= | ILIB_FootprintWizardAxialParams
		| ILIB_FootprintWizardBgaParams
		| ILIB_FootprintWizardChipParams
		| ILIB_FootprintWizardChipArrayParams
		| ILIB_FootprintWizardRadialParams
		| ILIB_FootprintWizardDfn4Params
		| ILIB_FootprintWizardDipParams
		| ILIB_FootprintWizardECapParams
		| ILIB_FootprintWizardHeaderHParams
		| ILIB_FootprintWizardHeaderVParams
		| ILIB_FootprintWizardQfnParams
		| ILIB_FootprintWizardQfpParams
		| ILIB_FootprintWizardSodParams
		| ILIB_FootprintWizardSoicSopParams
		| ILIB_FootprintWizardSot23Params
		| ILIB_FootprintWizardSot223Params
		| ILIB_FootprintWizardToDpakParams;
```
## References

[ILIB\_FootprintWizardAxialParams](../interfaces/ILIB_FootprintWizardAxialParams.md)<!-- -->, [ILIB\_FootprintWizardBgaParams](../interfaces/ILIB_FootprintWizardBgaParams.md)<!-- -->, [ILIB\_FootprintWizardChipParams](../interfaces/ILIB_FootprintWizardChipParams.md)<!-- -->, [ILIB\_FootprintWizardChipArrayParams](../interfaces/ILIB_FootprintWizardChipArrayParams.md)<!-- -->, [ILIB\_FootprintWizardRadialParams](../interfaces/ILIB_FootprintWizardRadialParams.md)<!-- -->, [ILIB\_FootprintWizardDfn4Params](../interfaces/ILIB_FootprintWizardDfn4Params.md)<!-- -->, [ILIB\_FootprintWizardDipParams](../interfaces/ILIB_FootprintWizardDipParams.md)<!-- -->, [ILIB\_FootprintWizardECapParams](../interfaces/ILIB_FootprintWizardECapParams.md)<!-- -->, [ILIB\_FootprintWizardHeaderHParams](../interfaces/ILIB_FootprintWizardHeaderHParams.md)<!-- -->, [ILIB\_FootprintWizardHeaderVParams](../interfaces/ILIB_FootprintWizardHeaderVParams.md)<!-- -->, [ILIB\_FootprintWizardQfnParams](../interfaces/ILIB_FootprintWizardQfnParams.md)<!-- -->, [ILIB\_FootprintWizardQfpParams](../interfaces/ILIB_FootprintWizardQfpParams.md)<!-- -->, [ILIB\_FootprintWizardSodParams](../interfaces/ILIB_FootprintWizardSodParams.md)<!-- -->, [ILIB\_FootprintWizardSoicSopParams](../interfaces/ILIB_FootprintWizardSoicSopParams.md)<!-- -->, [ILIB\_FootprintWizardSot23Params](../interfaces/ILIB_FootprintWizardSot23Params.md)<!-- -->, [ILIB\_FootprintWizardSot223Params](../interfaces/ILIB_FootprintWizardSot223Params.md)<!-- -->, [ILIB\_FootprintWizardToDpakParams](../interfaces/ILIB_FootprintWizardToDpakParams.md)

## Remarks

按 `type` 传入对应封装向导类型的字段，不同封装向导类型支持的字段不同；所有尺寸的单位为毫米，未传入的字段使用该封装向导类型的默认值