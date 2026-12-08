# ISCH\_PrimitiveBusModifyOptions interface

总线图元修改参数

## Signature

```typescript
interface ISCH_PrimitiveBusModifyOptions
```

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

[busName?](./ISCH_PrimitiveBusModifyOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 总线名称，需为合法的总线切片格式，如 `DATA[0..7]`

</td></tr>
<tr><td>

[color?](./ISCH_PrimitiveBusModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 总线颜色，`null` 表示默认

</td></tr>
<tr><td>

[line?](./ISCH_PrimitiveBusModifyOptions.md)

</td><td>

</td><td>

Array&lt;number&gt; \| Array&lt;Array&lt;number&gt;&gt;

</td><td>

_(Optional)_ 多段线坐标组（画布单位 10mil），每段由连续的一组 `[x1, y1, x2, y2, x3, y3]` 描述，各段之间必须相连

</td></tr>
<tr><td>

[lineType?](./ISCH_PrimitiveBusModifyOptions.md)

</td><td>

</td><td>

[ESCH\_PrimitiveLineType](../enums/ESCH_PrimitiveLineType.md) \| null

</td><td>

_(Optional)_ 线型，`null` 表示默认

</td></tr>
<tr><td>

[lineWidth?](./ISCH_PrimitiveBusModifyOptions.md)

</td><td>

</td><td>

number \| null

</td><td>

_(Optional)_ 线宽，范围 `1-10`<!-- -->，`null` 表示默认

</td></tr>
</tbody></table>

---

## Property Details

### busname

# ISCH\_PrimitiveBusModifyOptions.busName property

总线名称，需为合法的总线切片格式，如 `DATA[0..7]`

## Signature

```typescript
busName?: string;
```

### color

# ISCH\_PrimitiveBusModifyOptions.color property

总线颜色，`null` 表示默认

## Signature

```typescript
color?: string | null;
```

### line

# ISCH\_PrimitiveBusModifyOptions.line property

多段线坐标组（画布单位 10mil），每段由连续的一组 `[x1, y1, x2, y2, x3, y3]` 描述，各段之间必须相连

## Signature

```typescript
line?: Array<number> | Array<Array<number>>;
```

### linetype

# ISCH\_PrimitiveBusModifyOptions.lineType property

线型，`null` 表示默认

## Signature

```typescript
lineType?: ESCH_PrimitiveLineType | null;
```

### linewidth

# ISCH\_PrimitiveBusModifyOptions.lineWidth property

线宽，范围 `1-10`<!-- -->，`null` 表示默认

## Signature

```typescript
lineWidth?: number | null;
```
