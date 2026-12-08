# ISCH\_DocumentWaitForAllDocsConsistentResult interface

文档一致性等待结果

## Signature

```typescript
interface ISCH_DocumentWaitForAllDocsConsistentResult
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

[details?](./ISCH_DocumentWaitForAllDocsConsistentResult.md)

</td><td>

</td><td>

Array&lt;[ISCH\_DocumentWaitForAllDocsConsistentDocDetail](./ISCH_DocumentWaitForAllDocsConsistentDocDetail.md)<!-- -->&gt;

</td><td>

_(Optional)_ 等待超时时的诊断信息，用于定位未稳定的文档

</td></tr>
<tr><td>

[endTime](./ISCH_DocumentWaitForAllDocsConsistentResult.md)

</td><td>

</td><td>

number

</td><td>

等待结束时间点，耗时等于 `endTime - startTime`

</td></tr>
<tr><td>

[ok](./ISCH_DocumentWaitForAllDocsConsistentResult.md)

</td><td>

</td><td>

boolean

</td><td>

全部文档是否已稳定，为 `true` 时可安全读取画布与源数据

</td></tr>
<tr><td>

[startTime](./ISCH_DocumentWaitForAllDocsConsistentResult.md)

</td><td>

</td><td>

number

</td><td>

等待开始时间点，`Date.now()` 毫秒时间戳

</td></tr>
<tr><td>

[timeout](./ISCH_DocumentWaitForAllDocsConsistentResult.md)

</td><td>

</td><td>

boolean

</td><td>

是否因等待超时返回；`ok` 与 `timeout` 同为 `false` 表示接口不可用或调用失败，而非等待超时

</td></tr>
</tbody></table>

---

## Property Details

### details

# ISCH\_DocumentWaitForAllDocsConsistentResult.details property

等待超时时的诊断信息，用于定位未稳定的文档

## Signature

```typescript
details?: Array<ISCH_DocumentWaitForAllDocsConsistentDocDetail>;
```

### endtime

# ISCH\_DocumentWaitForAllDocsConsistentResult.endTime property

等待结束时间点，耗时等于 `endTime - startTime`

## Signature

```typescript
endTime: number;
```

### ok

# ISCH\_DocumentWaitForAllDocsConsistentResult.ok property

全部文档是否已稳定，为 `true` 时可安全读取画布与源数据

## Signature

```typescript
ok: boolean;
```

### starttime

# ISCH\_DocumentWaitForAllDocsConsistentResult.startTime property

等待开始时间点，`Date.now()` 毫秒时间戳

## Signature

```typescript
startTime: number;
```

### timeout

# ISCH\_DocumentWaitForAllDocsConsistentResult.timeout property

是否因等待超时返回；`ok` 与 `timeout` 同为 `false` 表示接口不可用或调用失败，而非等待超时

## Signature

```typescript
timeout: boolean;
```
