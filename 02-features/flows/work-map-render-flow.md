# 作业地图渲染流程

> 对应代码：`WorkMapRenderService`（core-work-map）、`WorkMapDisplayController`（core-work）  
> 位姿来源：[设备消息](./device-connect-flow.md) NMEA → `WorkAlgorithmCenter`  
> 选择变更：[作业主流程](./work-main-flow.md)

## 1. 目标

说明作业地图的**静态图层刷新**与**实时位姿刷新**两条通道如何协作。

## 2. 双通道模型

```mermaid
flowchart TB
    subgraph STATIC["静态 / 上下文刷新"]
        S1["选田/线/边界/车辆变化"] --> S2["WorkMapDisplayController.updateMap"]
        S2 --> S3["setVehicle / setWorkMode / setBoundaryConfig"]
        S2 --> S4["边界层 / 作业线层"]
        S2 --> S5["WorkTrackManager.history.loadCurrentTask"]
    end

    subgraph DYNAMIC["动态 / 实时刷新"]
        D1["MESSAGE_NMEA"] --> D2["WorkAlgorithmCenter"]
        D2 --> D3["计算车辆/农具坐标"]
        D3 --> D4["WorkMapRenderService.updatePosition"]
        D4 --> D5["AgWorkMapEngine.updateDevicePos"]
    end

    ENGINE["同一 AgWorkMapEngine<br/>+ 各 Render 子模块"]
    S3 --> ENGINE
    S4 --> ENGINE
    S5 --> ENGINE
    D5 --> ENGINE
```

## 3. 引擎挂载（Home）

```text
HomeContainerActivity.initView
  → WorkMapRenderService.load(activity, flMap)
VehicleContextService.initService
  → WorkMapRenderService.init / setVehicle（运行时恢复）
HomeRunTimeInitViewModel.initMap
  → 视角 / 天空盒 / 导航模型 / 轨迹叠加配置
```

## 4. `updateMap` 详细步骤

```mermaid
flowchart TD
    A(["updateMap IO"]) --> B{"当前车辆+农具存在?"}
    B -->|否| X(["直接 return，不强制清屏"])
    B -->|是| C["applyRuntimeConfig<br/>setVehicle / setWorkMode / setBoundaryConfig"]
    C --> D["updateBoundaryLayer<br/>地头线 + 偏移边界 + 原始边界"]
    D --> E["updateWorkLineLayer<br/>边界驾驶模式可隐藏作业线"]
    E --> F["history.loadCurrentTask"]
    F --> G(["图层就绪"])
```

触发时机：任务/边界/车辆变化、`WorkInfoChangedEvent` 消费方、显式刷新等。

## 5. 实时位姿注意

| 条件 | 行为 |
|------|------|
| `WorkAlgorithmCenter.pause == true` | 跳过实时位姿更新 |
| 相机全屏 | `CameraHandler` 可切换 video base map，与 engine 协同 |
| 对角耙幅宽变化 | 需 `WorkService.refreshDiagonalHarrowAfterLineWidthChanged` 重算规划线 |

## 6. Render 子模块（概念）

挂在同一 engine 上，例如：

- `workLineRender` 作业线  
- `boundaryRender` 边界  
- `trackRender` 轨迹  
- `implementRender` 农具  
- `turnLineRender` 转弯线  

具体类名以 `core-work-map` 包为准。

## 7. 排查

| 现象 | 先查 |
|------|------|
| 地图黑屏 | `load` 是否调用；Launch `initMap`；引擎生命周期 |
| 有车无作业线 | `updateMap` 是否跑；边界模式是否隐藏线；selection |
| 车不动 | NMEA；`pause`；`updatePosition` |
| 换田不刷新 | `WorkInfoChangedEvent`；`updateMap`；历史轨迹 load |
| 轨迹与线错位 | Track 库；基点；农具 offset |

## 8. 关键文件

| 路径 | 说明 |
|------|------|
| `core/core-work-map/.../WorkMapRenderService.kt` | 渲染门面 |
| `core/core-work/.../WorkMapDisplayController.kt` | 上下文刷新 |
| `core/core-work/.../WorkAlgorithmCenter.kt` | NMEA→位姿 |
| `component-home/.../HomeContainerActivity.kt` | `load` 地图 |
| `component-home/.../HomeRunTimeInitViewModel.kt` | 显示配置 |
