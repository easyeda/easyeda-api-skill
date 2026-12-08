# ISCH\_DocumentComponentOverlapResult interface

原理图图页的器件重叠检查结果

## Signature

```typescript
interface ISCH_DocumentComponentOverlapResult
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

[checkedCount](./ISCH_DocumentComponentOverlapResult.md)

</td><td>

</td><td>

number

</td><td>

取得有效包围盒并纳入比较的器件数

</td></tr>
<tr><td>

[overlaps](./ISCH_DocumentComponentOverlapResult.md)

</td><td>

</td><td>

Array&lt;[ISCH\_DocumentComponentOverlap](./ISCH_DocumentComponentOverlap.md)<!-- -->&gt;

</td><td>

疑似重叠的器件对，每对只返回一次

</td></tr>
<tr><td>

[pageUuid](./ISCH_DocumentComponentOverlapResult.md)

</td><td>

</td><td>

string

</td><td>

被检查的原理图图页 UUID

</td></tr>
<tr><td>

[uncheckedComponents](./ISCH_DocumentComponentOverlapResult.md)

</td><td>

</td><td>

Array&lt;[ISCH\_DocumentOverlapComponent](./ISCH_DocumentOverlapComponent.md)<!-- -->&gt;

</td><td>

未能取得有效包围盒的器件，非空表示检查未覆盖全部器件

</td></tr>
</tbody></table>

---

## Property Details

### checkedcount

# ISCH\_DocumentComponentOverlapResult.checkedCount property

取得有效包围盒并纳入比较的器件数

## Signature

```typescript
checkedCount: number;
```

### overlaps

# ISCH\_DocumentComponentOverlapResult.overlaps property

疑似重叠的器件对，每对只返回一次

## Signature

```typescript
overlaps: Array<ISCH_DocumentComponentOverlap>;
```

### pageuuid

# ISCH\_DocumentComponentOverlapResult.pageUuid property

被检查的原理图图页 UUID

## Signature

```typescript
pageUuid: string;
```

### uncheckedcomponents

# ISCH\_DocumentComponentOverlapResult.uncheckedComponents property

未能取得有效包围盒的器件，非空表示检查未覆盖全部器件

## Signature

```typescript
uncheckedComponents: Array<ISCH_DocumentOverlapComponent>;
```
