# PCB\_3DPreview class

PCB 3D 预览管理类

## Signature

```typescript
class PCB_3DPreview
```

## Remarks

提供光栅化与光线追踪模式共用的引擎信息和相机控制接口

## Methods

<table><thead><tr><th>

Method

</th><th>

Modifiers

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

[getCamera()](./PCB_3DPreview.md)

</td><td>

</td><td>

**_(BETA)_** 读取 3D 预览相机姿态

</td></tr>
<tr><td>

[getEngineInfo()](./PCB_3DPreview.md)

</td><td>

</td><td>

**_(BETA)_** 读取 3D 预览场景引擎信息

</td></tr>
<tr><td>

[setCamera(config)](./PCB_3DPreview.md)

</td><td>

</td><td>

**_(BETA)_** 设置 3D 预览相机姿态

</td></tr>
</tbody></table>

---

## Method Details

### getcamera

# PCB\_3DPreview.getCamera() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

读取 3D 预览相机姿态

## Signature

```typescript
function getCamera(): Promise<IPCB_3DPreviewCameraPose | null>;
```

## Returns

Promise&lt;[IPCB\_3DPreviewCameraPose](../interfaces/IPCB_3DPreviewCameraPose.md) \| null&gt;

相机姿态；无法读取时返回 `null`

## Remarks

无 3D 预览视图 / 无头环境可能返回 `null` ADD since EDA v4.1.118

### getengineinfo

# PCB\_3DPreview.getEngineInfo() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

读取 3D 预览场景引擎信息

## Signature

```typescript
function getEngineInfo(): Promise<IPCB_3DPreviewEngineInfo>;
```

## Returns

Promise&lt;[IPCB\_3DPreviewEngineInfo](../interfaces/IPCB_3DPreviewEngineInfo.md)<!-- -->&gt;

引擎类型（webgpu / cpu）、当前渲染帧率、场景图元总数

## Remarks

`fps` 为最近 1 秒内的渲染帧数

无法获取有效引擎信息时，抛出 [SYS\_ApiError](./SYS_ApiError.md)<!-- -->，错误码为 `UNSUPPORTED` ADD since EDA v4.1.118

## Example

```javascript
const info = await eda.pcb_3DPreview.getEngineInfo();
console.log('engine:', info.engine); // 'webgpu' | 'cpu'
if (info.engine !== 'webgpu') {
	console.log('当前环境不支持开启光追');
}
```

### setcamera

# PCB\_3DPreview.setCamera() method

> This API is provided as a beta preview for developers and may change based on feedback that we receive. Do not use this API in a production environment.

设置 3D 预览相机姿态

## Signature

```typescript
function setCamera(config: IPCB_3DPreviewCameraPose): Promise<void>;
```

## Parameters

<table><thead><tr><th>

Parameter

</th><th>

Type

</th><th>

Description

</th></tr></thead>
<tbody><tr><td>

config

</td><td>

[IPCB\_3DPreviewCameraPose](../interfaces/IPCB_3DPreviewCameraPose.md)

</td><td>

相机姿态

</td></tr>
</tbody></table>

## Returns

Promise&lt;void&gt;

## Remarks

按字段部分更新，只传需要修改的字段 ADD since EDA v4.1.118
