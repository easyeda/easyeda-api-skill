# ISYS\_ClientUrlRequestOptions interface

外部请求参数

## Signature

```typescript
interface ISYS_ClientUrlRequestOptions
```

## Remarks

本参数将合并到 [Fetch API](https://developer.mozilla.org/docs/Web/API/fetch) 的 `RequestInit` 中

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

[headers?](./ISYS_ClientUrlRequestOptions.md)

</td><td>

</td><td>

\{ \[header: string\]: any \}

</td><td>

_(Optional)_ 请求头键值对

</td></tr>
<tr><td>

[integrity?](./ISYS_ClientUrlRequestOptions.md)

</td><td>

</td><td>

string

</td><td>

_(Optional)_ 资源完整性校验值（Subresource Integrity）

</td></tr>
</tbody></table>

---

## Property Details

### headers

# ISYS\_ClientUrlRequestOptions.headers property

请求头键值对

## Signature

```typescript
headers?: { [header: string]: any };
```

### integrity

# ISYS\_ClientUrlRequestOptions.integrity property

资源完整性校验值（Subresource Integrity）

## Signature

```typescript
integrity?: string;
```
