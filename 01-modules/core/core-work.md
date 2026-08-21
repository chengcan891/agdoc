# core-work

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:core:core-work` |
| 路径 | `core/core-work` |
| 包名 | `com.sinognss.ag.core.work` |
| 职责 | 作业域核心：选择态、采点、自动驾驶、轨迹、边界、算法与作业地图显示协调 |

## 关键入口

| 类 | 作用 |
|----|------|
| `WorkService` | 作业服务总入口（单例） |
| `WorkSelectionCoordinator` | 选择/恢复/持久化 |
| `WorkSurveySessionManager` | 采点会话 |
| `WorkPilotLifecycleManager` | 自动驾驶生命周期 |
| `VehicleContextService` | 车辆/农具上下文 |
| `MaterialContextService` | 物料上下文 |
| `WorkTrackManager` | 轨迹总管 |
| `WorkMapDisplayController` | 作业地图显示控制 |
| `SurveyServiceBuilder` + `*SurveyService` | 各类型采点 |
| `PilotServiceBuilder` + `*PilotService` | 各类型驾驶 |
| `FieldBoundaryService` | 田块边界 |
| `WorkAlgorithmCenter` | 算法初始化与计算 |

## 依赖（core）

`core-global-data`、`core-isobus-data`、`core-device`、`core-work-map`，以及 db / common / device 等。

## 子包速览

| 子包 | 内容 |
|------|------|
| `service` | WorkService 及 Manager/State |
| `pilot` | 自动驾驶服务实现 |
| `survey` | 作业线/边界采点 |
| `track` | 轨迹录制与渲染桥接 |
| `algorithm` | 线/边界/对角耙等算法执行 |
| `map` | 对接 work-map 的显示控制 |
| `vehicle` | 车辆农具参数 |

## 相关功能 / 流程文档

- [WorkService](../../02-features/work-service.md)
- [作业主流程](../../02-features/flows/work-main-flow.md)
- [程序主流程总览](../../00-overview/main-flows.md)

## 开发注意

- 作业状态变更统一经 `WorkService` / `WorkStateController`，避免 UI 直接改状态。
- 选中变更会联动 Track 库、ISOBUS TC、地图与全局事件。
