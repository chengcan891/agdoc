# 运行时启动链路

> **概念摘要**。完整状态机与分支见：  
> - [程序主流程总览](./main-flows.md)  
> - [启动流程](../02-features/flows/launch-flow.md)  
> - [主界面运行时初始化](../02-features/flows/home-runtime-init-flow.md)

## 1. 目标

说明 App 启动后，核心服务大致如何就绪，方便排查「为什么作业/设备/差分还没初始化」。

## 2. 两段初始化（不要混为一谈）

| 阶段 | 入口 | 做了什么 |
|------|------|----------|
| Launch | `LaunchViewModel` → `AppLaunchInitializer` | 系统目录、全局存储、Flavor、DB、`AppContext.initRuntimeService`（含 `WorkService.init`）、地图引擎、`MainService`、等设备、欢迎页 |
| Home | `HomeRunTimeInitViewModel.initRunTime` | 地图显示参数、再等设备、下发车辆/安全参数、算法中心、恢复 Pilot、差分客户端 |

当前主路径：**权限通过后先完成 Launch 侧 Runtime**，欢迎页仅等首帧后进 Home；不是「欢迎页再 initRunTime」。详见启动流程文档。

## 3. Launch 侧概念顺序

```text
1. Application / 系统目录初始化
   AppContext.initSystemDir() / initFactory()
   AppGlobalDataManager.init

2. 用户路径（语言 / 协议 / 型号 / 权限）
   LaunchState 状态机

3. initAppFlavor
   AppContext.initAppFlavorService(agType, padType)
   DBServiceManager.init
   AppContext.initRuntimeService()
   ├── AppUnitService.init()
   ├── RegisterService.init()
   ├── VehicleContextService.initService()
   ├── MaterialContextService.initService()
   ├── WorkService.init()          // 恢复 WorkInfo + 选中实体
   └── NetWorkStateChecker.start()

4. （可选旁路）旧数据迁移检测 WAIT_FOR_DEVICE
   见 legacy-migration-flow.md

5. initMap + MainService + waitDeviceInitialized

6. 欢迎页 → NAVIGATE_TO_MAIN → HomeContainerActivity
```

## 4. Home 侧概念顺序

```text
HomeContainerActivity
├── WorkMapRenderService.load
├── ISOBUSLoader.initISOBUS
└── HomeRunTimeInitViewModel.initRunTime
    ├── 地图显示 / 星语
    ├── waitDeviceInitialized
    ├── initDeviceParam（Hub 车辆/安全/模拟）
    ├── WorkAlgorithmCenter + initPilotSession（有田块时）
    └── initDiff → DiffClient
```

## 5. WorkService 启动恢复

`WorkService.init()`：

1. `persisted.load()` 读取 `AppGlobalSettingKey.WORK_INFO`
2. `initWorkInfoEntity()` 按 ID 从 DB 恢复农场/田块/任务/作业线/边界
3. 绑定 Track 库（按田块）
4. 通知轨迹会话、发送 `WorkInfoChangedEvent`

详见 [WorkService](../02-features/work-service.md)、[作业主流程](../02-features/flows/work-main-flow.md)。

## 6. 前后台与任务时长

| 时机 | 调用 | 作用 |
|------|------|------|
| 进入前台 | `WorkService.onAppEnteredForeground()` | 开启当前任务应用时长 |
| 进入后台 | `WorkService.onAppEnteredBackground()` | 关闭时长记录（NonCancellable） |

## 7. 排查清单

| 现象 | 先查 |
|------|------|
| 卡在启动页 | [launch-flow](../02-features/flows/launch-flow.md) 状态机 |
| 迁移弹窗后异常 | [legacy-migration-flow](../02-features/flows/legacy-migration-flow.md) |
| 进 Home 后参数/差分未好 | [home-runtime-init-flow](../02-features/flows/home-runtime-init-flow.md) |
| 重启后选中对象丢失 | `WorkInfo` 持久化 / `initWorkInfoEntity` |
| 有线但开不了车 | `WorkState`；`initPilotSession`；田块/作业线 |
| 差分无数据 | Home `initDiff`；`DiffService` 模式；电台/NTRIP |
| 轨迹不显示/串库 | `DBServiceManager.setTrackDb` 是否与当前田块一致 |
| 路由打不开页 | 对应 `*PageLoader` 是否被 AutoService 注册 |

## 8. 相关类

- `com.sinognss.ag.launch.LaunchViewModel`
- `com.sinognss.ag.init.AppLaunchInitializer`
- `com.sinognss.ag.core.app.AppContext`
- `com.sinognss.ag.core.work.service.WorkService`
- `com.siongnss.ag.db.manager.DBServiceManager`
- `com.sinognss.ag.device.common.CommonDeviceService`
- `com.sino.component.home.container.HomeContainerActivity`
- `com.sino.component.home.container.HomeRunTimeInitViewModel`
