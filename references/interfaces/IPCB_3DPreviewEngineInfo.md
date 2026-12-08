# IPCB\_3DPreviewEngineInfo interface

PCB 3D 预览场景引擎信息

## Signature

```typescript
interface IPCB_3DPreviewEngineInfo
```

## Remarks

`engine` 标识当前 3D 预览实际生效的渲染引擎： `webgpu` 支持开启光追；`cpu` 为非 WebGPU 环境下的降级引擎。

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

[engine](./IPCB_3DPreviewEngineInfo.md)

</td><td>

</td><td>

'webgpu' \| 'cpu'

</td><td>

渲染引擎标识（webgpu / cpu）

</td></tr>
<tr><td>

[fps](./IPCB_3DPreviewEngineInfo.md)

</td><td>

</td><td>

number

</td><td>

当前渲染帧率（帧/秒）

</td></tr>
<tr><td>

[ptNum](./IPCB_3DPreviewEngineInfo.md)

</td><td>

</td><td>

number

</td><td>

场景图元总数

</td></tr>
</tbody></table>

---

## Property Details

### engine

# IPCB\_3DPreviewEngineInfo.engine property

渲染引擎标识（webgpu / cpu）

## Signature

```typescript
engine: 'webgpu' | 'cpu';
```

### fps

# IPCB\_3DPreviewEngineInfo.fps property

当前渲染帧率（帧/秒）

## Signature

```typescript
fps: number;
```

### ptnum

# IPCB\_3DPreviewEngineInfo.ptNum property

场景图元总数

## Signature

```typescript
ptNum: number;
```
