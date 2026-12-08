# PCB\_SourcePrimitiveComponent class

PCB &amp; 封装 / 源数据器件类

## Signature

```typescript
class PCB_SourcePrimitiveComponent
```

## Remarks

直接操作工程源数据的器件接口，按数据标识寻址，不依赖当前打开的 PCB 编辑器；入参仅保留业务必要属性

本类接口是强制异步落盘的：调用返回并不表示数据已落盘生效， 紧接着调用其它接口（尤其是读取类）可能拿到尚未更新的数据