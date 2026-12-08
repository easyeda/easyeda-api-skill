# IPNL\_PrimitiveCommonParameters interface

面板图元公共参数（所有图元共用的最小集）

## Signature

```typescript
interface IPNL_PrimitiveCommonParameters
```

## Remarks

图片等无描边 / 填充属性的图元仅继承本接口；rotation 逆时针为正， 旋转中心随图元约定：矩形绕参考点、椭圆绕椭圆心、其余绕包围盒中心； 参考点 = 属性面板当前全局九宫格设置（会话级，非图元属性）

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

[layer?](./IPNL_PrimitiveCommonParameters.md)

</td><td>

</td><td>

[EPNL\_LayerId](../enums/EPNL_LayerId.md)

</td><td>

_(Optional)_ 目标图层，不传落在当前绘制层

</td></tr>
<tr><td>

[primitiveLock?](./IPNL_PrimitiveCommonParameters.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否锁定，不传为不锁定

</td></tr>
<tr><td>

[rotation?](./IPNL_PrimitiveCommonParameters.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 旋转角度（度，逆时针为正），不传为 0

</td></tr>
</tbody></table>

---

## Property Details

### layer

# IPNL\_PrimitiveCommonParameters.layer property

目标图层，不传落在当前绘制层

## Signature

```typescript
layer?: EPNL_LayerId;
```

### primitivelock

# IPNL\_PrimitiveCommonParameters.primitiveLock property

是否锁定，不传为不锁定

## Signature

```typescript
primitiveLock?: boolean;
```

### rotation

# IPNL\_PrimitiveCommonParameters.rotation property

旋转角度（度，逆时针为正），不传为 0

## Signature

```typescript
rotation?: number;
```
