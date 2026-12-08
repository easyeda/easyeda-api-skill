# ISCH\_SourceDocumentPersistState interface

落盘状态快照

## Signature

```typescript
interface ISCH_SourceDocumentPersistState
```

## Remarks

纯读内存，不触发落盘，毫秒级返回；仅在 folder（eprj3）工程下有实际内容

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

[isFolder](./ISCH_SourceDocumentPersistState.md)

</td><td>

</td><td>

boolean

</td><td>

是否 folder（eprj3）工程；为 `false`<!-- -->（云端工程）时其余字段恒为空

</td></tr>
<tr><td>

[lastError?](./ISCH_SourceDocumentPersistState.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 最近一次落盘的失败文案；成功后清除

</td></tr>
<tr><td>

[lastPersistAt?](./ISCH_SourceDocumentPersistState.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 最近一次成功落盘的时间戳（毫秒）

</td></tr>
<tr><td>

[pendingDocs](./ISCH_SourceDocumentPersistState.md)

</td><td>

</td><td>

Array&lt;string&gt;

</td><td>

有待落盘内容的文档 UUID 列表

</td></tr>
<tr><td>

[pendingManifest](./ISCH_SourceDocumentPersistState.md)

</td><td>

</td><td>

boolean

</td><td>

工程清单是否仍有未完成的写入

</td></tr>
</tbody></table>

---

## Property Details

### isfolder

# ISCH\_SourceDocumentPersistState.isFolder property

是否 folder（eprj3）工程；为 `false`<!-- -->（云端工程）时其余字段恒为空

## Signature

```typescript
isFolder: boolean;
```

### lasterror

# ISCH\_SourceDocumentPersistState.lastError property

最近一次落盘的失败文案；成功后清除

## Signature

```typescript
lastError?: string;
```

### lastpersistat

# ISCH\_SourceDocumentPersistState.lastPersistAt property

最近一次成功落盘的时间戳（毫秒）

## Signature

```typescript
lastPersistAt?: number;
```

## Remarks

本次会话从未成功落盘过时\*\*省略该字段\*\*，不是 `0`

### pendingdocs

# ISCH\_SourceDocumentPersistState.pendingDocs property

有待落盘内容的文档 UUID 列表

## Signature

```typescript
pendingDocs: Array<string>;
```

### pendingmanifest

# ISCH\_SourceDocumentPersistState.pendingManifest property

工程清单是否仍有未完成的写入

## Signature

```typescript
pendingManifest: boolean;
```
