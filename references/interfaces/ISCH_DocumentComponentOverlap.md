# ISCH\_DocumentComponentOverlap interface

原理图器件的疑似重叠条目

## Signature

```typescript
interface ISCH_DocumentComponentOverlap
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

[centerOffset?](./ISCH_DocumentComponentOverlap.md)

</td><td>

</td><td>

\{ x: number; y: number \}

</td><td>

_(Optional)_ B 的包围盒中心相对于 A 的坐标差，单位为 10 mil；完全重合或包含时省略

</td></tr>
<tr><td>

[componentA](./ISCH_DocumentComponentOverlap.md)

</td><td>

</td><td>

[ISCH\_DocumentOverlapComponent](./ISCH_DocumentOverlapComponent.md)

</td><td>

作为方位参照的器件

</td></tr>
<tr><td>

[componentB](./ISCH_DocumentComponentOverlap.md)

</td><td>

</td><td>

[ISCH\_DocumentOverlapComponent](./ISCH_DocumentOverlapComponent.md)

</td><td>

相对于参照器件描述方位的器件

</td></tr>
<tr><td>

[direction?](./ISCH_DocumentComponentOverlap.md)

</td><td>

</td><td>

'left' \| 'right' \| 'above' \| 'below' \| 'upperLeft' \| 'upperRight' \| 'lowerLeft' \| 'lowerRight' \| 'sameCenter'

</td><td>

_(Optional)_ B 相对于 A 的方向，同中心时为 `sameCenter`<!-- -->，完全重合或包含时省略

</td></tr>
<tr><td>

[intersection](./ISCH_DocumentComponentOverlap.md)

</td><td>

</td><td>

[ISCH\_DocumentBBox](./ISCH_DocumentBBox.md)

</td><td>

包围盒交集，坐标单位为 10 mil

</td></tr>
<tr><td>

[overlapHeight](./ISCH_DocumentComponentOverlap.md)

</td><td>

</td><td>

number

</td><td>

Y 方向交叠长度，单位为 10 mil

</td></tr>
<tr><td>

[overlapWidth](./ISCH_DocumentComponentOverlap.md)

</td><td>

</td><td>

number

</td><td>

X 方向交叠长度，单位为 10 mil

</td></tr>
<tr><td>

[relation](./ISCH_DocumentComponentOverlap.md)

</td><td>

</td><td>

'partial' \| 'coincident' \| 'aContainsB' \| 'bContainsA'

</td><td>

包围盒关系：`partial` 为部分相交，`coincident` 为完全重合，`aContainsB` 为 A 包含 B，`bContainsA` 为 B 包含 A

</td></tr>
</tbody></table>

---

## Property Details

### centeroffset

# ISCH\_DocumentComponentOverlap.centerOffset property

B 的包围盒中心相对于 A 的坐标差，单位为 10 mil；完全重合或包含时省略

## Signature

```typescript
centerOffset?: { x: number; y: number };
```

### componenta

# ISCH\_DocumentComponentOverlap.componentA property

作为方位参照的器件

## Signature

```typescript
componentA: ISCH_DocumentOverlapComponent;
```

### componentb

# ISCH\_DocumentComponentOverlap.componentB property

相对于参照器件描述方位的器件

## Signature

```typescript
componentB: ISCH_DocumentOverlapComponent;
```

### direction

# ISCH\_DocumentComponentOverlap.direction property

B 相对于 A 的方向，同中心时为 `sameCenter`<!-- -->，完全重合或包含时省略

## Signature

```typescript
direction?: 'left' | 'right' | 'above' | 'below' | 'upperLeft' | 'upperRight' | 'lowerLeft' | 'lowerRight' | 'sameCenter';
```

### intersection

# ISCH\_DocumentComponentOverlap.intersection property

包围盒交集，坐标单位为 10 mil

## Signature

```typescript
intersection: ISCH_DocumentBBox;
```

### overlapheight

# ISCH\_DocumentComponentOverlap.overlapHeight property

Y 方向交叠长度，单位为 10 mil

## Signature

```typescript
overlapHeight: number;
```

### overlapwidth

# ISCH\_DocumentComponentOverlap.overlapWidth property

X 方向交叠长度，单位为 10 mil

## Signature

```typescript
overlapWidth: number;
```

### relation

# ISCH\_DocumentComponentOverlap.relation property

包围盒关系：`partial` 为部分相交，`coincident` 为完全重合，`aContainsB` 为 A 包含 B，`bContainsA` 为 B 包含 A

## Signature

```typescript
relation: 'partial' | 'coincident' | 'aContainsB' | 'bContainsA';
```
