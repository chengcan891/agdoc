# 程序主流程总览

> 对应代码工程：`D:\WorkSpace\git\ag6.0`  
> 本文只做**全程序流程鸟瞰**；每个子流程的状态机、类调用链与异常分支，见 [02-features/flows](../02-features/flows/README.md)。

## 1. 文档怎么用

| 你想知道 | 去哪看 |
|----------|--------|
| 全程序从冷启动到作业完成怎么串起来 | 本文 |
| Launch 状态机、欢迎页、激活、进主界面 | [启动流程](../02-features/flows/launch-flow.md) |
| AG501Pro → AG6.0 旧数据迁移 | [旧数据迁移流程](../02-features/flows/legacy-migration-flow.md) |
| 进入 Home 后设备/差分/驾驶会话如何就绪 | [主界面运行时初始化](../02-features/flows/home-runtime-init-flow.md) |
| 选田 / 采点 / 自动驾驶 / 停驾 | [作业主流程](../02-features/flows/work-main-flow.md) |
| 差分 / 设备 / 轨迹 / 地图 / ISOBUS / 路由等 | [flows 索引](../02-features/flows/README.md) |
| App 渠道能力 / HUB Feature 谁在用 | [能力与 Feature 清单](../02-features/capability-and-device-feature.md)、[加载流程](../02-features/flows/capability-feature-flow.md) |
| 上云（司南/大田/罗网/文件分享） | [上云流程](../02-features/flows/cloud-flow.md)、[cloud 模块](../01-modules/cloud/README.md) |
| WorkService API 与状态机细则 | [WorkService](../02-features/work-service.md) |
| 分层与模块边界 | [项目架构](./project-architecture.md)、[模块地图](./module-map.md) |

## 2. 端到端总览

用户从打开 App 到完成一次自动驾驶作业，逻辑上分 **四段**：

```text
┌─────────────┐    ┌──────────────┐    ┌─────────────────┐    ┌─────────────┐
│ ① 冷启动     │ →  │ ② 进主界面    │ →  │ ③ 作业准备       │ →  │ ④ 作业执行   │
│ Launch 状态机│    │ Home 运行时   │    │ 选对象 / 建线    │    │ 采点或驾驶   │
└─────────────┘    └──────────────┘    └─────────────────┘    └─────────────┘
```

```mermaid
flowchart LR
    subgraph L["① 冷启动 Launch"]
        A[LaunchActivity] --> B[系统目录 / 全局存储]
        B --> C[语言 / 协议 / 型号 / 权限]
        C --> D[Flavor + DB + Runtime]
        D --> E{旧数据迁移?}
        E -->|暂停| F[迁移旁路]
        F --> G[等设备 / 欢迎页]
        E -->|继续| G
        G --> H[NAVIGATE_TO_MAIN]
    end

    subgraph Hm["② 主界面 Home"]
        H --> I[HomeContainerActivity]
        I --> J[HomeRunTimeInitViewModel]
        J --> K[地图 / 设备参数 / 算法 / 差分]
    end

    subgraph W["③④ 作业域 Work"]
        K --> M[选择农场/田块/任务/线]
        M --> N{作业意图}
        N -->|采点| O[SurveySession]
        N -->|驾驶| P[initPilotSession]
        P --> Q[startPilotDriving]
        Q --> R[stopPilotDriving]
        O --> M
        R --> M
    end
```

## 3. 四段流程职责

### ① 冷启动（`app` / Launch）

| 项 | 说明 |
|----|------|
| 入口 | `LaunchActivity` + `LaunchViewModel` |
| 职责 | 语言、协议、型号、权限、产品 Flavor、数据库、运行时服务、设备就绪、欢迎页动画，最后跳转 Home |
| 旁路 | AG501Pro 旧数据迁移（可暂停再恢复原启动分支） |
| 详细文档 | [launch-flow.md](../02-features/flows/launch-flow.md)、[legacy-migration-flow.md](../02-features/flows/legacy-migration-flow.md) |

**当前真实主路径（以代码为准）：**

```text
IDLE → SYSTEM_INITIALIZING → (LANGUAGE?) → USER_AGREEMENT
  → (MODEL_SELECTION?) → PERMISSION_REQUEST
  → DEVICE_INITIALIZING
       ├── initAppFlavor（DB + AppContext.initRuntimeService）
       ├── 旧数据迁移检测（WAIT_FOR_DEVICE）
       ├── initMap + startMainService
       └── waitDeviceInitialized
  → WELCOME_INITIALIZING_AFTER_MODEL_SELECTION
  → NAVIGATE_TO_MAIN → HomeContainerActivity
```

要点：

- 权限通过后**只会**走 `initializeSelectedModelAndWaitDevice`，不会先欢迎页再初始化。
- `WELCOME_INITIALIZING` + `initRunTime`（`ENTER_MAIN_SCREEN`）在状态迁移表里存在，**当前无入口，不可达**。
- `ENABLE_DEVICE_ACTIVATION = false` 时跳过激活页。

### ② 主界面运行时初始化（`component-home`）

| 项 | 说明 |
|----|------|
| 入口 | `HomeContainerActivity` → `HomeRunTimeInitViewModel.initRunTime()` |
| 职责 | 地图显示配置、再等设备、下发车辆/安全参数、算法中心、恢复驾驶会话、差分客户端 |
| 与 Launch 关系 | Launch 已完成「库 + WorkService.init + MainService」；Home 再做「面向作业 UI 的运行时补齐」 |
| 详细文档 | [home-runtime-init-flow.md](../02-features/flows/home-runtime-init-flow.md) |

### ③ 作业准备（`component-work` + `core-work`）

| 项 | 说明 |
|----|------|
| 入口 | 作业相关 UI → `WorkService.updateSelection(...)` |
| 职责 | 选定农场 / 田块 / 任务 / 作业线 / 边界；级联清空下级；持久化 `WorkInfo`；切换 Track 库；通知地图与 ISOBUS |
| 详细文档 | [work-main-flow.md](../02-features/flows/work-main-flow.md) §选择 |

### ④ 作业执行（采点 / 自动驾驶）

| 意图 | 状态 | 关键入口 |
|------|------|----------|
| 作业线 / 边界采点 | `SURVEYING` / `BOUNDARY_SURVEYING` | `WorkService.startSurveySession` / `finishSurveySession...` |
| 自动驾驶 | `DRIVING` | `initPilotSession` → `startPilotDriving` → `stopPilotDriving` |
| 校准 | `CALIBRATION` | `switchCalibrationMode` |

状态互斥由 `WorkStateController` 保证。详见 [work-main-flow.md](../02-features/flows/work-main-flow.md)、[work-service.md](../02-features/work-service.md)。

## 4. 横切能力（贯穿多段）

这些能力不是「独立用户故事」，但会插在上述流程中。详细文档均在 [02-features/flows](../02-features/flows/README.md)：

| 能力 | 主要落点 | 详细流程 |
|------|----------|----------|
| 三库持久化 | `DBServiceManager` | [db-track-switch-flow](../02-features/flows/db-track-switch-flow.md) |
| 设备与消息 | `CommonDeviceService`、`CoreDeviceManagerService` | [device-connect-flow](../02-features/flows/device-connect-flow.md) |
| 差分 RTK | `DiffClient` / `DiffService` | [diff-rtk-flow](../02-features/flows/diff-rtk-flow.md) |
| 车辆农具 | `VehicleContextService` | [vehicle-param-flow](../02-features/flows/vehicle-param-flow.md) |
| 作业轨迹 | `WorkTrackManager` | [work-track-flow](../02-features/flows/work-track-flow.md) |
| 地图渲染 | `WorkMapRenderService` / `WorkMapDisplayController` | [work-map-render-flow](../02-features/flows/work-map-render-flow.md) |
| 页面路由 | `PageRoute` | [page-route-flow](../02-features/flows/page-route-flow.md) |
| ISOBUS | `ISOBUSLoader`、`IsobusTcWorkController` | [isobus-tc-flow](../02-features/flows/isobus-tc-flow.md) |
| 语言/主题 | `AppComponentConfig`、全局事件 | [language-theme-flow](../02-features/flows/language-theme-flow.md) |
| 渠道能力 / 设备 Feature | `AppFlavorService`、`DeviceProfile` | [capability-feature-flow](../02-features/flows/capability-feature-flow.md) |
| 上云 | `CloudService`、`SinoCloudManager`、`DtCloudManager` | [cloud-flow](../02-features/flows/cloud-flow.md) |
| 工厂模式 | `AppLaunchInitializer.initFactory` | [factory-mode-flow](../02-features/flows/factory-mode-flow.md) |
| 全局设置 | `AppGlobalDataManager` / `AppGlobalSettingKey` | 语言、型号、WorkInfo、导航模型等 |

## 5. 关键类速查

| 阶段 | 类 | 模块 |
|------|----|------|
| 启动状态机 | `com.sinognss.ag.launch.LaunchViewModel` | `app` |
| 启动初始化 | `com.sinognss.ag.init.AppLaunchInitializer` | `app` |
| 迁移旁路 | `LaunchLegacyMigrationManager` + `LegacyMigrationCoordinator` | `app` |
| 运行时聚合 | `com.sinognss.ag.core.app.AppContext` | `core-app` |
| 主壳 | `com.sino.component.home.container.HomeContainerActivity` | `component-home` |
| Home 运行时 | `HomeRunTimeInitViewModel` | `component-home` |
| 作业门面 | `com.sinognss.ag.core.work.service.WorkService` | `core-work` |
| 驾驶生命周期 | `WorkPilotLifecycleManager` | `core-work` |
| 采点会话 | `WorkSurveySessionManager` | `core-work` |

## 6. 排查时先定「卡在哪一段」

| 现象 | 先定位到 |
|------|----------|
| 卡在语言/协议/权限/型号 | ① Launch 状态机 |
| 卡在 Loading、进不了欢迎页 | ① `DEVICE_INITIALIZING` / 设备等待 / Flavor 失败 |
| 弹迁移后无法继续 | ① 迁移旁路恢复（`WAIT_FOR_DEVICE`） |
| 进了 Home 但开车灰掉 / 地图空 | ② Home 运行时；③ 是否已选田块/线 |
| 重启后选中丢失 | ③ `WorkInfo` 持久化 / `WorkService.init` |
| 采点或驾驶互斥报错 | ④ `WorkState` |
| 差分无数据 | 横切差分 + ② `initDiff` |

## 7. 维护约定

1. **总览保持短**：只描述段落边界与跳转关系，不复制详细状态表。
2. **细节进 flows**：状态机、Mermaid、失败回滚写到 `02-features/flows/*`。
3. **以代码为准**：Launch / 迁移若与本文冲突，以 `LaunchViewModel` 与迁移包当前实现回写文档。
4. 新增横切大流程时，先在本文加一行索引，再补详细文。
