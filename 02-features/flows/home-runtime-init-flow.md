# 主界面运行时初始化流程

> 对应代码：`component-home/.../HomeContainerActivity.kt`、`HomeRunTimeInitViewModel.kt`  
> 前置：[启动流程](./launch-flow.md) 已进入 `HomeContainerActivity`  
> 后续：[作业主流程](./work-main-flow.md)

## 1. 目标

说明进入 Home 后，如何把「可作业」所需的地图、设备参数、算法、驾驶会话与差分补齐。  
Launch 阶段已完成：系统目录、全局存储、DB、`WorkService.init`、`MainService`、设备基础连接等待。  
Home 阶段再做：**面向作业 UI 的运行时初始化**。

> **鸟瞰时机表**（田块加载 vs HUB 下发 vs 差分 vs 画地图）：见 [main-flows §3](../../00-overview/main-flows.md)。

## 2. 入口时序

```mermaid
flowchart TD
    A(["Launch NAVIGATE_TO_MAIN"]) --> B["PageRoute → HomeContainerActivity"]
    B --> C["initView"]
    C --> C1["PageRoute.setHomeActivity"]
    C --> C2["WorkMapRenderService.load 地图容器"]
    C --> C3["ISOBUSLoader.initISOBUS"]
    C --> C4["导航栏 Fragment"]
    C --> C5["延迟显示 HomeDeviceInitDialogFragment"]

    C5 --> D["HomeRunTimeInitViewModel.initRunTime"]
    D --> E["见第 3 节五阶段"]
    E --> F["initDeviceParamEvent / 提示"]
    F --> G["AgIsoGNSSService.start"]
    G --> H(["用户可在主界面作业"])
```

`HomeDeviceInitDialogFragment` 在 Activity `initView` 中延迟约 500ms 弹出，内部驱动 `HomeRunTimeInitViewModel.initRunTime()`。

## 3. `initRunTime` 五阶段（详细）

注释与实现一致，顺序固定，IO 线程执行：

```mermaid
flowchart TD
    S(["initRunTime 开始<br/>appRuntimeInitialized=false"]) --> P1["阶段1 基础配置"]
    P1 --> P1a["initStarLanguage 星语灯"]
    P1 --> P1b["initMap：地图视角/主题/导航模型/轨迹叠加"]

    P1a --> P2["阶段2 等待设备"]
    P1b --> P2
    P2 --> W{"CoreDeviceManagerService<br/>isDeviceInitialized<br/>6×500ms ≈ 3s"}
    W --> EVT["_initRunTimeEvent = 是否就绪"]
    EVT -->|就绪| P3["阶段3 下发设备参数 initDeviceParam"]
    EVT -->|未就绪| P4
    P3 --> P3a["安全约束 autoTurnMaxSpeed"]
    P3 --> P3b["AG601 NMEA 串口输出"]
    P3 --> P3c["vehicleService.initVehicleParamToHub"]
    P3 --> P3d["模拟模式 setDemoMode / 速度"]
    P3c --> DEV_EVT["_initDeviceParamEvent"]

    P3 --> P4["阶段4 运行状态"]
    P4 --> P4a["checkVersionState"]
    P4 --> P4b["WorkAlgorithmCenter.init"]
    P4 --> P4c["initWork：车辆上图 + 恢复 Pilot"]

    P4c --> P5["阶段5 差分 initDiff"]
    P5 --> P5a["DiffChannelSelector / PPP 配置"]
    P5 --> P5b["外置电台等待后 DiffClient 启动"]
    P5 --> DONE(["appRuntimeInitialized=true"])
```

### 3.1 阶段 1：基础配置

| 步骤 | 行为 |
|------|------|
| `initStarLanguage` | 按 `NAVIGATION_MODEL.useStarLanguage` 开关 `LightController` |
| `initMap` | 读 `DISPLAY_MAP_VIEW_ID`、`DISPLAY_MODE_ID`、`NAVIGATION_MODEL`，设置 `WorkMapRenderService` 视角、天空盒、车辆图标、轨迹叠加、辅助线数量等 |

无单独硬超时，耗时主要是本地配置读取。

### 3.2 阶段 2：等待基础设备

| 项 | 说明 |
|----|------|
| 条件 | `CoreDeviceManagerService.instance.isDeviceInitialized` |
| 策略 | `repeat(6) { delay(500) }`（约 3s；Launch 侧为 20×500ms，二者不同） |
| 结果 | `_initRunTimeEvent`；**仅就绪时**进入阶段 3 |
| 并行意图 | 注释说明会启动外置电台查询、停止自动驾驶等（与 MainService 协作） |

即使设备未就绪，后续阶段 4/5 仍会继续执行（算法、差分等），但不会下发车辆参数。

### 3.3 阶段 3：下发设备参数

| 步骤 | 行为 |
|------|------|
| 安全约束 | `SAFE_PARAM.autoTurnMaxSpeed` → Hub `setAutoDriveConstraints` |
| AG601 | `Ag601NmeaSerialOutputManager.start()` |
| 车辆参数 | `VehicleContextService.initVehicleParamToHub()` → `_initDeviceParamEvent` |
| 模拟模式 | `SIMULATION_MODE` 为 demo 时 `setDemoMode` + 速度 |

Activity 观察 `_initDeviceParamEvent`：失败 Toast「设备参数设置失败」。

### 3.4 阶段 4：初始化运行状态

| 步骤 | 行为 |
|------|------|
| `checkVersionState` | **不是再次查版本**；仅当 `hardwareResult.hardwareId` 为空时发 `deviceIdError`。组件/HUB 版本已在 Launch `initDeviceProfile`（main-flows **T4b**）拉取 |
| `WorkAlgorithmCenter.init` | 算法中心 |
| `initWork` | 见下 |

**`initWork` 细节：**

1. 当前车辆 + 默认/当前农具 → `WorkMapRenderService.setVehicle`  
2. 若无 `currentFieldBlock` → **直接 return**（不建驾驶会话）  
3. 读 `PILOT_MODE.lastMode` → `BOUNDARY` 或 `WORK`  
4. `WorkService.switchPilotMode`  
5. `WorkService.initPilotSession()`（无田块/无线时内部失败，见作业流程）

### 3.5 阶段 5：差分

| 步骤 | 行为 |
|------|------|
| 通道 | `DiffChannelSelector.vdPackage` 按型号调整 |
| 能力 | Demo 模式关闭 `AppCapability.DIFF` |
| PPP / 源 | 加载 GNSS 特性、已保存差分源；处理 NMEA 与电台串口冲突 |
| 外置电台 | 等待电台初始化（注释：正常约 500ms，异常预算最多约 7s） |
| 启动 | 成功后启动 `DiffClient` |

最后：`AppContext.appRuntimeInitialized = true`。

## 4. 与 Launch 初始化的边界

| 能力 | Launch / AppLaunchInitializer | Home / HomeRunTimeInitViewModel |
|------|-------------------------------|----------------------------------|
| 系统目录 / 全局存储 | ✅ | — |
| DB + WorkService.init（恢复 WorkInfo） | ✅ | — |
| MainService / 设备连接 | ✅ 启动并 wait 一次 | ✅ 再 wait，并下发参数 |
| 地图引擎 OPF 初始化 | ✅ `initMap` | ✅ 加载到 View + 显示参数 |
| 算法中心 / Pilot 会话 | — | ✅ |
| 差分客户端启动 | — | ✅ |
| ISOBUS Loader | — | ✅ Activity |
| 相机 | — | ✅ Activity |

## 5. 主壳其它并行初始化

| 组件 | 时机 | 作用 |
|------|------|------|
| `WorkMapRenderService.load` | `initView` | 地图挂到 `flMap` |
| `ISOBUSLoader.initISOBUS` | `initView` | ISOBUS 栈 |
| `HomeNavigationBarFragment` | `initView` | 底栏 / 模式切换 |
| `CameraHandler.init` | `video.post` | 预览 |
| `HandPanelKeyController` | `initView` | 手控板按键 |
| `AgIsoGNSSService.start` | 设备初始化对话框结束后 | ISO GNSS |

## 6. 失败与用户感知

| 现象 | 来源 | 用户侧 |
|------|------|--------|
| 设备未就绪 | 阶段 2 失败 | 对话框结果 / 运行时事件 |
| 车辆参数下发失败 | 阶段 3 | Toast `vehicle_init_failed` / 设备参数失败提示 |
| 设备 ID / 版本异常 | `deviceIdError` | 按产品逻辑提示 |
| 无田块无法建会话 | `initWork` 提前 return | 地图可显示，开车需先选田/线 |

## 7. 关键文件

| 路径 | 说明 |
|------|------|
| `component-home/.../HomeContainerActivity.kt` | 主壳 |
| `component-home/.../HomeRunTimeInitViewModel.kt` | 五阶段编排 |
| `component-home/.../HomeDeviceInitDialogFragment.kt` | 初始化对话框 |
| `core-work/.../WorkService.kt` | `initPilotSession` |
| `core-work/.../WorkAlgorithmCenter.kt` | 算法 |
| `core-work-map/.../WorkMapRenderService.kt` | 地图渲染 |
| `core-gnss` / Diff 相关 | 差分客户端 |

## 8. 排查清单

| 现象 | 先查 |
|------|------|
| Home 进得去但一直转圈 | `initRunTime` 是否卡在设备 wait / 电台 wait |
| 地图黑屏 | `WorkMapRenderService.load`；Launch `initMap` 是否已调用 |
| 参数失败 Toast | Hub 连接；`initVehicleParamToHub` |
| 有选中田块但仍不能开车 | `initPilotSession` 日志；`WorkState`；作业线是否为空 |
| 差分无数据 | 阶段 5；`DiffClient`；Demo 是否关闭 DIFF |
| `appRuntimeInitialized` 一直 false | `initRunTime` 协程是否异常中断 |
