# ISYS\_FileManagerImportProjectOptions interface

导入工程导入参数

## Signature

```typescript
interface ISYS_FileManagerImportProjectOptions
```

## Remarks

参考 EDA 前端 \*\*导入\*\* 窗口内的配置项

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

[associate3DModel?](./ISYS_FileManagerImportProjectOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否关联 3D 模型

</td></tr>
<tr><td>

[associateFootprint?](./ISYS_FileManagerImportProjectOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否关联封装

</td></tr>
<tr><td>

[boardOutlineSource?](./ISYS_FileManagerImportProjectOptions.md)

</td><td>

</td><td>

[ESYS\_ImportProjectBoardOutlineSource](../enums/ESYS_ImportProjectBoardOutlineSource.md)

</td><td>

_(Optional)_ 板边框来源，仅 `fileType` 为 `Altium Designer` 或 `Protel` 时生效，否则将被忽略

</td></tr>
<tr><td>

[importFootprintNotesLayer?](./ISYS_FileManagerImportProjectOptions.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 是否导入封装注释层

</td></tr>
<tr><td>

[importOption?](./ISYS_FileManagerImportProjectOptions.md)

</td><td>

</td><td>

[ESYS\_ImportProjectImportOption](../enums/ESYS_ImportProjectImportOption.md)

</td><td>

_(Optional)_ 导入选项

</td></tr>
<tr><td>

[schematicObjectStyle?](./ISYS_FileManagerImportProjectOptions.md)

</td><td>

</td><td>

[ESYS\_ImportProjectSchematicObjectStyle](../enums/ESYS_ImportProjectSchematicObjectStyle.md)

</td><td>

_(Optional)_ 原理图图元样式

</td></tr>
<tr><td>

[viaSolderMaskExpansion?](./ISYS_FileManagerImportProjectOptions.md)

</td><td>

</td><td>

[ESYS\_ImportProjectViaSolderMaskExpansion](../enums/ESYS_ImportProjectViaSolderMaskExpansion.md)

</td><td>

_(Optional)_ 过孔阻焊扩展，仅 `fileType` 为 `Altium Designer` 或 `Protel` 时生效，否则将被忽略

</td></tr>
</tbody></table>

---

## Property Details

### associate3dmodel

# ISYS\_FileManagerImportProjectOptions.associate3DModel property

是否关联 3D 模型

## Signature

```typescript
associate3DModel?: boolean;
```

### associatefootprint

# ISYS\_FileManagerImportProjectOptions.associateFootprint property

是否关联封装

## Signature

```typescript
associateFootprint?: boolean;
```

### boardoutlinesource

# ISYS\_FileManagerImportProjectOptions.boardOutlineSource property

板边框来源，仅 `fileType` 为 `Altium Designer` 或 `Protel` 时生效，否则将被忽略

## Signature

```typescript
boardOutlineSource?: ESYS_ImportProjectBoardOutlineSource;
```

### importfootprintnoteslayer

# ISYS\_FileManagerImportProjectOptions.importFootprintNotesLayer property

是否导入封装注释层

## Signature

```typescript
importFootprintNotesLayer?: boolean;
```

### importoption

# ISYS\_FileManagerImportProjectOptions.importOption property

导入选项

## Signature

```typescript
importOption?: ESYS_ImportProjectImportOption;
```

### schematicobjectstyle

# ISYS\_FileManagerImportProjectOptions.schematicObjectStyle property

原理图图元样式

## Signature

```typescript
schematicObjectStyle?: ESYS_ImportProjectSchematicObjectStyle;
```

### viasoldermaskexpansion

# ISYS\_FileManagerImportProjectOptions.viaSolderMaskExpansion property

过孔阻焊扩展，仅 `fileType` 为 `Altium Designer` 或 `Protel` 时生效，否则将被忽略

## Signature

```typescript
viaSolderMaskExpansion?: ESYS_ImportProjectViaSolderMaskExpansion;
```
