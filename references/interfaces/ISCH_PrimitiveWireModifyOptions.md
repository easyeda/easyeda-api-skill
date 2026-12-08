# ISCH\_PrimitiveWireModifyOptions interface

导线图元修改参数

## Signature

```typescript
interface ISCH_PrimitiveWireModifyOptions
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

[color?](./ISCH_PrimitiveWireModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 导线颜色，`null` 表示默认

</td></tr>
<tr><td>

[line?](./ISCH_PrimitiveWireModifyOptions.md)

</td><td>

</td><td>

Array&lt;number&gt; \| Array&lt;Array&lt;number&gt;&gt;

</td><td>

_(Optional)_ 多段线坐标组（画布单位 10mil），每段由连续的一组 `[x1, y1, x2, y2, x3, y3]` 描述，各段必须首尾相连且各自水平或垂直

</td></tr>
<tr><td>

[lineType?](./ISCH_PrimitiveWireModifyOptions.md)

</td><td>

</td><td>

[ESCH\_PrimitiveLineType](../enums/ESCH_PrimitiveLineType.md) \| null

</td><td>

_(Optional)_ 线型，`null` 表示默认

</td></tr>
<tr><td>

[lineWidth?](./ISCH_PrimitiveWireModifyOptions.md)

</td><td>

</td><td>

number \| null

</td><td>

_(Optional)_ 线宽，范围 `1-10`<!-- -->，`null` 表示默认

</td></tr>
<tr><td>

[net?](./ISCH_PrimitiveWireModifyOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 网络名称（自由字符串，未指定时按落点自动推断）

</td></tr>
</tbody></table>

---

## Property Details

### color

# ISCH\_PrimitiveWireModifyOptions.color property

导线颜色，`null` 表示默认

## Signature

```typescript
color?: string | null;
```

### line

# ISCH\_PrimitiveWireModifyOptions.line property

多段线坐标组（画布单位 10mil），每段由连续的一组 `[x1, y1, x2, y2, x3, y3]` 描述，各段必须首尾相连且各自水平或垂直

## Signature

```typescript
line?: Array<number> | Array<Array<number>>;
```

### linetype

# ISCH\_PrimitiveWireModifyOptions.lineType property

线型，`null` 表示默认

## Signature

```typescript
lineType?: ESCH_PrimitiveLineType | null;
```

### linewidth

# ISCH\_PrimitiveWireModifyOptions.lineWidth property

线宽，范围 `1-10`<!-- -->，`null` 表示默认

## Signature

```typescript
lineWidth?: number | null;
```

### net

# ISCH\_PrimitiveWireModifyOptions.net property

网络名称（自由字符串，未指定时按落点自动推断）

## Signature

```typescript
net?: string;
```
