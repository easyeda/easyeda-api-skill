# ISCH\_SourcePrimitivePolygonAddOptions interface

多边形创建选项

## Signature

```typescript
interface ISCH_SourcePrimitivePolygonAddOptions extends ISCH_SourceIdentity
```
**Extends:** [ISCH\_SourceIdentity](./ISCH_SourceIdentity.md)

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

[points](./ISCH_SourcePrimitivePolygonAddOptions.md)

</td><td>

</td><td>

Array&lt;Array&lt;number&gt;&gt;

</td><td>

多边形顶点坐标组

</td></tr>
</tbody></table>

---

## Property Details

### points

# ISCH\_SourcePrimitivePolygonAddOptions.points property

多边形顶点坐标组

## Signature

```typescript
points: Array<Array<number>>;
```

## Remarks

严格为 `[[x, y], ...]`<!-- -->，两个分量均须为\*\*有限数字\*\*，且至少 3 个顶点

顶点须为坐标对，\*\*不能写 `Z`<!-- -->\*\*：`Z` 会使内核收到非数值顶点，并在后续读取接口中以内部错误暴露 需要闭合时省略末点即可，本接口会自动补上首点（等价于 `Z`<!-- -->）；矩形形状也可改用 [add](../classes/SCH_SourcePrimitiveRectangle.md) 的 `R` 模式

顶点非法时返回 `PARAM_INVALID` 失败信封（`message` 带下标定位），不会产生任何源数据改动
