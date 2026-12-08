# ISCH\_PrimitivePinModifyOptions interface

引脚图元修改参数

## Signature

```typescript
interface ISCH_PrimitivePinModifyOptions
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

[noConnected?](./ISCH_PrimitivePinModifyOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否存在非连接标识

</td></tr>
<tr><td>

[otherProperty?](./ISCH_PrimitivePinModifyOptions.md)

</td><td>

</td><td>

Record&lt;string, string \| number \| boolean&gt;

</td><td>

_(Optional)_ 其它参数，键为属性名、值为属性值

</td></tr>
<tr><td>

[pinColor?](./ISCH_PrimitivePinModifyOptions.md)

</td><td>

</td><td>

string \| null

</td><td>

_(Optional)_ 引脚颜色，`null` 表示默认

</td></tr>
<tr><td>

[pinLength?](./ISCH_PrimitivePinModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 引脚长度（画布单位 10mil）

</td></tr>
<tr><td>

[pinName?](./ISCH_PrimitivePinModifyOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 引脚名称

</td></tr>
<tr><td>

[pinNumber?](./ISCH_PrimitivePinModifyOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 引脚编号

</td></tr>
<tr><td>

[pinShape?](./ISCH_PrimitivePinModifyOptions.md)

</td><td>

</td><td>

[ESCH\_PrimitivePinShape](../enums/ESCH_PrimitivePinShape.md)

</td><td>

_(Optional)_ 引脚形状

</td></tr>
<tr><td>

[pinType?](./ISCH_PrimitivePinModifyOptions.md)

</td><td>

</td><td>

[ESCH\_PrimitivePinType](../enums/ESCH_PrimitivePinType.md)

</td><td>

_(Optional)_ 引脚类型

</td></tr>
<tr><td>

[rotation?](./ISCH_PrimitivePinModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 旋转角度，可选 `0` `90` `180` `270`

</td></tr>
<tr><td>

[x?](./ISCH_PrimitivePinModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 坐标 X（画布单位 10mil）

</td></tr>
<tr><td>

[y?](./ISCH_PrimitivePinModifyOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 坐标 Y（画布单位 10mil）

</td></tr>
</tbody></table>

---

## Property Details

### noconnected

# ISCH\_PrimitivePinModifyOptions.noConnected property

是否存在非连接标识

## Signature

```typescript
noConnected?: boolean;
```

### otherproperty

# ISCH\_PrimitivePinModifyOptions.otherProperty property

其它参数，键为属性名、值为属性值

## Signature

```typescript
otherProperty?: Record<string, string | number | boolean>;
```

### pincolor

# ISCH\_PrimitivePinModifyOptions.pinColor property

引脚颜色，`null` 表示默认

## Signature

```typescript
pinColor?: string | null;
```

### pinlength

# ISCH\_PrimitivePinModifyOptions.pinLength property

引脚长度（画布单位 10mil）

## Signature

```typescript
pinLength?: number;
```

### pinname

# ISCH\_PrimitivePinModifyOptions.pinName property

引脚名称

## Signature

```typescript
pinName?: string;
```

### pinnumber

# ISCH\_PrimitivePinModifyOptions.pinNumber property

引脚编号

## Signature

```typescript
pinNumber?: string;
```

### pinshape

# ISCH\_PrimitivePinModifyOptions.pinShape property

引脚形状

## Signature

```typescript
pinShape?: ESCH_PrimitivePinShape;
```

### pintype

# ISCH\_PrimitivePinModifyOptions.pinType property

引脚类型

## Signature

```typescript
pinType?: ESCH_PrimitivePinType;
```

### rotation

# ISCH\_PrimitivePinModifyOptions.rotation property

旋转角度，可选 `0` `90` `180` `270`

## Signature

```typescript
rotation?: number;
```

### x

# ISCH\_PrimitivePinModifyOptions.x property

坐标 X（画布单位 10mil）

## Signature

```typescript
x?: number;
```

### y

# ISCH\_PrimitivePinModifyOptions.y property

坐标 Y（画布单位 10mil）

## Signature

```typescript
y?: number;
```
