# ISCH\_DocumentWaitForAllDocsConsistentDocDetail interface

文档一致性超时诊断条目

## Signature

```typescript
interface ISCH_DocumentWaitForAllDocsConsistentDocDetail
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

[doc](./ISCH_DocumentWaitForAllDocsConsistentDocDetail.md)

</td><td>

</td><td>

string

</td><td>

文档 UUID；无 UUID 的文档以标签页 ID 代替

</td></tr>
<tr><td>

[lastStatus](./ISCH_DocumentWaitForAllDocsConsistentDocDetail.md)

</td><td>

</td><td>

'success' \| 'failure' \| null

</td><td>

最近一次实时同步批次的结果，尚未执行过时为 `null`

</td></tr>
<tr><td>

[pendingTasks](./ISCH_DocumentWaitForAllDocsConsistentDocDetail.md)

</td><td>

</td><td>

number

</td><td>

待应用的一致性任务数

</td></tr>
<tr><td>

[state](./ISCH_DocumentWaitForAllDocsConsistentDocDetail.md)

</td><td>

</td><td>

'uninitialized' \| 'initializing' \| 'willInitialized' \| 'initialized'

</td><td>

文档一致性状态，取值 `uninitialized`<!-- -->、`initializing`<!-- -->、`willInitialized`<!-- -->、`initialized`<!-- -->，非 `initialized` 表示尚未完成初始化

</td></tr>
</tbody></table>

---

## Property Details

### doc

# ISCH\_DocumentWaitForAllDocsConsistentDocDetail.doc property

文档 UUID；无 UUID 的文档以标签页 ID 代替

## Signature

```typescript
doc: string;
```

### laststatus

# ISCH\_DocumentWaitForAllDocsConsistentDocDetail.lastStatus property

最近一次实时同步批次的结果，尚未执行过时为 `null`

## Signature

```typescript
lastStatus: 'success' | 'failure' | null;
```

### pendingtasks

# ISCH\_DocumentWaitForAllDocsConsistentDocDetail.pendingTasks property

待应用的一致性任务数

## Signature

```typescript
pendingTasks: number;
```

### state

# ISCH\_DocumentWaitForAllDocsConsistentDocDetail.state property

文档一致性状态，取值 `uninitialized`<!-- -->、`initializing`<!-- -->、`willInitialized`<!-- -->、`initialized`<!-- -->，非 `initialized` 表示尚未完成初始化

## Signature

```typescript
state: 'uninitialized' | 'initializing' | 'willInitialized' | 'initialized';
```
