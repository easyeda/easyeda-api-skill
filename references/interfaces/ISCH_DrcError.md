# ISCH\_DrcError interface

DRC 错误条目

## Signature

```typescript
interface ISCH_DrcError
```

## Remarks

`rule` 为原理图设计规则 key，常见取值如下：

- `ATTRMATCHCODE`<!-- -->：器件标准化检查，元件属性与供应商编号不匹配（`warn` 级别，默认启用）；`primitives` 为涉及的器件，处理方式是对相应器件执行「器件标准化」 - `CHECKFLOATPIN`<!-- -->：元件存在悬空引脚 - `IRRREFDES` / `AUTOREFDES` / `REPEATREFDES`<!-- -->：位号格式非法、未分配位号、位号重复 - `<引脚类型>-<引脚类型>`<!-- -->（如 `IN-IN`<!-- -->、`OUT-OUT`<!-- -->）：引脚连接方向冲突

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

[net?](./ISCH_DrcError.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 涉及网络（若有）

</td></tr>
<tr><td>

[primitives](./ISCH_DrcError.md)

</td><td>

</td><td>

Array&lt;[ISCH\_DrcErrorPrimitive](./ISCH_DrcErrorPrimitive.md)<!-- -->&gt;

</td><td>

涉及的图元

</td></tr>
<tr><td>

[rule](./ISCH_DrcError.md)

</td><td>

</td><td>

string

</td><td>

触发规则 key，如 `IN-IN`<!-- -->、`OUT-OUT`

</td></tr>
<tr><td>

[type](./ISCH_DrcError.md)

</td><td>

</td><td>

'fatalError' \| 'error' \| 'warn'

</td><td>

错误级别

</td></tr>
</tbody></table>

---

## Property Details

### net

# ISCH\_DrcError.net property

涉及网络（若有）

## Signature

```typescript
net?: string;
```

### primitives

# ISCH\_DrcError.primitives property

涉及的图元

## Signature

```typescript
primitives: Array<ISCH_DrcErrorPrimitive>;
```

### rule

# ISCH\_DrcError.rule property

触发规则 key，如 `IN-IN`<!-- -->、`OUT-OUT`

## Signature

```typescript
rule: string;
```

### type

# ISCH\_DrcError.type property

错误级别

## Signature

```typescript
type: 'fatalError' | 'error' | 'warn';
```
