# IPCB\_3DPreviewCameraPose interface

PCB 3D 预览相机姿态

## Signature

```typescript
interface IPCB_3DPreviewCameraPose
```

## Remarks

设置相机姿态时，仅更新传入的字段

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

[isOrth?](./IPCB_3DPreviewCameraPose.md)

</td><td>

</td><td>

boolean

</td><td>

_(Optional)_ 正交投影（true 正交 / false 透视）

</td></tr>
<tr><td>

[position?](./IPCB_3DPreviewCameraPose.md)

</td><td>

</td><td>

\{ x: number; y: number; z: number \}

</td><td>

_(Optional)_ 相机世界坐标位置

</td></tr>
<tr><td>

[scale?](./IPCB_3DPreviewCameraPose.md)

</td><td>

</td><td>

number

</td><td>

_(Optional)_ 缩放

</td></tr>
<tr><td>

[target?](./IPCB_3DPreviewCameraPose.md)

</td><td>

</td><td>

\{ x: number; y: number; z: number \}

</td><td>

_(Optional)_ 观察目标点

</td></tr>
<tr><td>

[up?](./IPCB_3DPreviewCameraPose.md)

</td><td>

</td><td>

\{ x: number; y: number; z: number \}

</td><td>

_(Optional)_ 上方向

</td></tr>
</tbody></table>

---

## Property Details

### isorth

# IPCB\_3DPreviewCameraPose.isOrth property

正交投影（true 正交 / false 透视）

## Signature

```typescript
isOrth?: boolean;
```

### position

# IPCB\_3DPreviewCameraPose.position property

相机世界坐标位置

## Signature

```typescript
position?: { x: number; y: number; z: number };
```

### scale

# IPCB\_3DPreviewCameraPose.scale property

缩放

## Signature

```typescript
scale?: number;
```

### target

# IPCB\_3DPreviewCameraPose.target property

观察目标点

## Signature

```typescript
target?: { x: number; y: number; z: number };
```

### up

# IPCB\_3DPreviewCameraPose.up property

上方向

## Signature

```typescript
up?: { x: number; y: number; z: number };
```
