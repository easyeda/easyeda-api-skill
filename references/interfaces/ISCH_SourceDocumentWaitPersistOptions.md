# ISCH\_SourceDocumentWaitPersistOptions interface

等待落盘完成的选项

## Signature

```typescript
interface ISCH_SourceDocumentWaitPersistOptions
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

[docIds?](./ISCH_SourceDocumentWaitPersistOptions.md)

</td><td>

</td><td>

Array&lt;string&gt;

</td><td>

_(Optional)_ 要等待的文档 UUID 列表

</td></tr>
<tr><td>

[timeoutMs?](./ISCH_SourceDocumentWaitPersistOptions.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 超时（毫秒），缺省 `30000`<!-- -->，上限 `120000`<!-- -->，非法值回落 `30000`

</td></tr>
</tbody></table>

---

## Property Details

### docids

# ISCH\_SourceDocumentWaitPersistOptions.docIds property

要等待的文档 UUID 列表

## Signature

```typescript
docIds?: Array<string>;
```

## Remarks

只用于\*\*收窄\*\*要等哪些文档，工程清单仍会一并等待；省略表示等待全部

### timeoutms

# ISCH\_SourceDocumentWaitPersistOptions.timeoutMs property

超时（毫秒），缺省 `30000`<!-- -->，上限 `120000`<!-- -->，非法值回落 `30000`

## Signature

```typescript
timeoutMs?: number;
```
