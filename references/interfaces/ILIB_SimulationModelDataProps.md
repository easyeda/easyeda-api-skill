# ILIB\_SimulationModelDataProps interface

仿真模型创建参数（模型数据）

## Signature

```typescript
interface ILIB_SimulationModelDataProps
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

[modelCategory?](./ILIB_SimulationModelDataProps.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 仿真模型分类

</td></tr>
<tr><td>

[modelData](./ILIB_SimulationModelDataProps.md)

</td><td>

</td><td>

string

</td><td>

仿真模型数据，即模型语句文本，如 `.model` 语句

</td></tr>
<tr><td>

[modelName?](./ILIB_SimulationModelDataProps.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 仿真模型名称

</td></tr>
<tr><td>

[modelPin?](./ILIB_SimulationModelDataProps.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 仿真模型引脚，如 `'1,2'`

</td></tr>
<tr><td>

[modelType](./ILIB_SimulationModelDataProps.md)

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

# ILIB\_SimulationModelDataProps.modelCategory property

仿真模型分类

## Signature

```typescript
modelCategory?: string;
```

### modeldata

# ILIB\_SimulationModelDataProps.modelData property

仿真模型数据，即模型语句文本，如 `.model` 语句

## Signature

```typescript
modelData: string;
```

### modelname

# ILIB\_SimulationModelDataProps.modelName property

仿真模型名称

## Signature

```typescript
modelName?: string;
```

### modelpin

# ILIB\_SimulationModelDataProps.modelPin property

仿真模型引脚，如 `'1,2'`

## Signature

```typescript
modelPin?: string;
```

### modeltype

# ILIB\_SimulationModelDataProps.modelType property

仿真模型类型，当前仅支持 `'Ngspice'`

## Signature

```typescript
modelType: 'Ngspice';
```
