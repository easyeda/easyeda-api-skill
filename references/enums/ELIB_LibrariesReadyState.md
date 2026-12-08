# ELIB\_LibrariesReadyState enum

库列表就绪状态

## Signature

```typescript
enum ELIB_LibrariesReadyState
```

## Enumeration Members

<table><thead><tr><th>

Member

</th><th>

Value

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

NOT\_READY

</td><td>

`'notReady'`

</td><td>

尚未初始化完成，检索类接口会抛 `DOCUMENT_NOT_READY`

</td></tr>
<tr><td>

READY

</td><td>

`'ready'`

</td><td>

已就绪，可以正常检索

</td></tr>
</tbody></table>

## Remarks

客户端冷启动后约 2 秒内本地库列表仍在异步构建，这期间检索类接口无法给出有效结果； 读写集成库前可先据此确认，避免把「库还没准备好」误判成「库里没有这个器件」