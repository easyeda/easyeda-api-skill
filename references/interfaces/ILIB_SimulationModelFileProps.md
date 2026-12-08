# ILIB\_SimulationModelFileProps interface

仿真模型创建参数（模型文件）

## Signature

```typescript
interface ILIB_SimulationModelFileProps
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

[modelCategory?](./ILIB_SimulationModelFileProps.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 仿真模型分类

</td></tr>
<tr><td>

[modelFile](./ILIB_SimulationModelFileProps.md)

</td><td>

</td><td>

Blob

</td><td>

仿真模型文件数据

</td></tr>
<tr><td>

[modelName?](./ILIB_SimulationModelFileProps.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 仿真模型名称

</td></tr>
<tr><td>

[modelPin?](./ILIB_SimulationModelFileProps.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 仿真模型引脚，如 `'1,2'`

</td></tr>
<tr><td>

[modelType](./ILIB_SimulationModelFileProps.md)

</td><td>

</td><td>

'Ngspice'

</td><td>

仿真模型类型，当前仅支持 `'Ngspice'`

</td></tr>
</tbody></table>

---

## Property Details

### modelcategory

# ILIB\_SimulationModelFileProps.modelCategory property

仿真模型分类

## Signature

```typescript
modelCategory?: string;
```

### modelfile

# ILIB\_SimulationModelFileProps.modelFile property

仿真模型文件数据

## Signature

```typescript
modelFile: Blob;
```

### modelname

# ILIB\_SimulationModelFileProps.modelName property

仿真模型名称

## Signature

```typescript
modelName?: string;
```

### modelpin

# ILIB\_SimulationModelFileProps.modelPin property

仿真模型引脚，如 `'1,2'`

## Signature

```typescript
modelPin?: string;
```

### modeltype

# ILIB\_SimulationModelFileProps.modelType property

仿真模型类型，当前仅支持 `'Ngspice'`

## Signature

```typescript
modelType: 'Ngspice';
```
