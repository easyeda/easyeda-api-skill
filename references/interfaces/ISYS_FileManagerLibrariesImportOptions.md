# ISYS\_FileManagerLibrariesImportOptions interface

导入工程库导入配置

## Signature

```typescript
interface ISYS_FileManagerLibrariesImportOptions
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

[createDeviceForSingleSymbol?](./ISYS_FileManagerLibrariesImportOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否为单个符号创建器件

</td></tr>
<tr><td>

[deviceClassification?](./ISYS_FileManagerLibrariesImportOptions.md)

</td><td>

</td><td>

Array&lt;string&gt;

</td><td>

_(Optional)_ 器件分类

</td></tr>
<tr><td>

[footprintClassification?](./ISYS_FileManagerLibrariesImportOptions.md)

</td><td>

</td><td>

Array&lt;string&gt;

</td><td>

_(Optional)_ 封装分类

</td></tr>
<tr><td>

[ownerTeamUuid](./ISYS_FileManagerLibrariesImportOptions.md)

</td><td>

</td><td>

[IDMT\_TeamItem](./IDMT_TeamItem.md)<!-- -->\['uuid'\]

</td><td>

库归属团队 UUID

</td></tr>
<tr><td>

[symbolClassification?](./ISYS_FileManagerLibrariesImportOptions.md)

</td><td>

</td><td>

Array&lt;string&gt;

</td><td>

_(Optional)_ 符号分类

</td></tr>
<tr><td>

[updateExistingLibrariesWithTheSameName?](./ISYS_FileManagerLibrariesImportOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否更新同名的已有库

</td></tr>
</tbody></table>

---

## Property Details

### createdeviceforsinglesymbol

# ISYS\_FileManagerLibrariesImportOptions.createDeviceForSingleSymbol property

是否为单个符号创建器件

## Signature

```typescript
createDeviceForSingleSymbol?: boolean;
```

### deviceclassification

# ISYS\_FileManagerLibrariesImportOptions.deviceClassification property

器件分类

## Signature

```typescript
deviceClassification?: Array<string>;
```

### footprintclassification

# ISYS\_FileManagerLibrariesImportOptions.footprintClassification property

封装分类

## Signature

```typescript
footprintClassification?: Array<string>;
```

### ownerteamuuid

# ISYS\_FileManagerLibrariesImportOptions.ownerTeamUuid property

库归属团队 UUID

## Signature

```typescript
ownerTeamUuid: IDMT_TeamItem.uuid;
```

### symbolclassification

# ISYS\_FileManagerLibrariesImportOptions.symbolClassification property

符号分类

## Signature

```typescript
symbolClassification?: Array<string>;
```

### updateexistinglibrarieswiththesamename

# ISYS\_FileManagerLibrariesImportOptions.updateExistingLibrariesWithTheSameName property

是否更新同名的已有库

## Signature

```typescript
updateExistingLibrariesWithTheSameName?: boolean;
```
