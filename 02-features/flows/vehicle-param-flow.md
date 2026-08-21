# 车辆 / 农具参数流程

> 对应代码：`VehicleContextService`、`VehicleParamController`  
> 启动加载：`AppContext.initRuntimeService`  
> Hub 下发：`HomeRunTimeInitViewModel.initDeviceParam`  
> 联动：[ISOBUS TC](./isobus-tc-flow.md)、[地图渲染](./work-map-render-flow.md)

## 1. 目标

说明当前车辆/农具如何从 UserDB 恢复、如何切换，以及参数如何下发到 Hub。

## 2. 角色

| 类 | 职责 |
|----|------|
| `VehicleContextService` | 当前车/农具/标定内存态；切换 API |
| `VehicleParamController` | 组装并调用 Hub 指令 |
| `AppGlobalWorkKey` | `CURRENT_TRACTOR_ID` / `CURRENT_FARM_TOOL_ID` 等 |
| `IDeviceHubCmdService` | `setTractorInfo` / 跟踪参数 / 高级参数 |
| `MaterialContextService` | 物料上下文（并行初始化，不在本文展开） |

## 3. 启动恢复

```mermaid
flowchart TD
    A(["AppContext.initRuntimeService"]) --> B["VehicleContextService.initService"]
    B --> C["读 CURRENT_TRACTOR_ID / FARM_TOOL_ID"]
    C --> D["UserDB 查询 Tractor / FarmTool / VehicleParam"]
    D --> E["WorkMapRenderService.init / setVehicle"]
    E --> F(["内存态就绪，尚未保证 Hub 已同步"])

    H(["Home 设备就绪"]) --> I["initVehicleParamToHub"]
    I --> J["VehicleParamController"]
    J --> K1["setTractorInfo(tractor, farmTool)"]
    J --> K2["setAutoPilotTrackModeParams"]
    J --> K3["setAdvancedParams"]
    K1 --> R{"任一步失败?"}
    K2 --> R
    K3 --> R
    R -->|是| FAIL["返回 false → Toast 参数失败"]
    R -->|否| OK(["Hub 同步成功"])
```

## 4. 用户切换车辆 / 农具

```mermaid
flowchart TD
    U(["设置页 / 作业 UI 选车"]) --> V["setVehicle(tractor)"]
    V --> H1["同步 Hub + 持久化 ID"]
    H1 -->|失败| RB["回滚内存态并重试同步策略"]
    H1 -->|成功| MAP["地图 setVehicle"]

    T(["切换农具"]) --> F["setFarmTool(farmTool)"]
    F --> F1["内部关联 setVehicle 参数"]
    F1 --> F2["refreshOnToolChange<br/>算法参数 / UTurn / section"]
    F2 --> F3["IsobusTcWorkController<br/>FarmToolChanged 重启 TC"]
    F3 --> MAP2["地图 / 轨迹幅宽刷新"]
```

标定单独走 `setCalibrationParam` / `setCalibrationParamToHub`（steerSlack / steerOff / steerRatio 等）。

## 5. ISOBUS 农具 offset

`getCurrentOrDefaultFarmTool()` 可能合并 TC ControlInfo 的 offset 后再用于地图与 Hub。排查「幅宽/偏移不对」时同时看本地 FarmTool 与 TC 侧。

## 6. 失败与排查

| 现象 | 先查 |
|------|------|
| 启动 Toast 参数失败 | 设备未就绪；Hub；`initVehicleParamToHub` 哪一步失败 |
| 换车后驾驶异常 | Hub 跟踪/高级参数是否下发；地图车辆模型 |
| 换农具 TC 卡顿 | TC 重启导出；TC 是否 running |
| 重启丢当前车 | `AppGlobalWorkKey` ID；UserDB 记录是否存在 |

## 7. 关键文件

| 路径 | 说明 |
|------|------|
| `core-work/.../vehicle/VehicleContextService.kt` | 门面 |
| `core-work/.../vehicle/VehicleParamController.kt` | Hub 下发 |
| `core-app/.../AppContext.kt` | `initRuntimeService` |
| `component-home/.../HomeRunTimeInitViewModel.kt` | `initDeviceParam` |
| `component-device` / setting 车辆相关 UI | 用户切换入口 |
