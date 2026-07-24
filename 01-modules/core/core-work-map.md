# core-work-map

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:core:core-work-map` |
| 路径 | `core/core-work-map` |
| 包名 | `com.sinognss.ag.core.work.map` |
| 职责 | 作业地图渲染（基于 libagmap / AgWorkMapEngine） |

## 关键入口

| 类 | 作用 |
|----|------|
| `WorkMapRenderService` | 渲染总服务（单例） |
| `WorkMapEngine` / `AgWorkMapEngine` | 引擎接口与实现 |
| `AgMapEntityBuilder` | 地图实体构建 |
| `WorkMapLineRender` / `WorkMapTrackRender` / `WorkMapBoundaryRender` 等 | 各图层 |
| `TrackOverlayApplier` | 轨迹叠加样式 |

## 依赖

- core：`core-global-data`
- 其他：`libagmap`、db、device-common、common-utils*

## 协作

- **被调**：`core-work`（`WorkMapDisplayController`）、`core-camera`、多个 component
- **与 core-map 区别**：本模块是作业 3D/AG 作业地图；`core-map` 是 OPFMaps 通用矢量地图

## 开发注意

- 业务侧优先通过 `WorkMapDisplayController` / `WorkMapRenderService` 更新，不要绕过引擎直接改底层。
- 田块基点变化时需同步 `setBasePoint`（通常由 `WorkSelectionState` 触发）。
