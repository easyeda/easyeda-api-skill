# IAutoRouteBoardSources interface

构建板模型所需的扩展 API 句柄

## Signature

```typescript
interface IAutoRouteBoardSources
```

## Remarks

由调用方传入 `eda` 上的实例，便于测试替换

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

[pcb\_Drc](./IAutoRouteBoardSources.md)

</td><td>

</td><td>

{ getAllDifferentialPairs: () =&gt; Promise&lt;any&gt;; getAllEqualLengthNetGroups: () =&gt; Promise&lt;Array&lt;any&gt;&gt;; getCurrentRuleConfiguration: () =&gt; Promise&lt;Record&lt;string, any&gt; \| undefined&gt;; getNetRules: () =&gt; Promise&lt;Array&lt;Record&lt;string, any&gt;&gt;&gt; }

</td><td>

</td></tr>
<tr><td>

[pcb\_Layer](./IAutoRouteBoardSources.md)

</td><td>

</td><td>

{ getAllLayers: () =&gt; Promise&lt;Array&lt;[IPCB\_LayerItem](./IPCB_LayerItem.md)<!-- -->&gt;&gt; }

</td><td>

</td></tr>
<tr><td>

[pcb\_Net](./IAutoRouteBoardSources.md)

</td><td>

</td><td>

{ getAllNetsName: () =&gt; Promise&lt;Array&lt;string&gt;&gt; }

</td><td>

</td></tr>
<tr><td>

[pcb\_PrimitiveArc](./IAutoRouteBoardSources.md)

</td><td>

</td><td>

{ getAll: (...args: Array&lt;any&gt;) =&gt; Promise&lt;Array&lt;any&gt;&gt; }

</td><td>

</td></tr>
<tr><td>

[pcb\_PrimitiveComponent](./IAutoRouteBoardSources.md)

</td><td>

</td><td>

{ getAll: (...args: Array&lt;any&gt;) =&gt; Promise&lt;Array&lt;any&gt;&gt; }

</td><td>

</td></tr>
<tr><td>

[pcb\_PrimitiveFill](./IAutoRouteBoardSources.md)

</td><td>

</td><td>

{ getAll: (...args: Array&lt;any&gt;) =&gt; Promise&lt;Array&lt;any&gt;&gt; }

</td><td>

</td></tr>
<tr><td>

[pcb\_PrimitiveLine](./IAutoRouteBoardSources.md)

</td><td>

</td><td>

{ getAll: (...args: Array&lt;any&gt;) =&gt; Promise&lt;Array&lt;any&gt;&gt; }

</td><td>

</td></tr>
<tr><td>

[pcb\_PrimitivePad](./IAutoRouteBoardSources.md)

</td><td>

</td><td>

{ getAll: (...args: Array&lt;any&gt;) =&gt; Promise&lt;Array&lt;[IPCB\_PrimitivePad](../classes/IPCB_PrimitivePad.md)<!-- -->&gt;&gt; }

</td><td>

</td></tr>
<tr><td>

[pcb\_PrimitivePolyline](./IAutoRouteBoardSources.md)

</td><td>

</td><td>

{ getAll: (...args: Array&lt;any&gt;) =&gt; Promise&lt;Array&lt;any&gt;&gt; }

</td><td>

</td></tr>
<tr><td>

[pcb\_PrimitivePour](./IAutoRouteBoardSources.md)

</td><td>

</td><td>

{ getAll: (...args: Array&lt;any&gt;) =&gt; Promise&lt;Array&lt;any&gt;&gt; }

</td><td>

</td></tr>
<tr><td>

[pcb\_PrimitiveRegion](./IAutoRouteBoardSources.md)

</td><td>

</td><td>

{ getAll: (...args: Array&lt;any&gt;) =&gt; Promise&lt;Array&lt;any&gt;&gt; }

</td><td>

</td></tr>
<tr><td>

[pcb\_PrimitiveString](./IAutoRouteBoardSources.md)

</td><td>

</td><td>

{ getAll: (...args: Array&lt;any&gt;) =&gt; Promise&lt;Array&lt;any&gt;&gt; }

</td><td>

</td></tr>
<tr><td>

[pcb\_PrimitiveVia](./IAutoRouteBoardSources.md)

</td><td>

</td><td>

{ getAll: (...args: Array&lt;any&gt;) =&gt; Promise&lt;Array&lt;any&gt;&gt; }

</td><td>

</td></tr>
<tr><td>

[sys\_FileManager](./IAutoRouteBoardSources.md)

</td><td>

</td><td>

{ getDocumentSource: () =&gt; Promise&lt;string \| undefined&gt; }

</td><td>

</td></tr>
</tbody></table>

---

## Property Details

### pcb_drc

# IAutoRouteBoardSources.pcb\_Drc property

## Signature

```typescript
pcb_Drc: {
	getAllDifferentialPairs: () => Promise<any>;
	getAllEqualLengthNetGroups: () => Promise<Array<any>>;
	getCurrentRuleConfiguration: () => Promise<Record<string, any> | undefined>;
	getNetRules: () => Promise<Array<Record<string, any>>>;
}
```

### pcb_layer

# IAutoRouteBoardSources.pcb\_Layer property

## Signature

```typescript
pcb_Layer: {
	getAllLayers: () => Promise<Array<IPCB_LayerItem>>;
}
```

### pcb_net

# IAutoRouteBoardSources.pcb\_Net property

## Signature

```typescript
pcb_Net: {
	getAllNetsName: () => Promise<Array<string>>;
}
```

### pcb_primitivearc

# IAutoRouteBoardSources.pcb\_PrimitiveArc property

## Signature

```typescript
pcb_PrimitiveArc: {
	getAll: (...args: Array<any>) => Promise<Array<any>>;
}
```

### pcb_primitivecomponent

# IAutoRouteBoardSources.pcb\_PrimitiveComponent property

## Signature

```typescript
pcb_PrimitiveComponent: {
	getAll: (...args: Array<any>) => Promise<Array<any>>;
}
```

### pcb_primitivefill

# IAutoRouteBoardSources.pcb\_PrimitiveFill property

## Signature

```typescript
pcb_PrimitiveFill: {
	getAll: (...args: Array<any>) => Promise<Array<any>>;
}
```

### pcb_primitiveline

# IAutoRouteBoardSources.pcb\_PrimitiveLine property

## Signature

```typescript
pcb_PrimitiveLine: {
	getAll: (...args: Array<any>) => Promise<Array<any>>;
}
```

### pcb_primitivepad

# IAutoRouteBoardSources.pcb\_PrimitivePad property

## Signature

```typescript
pcb_PrimitivePad: {
	getAll: (...args: Array<any>) => Promise<Array<IPCB_PrimitivePad>>;
}
```

### pcb_primitivepolyline

# IAutoRouteBoardSources.pcb\_PrimitivePolyline property

## Signature

```typescript
pcb_PrimitivePolyline: {
	getAll: (...args: Array<any>) => Promise<Array<any>>;
}
```

### pcb_primitivepour

# IAutoRouteBoardSources.pcb\_PrimitivePour property

## Signature

```typescript
pcb_PrimitivePour: {
	getAll: (...args: Array<any>) => Promise<Array<any>>;
}
```

### pcb_primitiveregion

# IAutoRouteBoardSources.pcb\_PrimitiveRegion property

## Signature

```typescript
pcb_PrimitiveRegion: {
	getAll: (...args: Array<any>) => Promise<Array<any>>;
}
```

### pcb_primitivestring

# IAutoRouteBoardSources.pcb\_PrimitiveString property

## Signature

```typescript
pcb_PrimitiveString: {
	getAll: (...args: Array<any>) => Promise<Array<any>>;
}
```

### pcb_primitivevia

# IAutoRouteBoardSources.pcb\_PrimitiveVia property

## Signature

```typescript
pcb_PrimitiveVia: {
	getAll: (...args: Array<any>) => Promise<Array<any>>;
}
```

### sys_filemanager

# IAutoRouteBoardSources.sys\_FileManager property

## Signature

```typescript
sys_FileManager: {
	getDocumentSource: () => Promise<string | undefined>;
}
```
