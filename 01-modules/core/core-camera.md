# core-camera

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:core:core-camera` |
| 路径 | `core/core-camera` |
| 包名 | `com.sinognss.ag.core.camera` |
| 职责 | 车载摄像头预览/渲染（USB / 朗道），可与作业地图叠加 |

## 关键入口

| 类 | 作用 |
|----|------|
| `CameraHandler` | 摄像头生命周期总控 |
| `CameraController` | 抽象基类 |
| `UsbCameraController` | USB 实现 |
| `LangDaoCamera` | 朗道实现 |
| `VideoRendererView` / `ViewCameraPreviewVideo` | 预览渲染 |
| `YuvJni` | YUV 原生处理 |

## 依赖

- core：`core-work-map`、`core-global-data`
- 其他：common-view、device-common、liblangdaosdk 等

## 协作

- 主要被 `component-home` 使用
- 读 `CameraConfig`（global-data），与 `WorkMapRenderService` 协同

## 开发注意

- 注意生命周期释放，避免预览泄漏。
- 不同 PAD/设备 flavor 摄像头实现可能不同。
