# ILIB\_RegisterExtendLibraryFunctions interface

外部库注册的方法集合

## Signature

```typescript
interface ILIB_RegisterExtendLibraryFunctions
```

## Remarks

按资源类型提供外部库方法，未提供的资源类型不会注册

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

[cbb?](./ILIB_RegisterExtendLibraryFunctions.md)

</td><td>

</td><td>

[ILIB\_ExtendLibraryCbbFunctions](./ILIB_ExtendLibraryCbbFunctions.md)

</td><td>

_(Optional)_ 复用模块方法

</td></tr>
<tr><td>

[device?](./ILIB_RegisterExtendLibraryFunctions.md)

</td><td>

</td><td>

[ILIB\_ExtendLibraryDeviceFunctions](./ILIB_ExtendLibraryDeviceFunctions.md)

</td><td>

_(Optional)_ 器件方法

</td></tr>
<tr><td>

[footprint?](./ILIB_RegisterExtendLibraryFunctions.md)

</td><td>

</td><td>

[ILIB\_ExtendLibraryFootprintFunctions](./ILIB_ExtendLibraryFootprintFunctions.md)

</td><td>

_(Optional)_ 封装方法

</td></tr>
<tr><td>

[model3d?](./ILIB_RegisterExtendLibraryFunctions.md)

</td><td>

</td><td>

[ILIB\_ExtendLibrary3DModelFunctions](./ILIB_ExtendLibrary3DModelFunctions.md)

</td><td>

_(Optional)_ 3D 模型方法

</td></tr>
<tr><td>

[symbol?](./ILIB_RegisterExtendLibraryFunctions.md)

</td><td>

</td><td>

[ILIB\_ExtendLibrarySymbolFunctions](./ILIB_ExtendLibrarySymbolFunctions.md)

</td><td>

_(Optional)_ 符号方法

</td></tr>
</tbody></table>

---

## Method Details

### cbb

# ILIB\_RegisterExtendLibraryFunctions.cbb property

复用模块方法

## Signature

```typescript
cbb?: ILIB_ExtendLibraryCbbFunctions;
```

### device

# ILIB\_RegisterExtendLibraryFunctions.device property

器件方法

## Signature

```typescript
device?: ILIB_ExtendLibraryDeviceFunctions;
```

### footprint

# ILIB\_RegisterExtendLibraryFunctions.footprint property

封装方法

## Signature

```typescript
footprint?: ILIB_ExtendLibraryFootprintFunctions;
```

### model3d

# ILIB\_RegisterExtendLibraryFunctions.model3d property

3D 模型方法

## Signature

```typescript
model3d?: ILIB_ExtendLibrary3DModelFunctions;
```

### symbol

# ILIB\_RegisterExtendLibraryFunctions.symbol property

符号方法

## Signature

```typescript
symbol?: ILIB_ExtendLibrarySymbolFunctions;
```
