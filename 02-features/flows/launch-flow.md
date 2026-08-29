# 启动流程（Launch）

> 对应代码：`app/.../launch/LaunchViewModel.kt`、`LaunchActivity.kt`、`AppLaunchInitializer.kt`  
> 总览：[程序主流程总览](../../00-overview/main-flows.md)  
> 迁移旁路：[旧数据迁移流程](./legacy-migration-flow.md)  
> 进主界面后：[主界面运行时初始化](./home-runtime-init-flow.md)

## 1. 目标

说明 App 冷启动如何从 `LaunchActivity` 走到 `HomeContainerActivity`，以及各 `LaunchState` 的含义、可达性与初始化副作用。

## 2. 入口与角色

| 角色 | 类 | 职责 |
|------|----|------|
| UI 壳 | `LaunchActivity` | 观察 `launchState` / 迁移 UI；展示语言、协议、型号、权限、激活、欢迎页；最终 `PageRoute` 打开 Home |
| 状态机 | `LaunchViewModel` | 唯一编排启动顺序；拒绝非法状态迁移 |
| 初始化实现 | `AppLaunchInitializer` | 系统目录、全局存储、Flavor、DB、Runtime、地图 |
| 迁移旁路 | `LaunchLegacyMigrationManager` | 检测/暂停/恢复原启动分支 |
| 迁移 UI | `LaunchLegacyMigrationUiController` | 弹窗提示、进度、结果 |

## 3. 状态一览

| 状态 | 含义 | 当前是否可达 |
|------|------|--------------|
| `IDLE` | 尚未启动 | 是 |
| `SYSTEM_INITIALIZING` | `AppLaunchInitializer.initSystem` | 是 |
| `LANGUAGE_SELECTION` | 首次未保存语言 | 是 |
| `USER_AGREEMENT` | 用户协议 | 是 |
| `MODEL_SELECTION` | 选择产品型号 | 是 |
| `PERMISSION_REQUEST` | 申请权限 | 是 |
| `DEVICE_INITIALIZING` | Flavor 初始化并等设备 | 是 |
| `DEVICE_INITIALIZATION_FAILED` | 等设备超时 | 是 |
| `ACTIVATION` | 设备激活页 | 仅当 `ENABLE_DEVICE_ACTIVATION=true` |
| `WELCOME_INITIALIZING` | 欢迎页后再做应用初始化 | **否（无入口）** |
| `WELCOME_INITIALIZING_AFTER_MODEL_SELECTION` | 运行环境已就绪后的欢迎页 | 是 |
| `PERMISSION_DENIED` | 权限被拒 | 是 |
| `NAVIGATE_TO_MAIN` | 跳转主界面 | 是 |
| `EXIT` | 退出应用 | 是 |

## 4. 主路径（当前真实接线）

权限通过后**只会**进入 `initializeSelectedModelAndWaitDevice`。欢迎页出现前 `runtimePreparedBeforeWelcome` 已被置 `true`，因此 `onWelcomeProgressReady` **不会**再走 `initRunTime`。

```mermaid
flowchart TD
    START([LaunchActivity onResume / startLaunch]) --> IDLE["LaunchState.IDLE"]
    IDLE --> SYS["SYSTEM_INITIALIZING<br/>AppLaunchInitializer.initSystem"]

    SYS -->|语言为空| LANG["LANGUAGE_SELECTION"]
    SYS -->|已有语言| AGREE["USER_AGREEMENT"]
    LANG -->|onLanguageSelected| AGREE

    AGREE -->|拒绝| EXIT["EXIT"]
    AGREE -->|同意且 AG_TYPE 无效| MODEL["MODEL_SELECTION"]
    AGREE -->|同意且 AG_TYPE 有效| PERM["PERMISSION_REQUEST"]
    MODEL -->|onAgTypeSelected| PERM

    PERM -->|拒绝| DENY["PERMISSION_DENIED"]
    DENY -->|确认| EXIT
    PERM -->|通过| DEV["DEVICE_INITIALIZING<br/>initializeSelectedModelAndWaitDevice"]

    DEV --> FLAVOR["AppLaunchInitializer.initAppFlavor"]
    FLAVOR -->|失败 clearSelectedModel| MODEL
    FLAVOR -->|成功| MIG{"legacyMigrationManager<br/>canContinueLaunch(WAIT_FOR_DEVICE)"}

    MIG -->|true| RUN["initMap + startMainService"]
    MIG -->|false| MIGUI["迁移旁路 UI<br/>状态仍为 DEVICE_INITIALIZING"]
    MIGUI --> RESUME["continueLaunchAfterMigration<br/>WAIT_FOR_DEVICE"]
    RESUME --> RUN

    RUN --> WAIT["waitDeviceInitialized<br/>最多约 10s"]
    WAIT -->|超时| FAIL["DEVICE_INITIALIZATION_FAILED"]
    FAIL -->|确认| MODEL
    WAIT -->|成功| ACT{"ENABLE_DEVICE_ACTIVATION"}

    ACT -->|false| WELCOME["WELCOME_INITIALIZING_AFTER_MODEL_SELECTION<br/>runtimePreparedBeforeWelcome=true"]
    ACT -->|true 且未激活| ACTPAGE["ACTIVATION"]
    ACTPAGE -->|onActivationCompleted| WELCOME
    ACT -->|true 且已激活| WELCOME

    WELCOME -->|onWelcomeProgressReady| MAIN["NAVIGATE_TO_MAIN"]
    MAIN --> HOME(["PageRoute → HomeContainerActivity<br/>finish Launch"])

    DEAD["WELCOME_INITIALIZING<br/>当前无入口"] -.->|设计遗留| MAIN
```

### 4.1 首次 vs 非首次（用户视角）

| 场景 | 典型路径差异 |
|------|----------------|
| 首次 | 语言 → 协议 → **型号选择** → 权限 → 设备初始化 → 欢迎页 → Home |
| 非首次（已有语言与型号） | 协议 → 权限 → 设备初始化 → 欢迎页 → Home |

两者在权限之后的代码路径相同：都是 `DEVICE_INITIALIZING` → `initializeSelectedModelAndWaitDevice`。

### 4.2 `initAppFlavor` 内部做了什么

`AppLaunchInitializer.initAppFlavor`（IO）：

1. 工厂模式 / 正常模式切换存储根目录  
2. `release` 后重建 `AppGlobalDataManager`  
3. 读 `AG_TYPE`；若为 `NONE` 返回 `false`（回型号选择）  
4. 处方图 Grid 路径、LogRecorder  
5. `DBServiceManager.init`  
6. `AppContext.initRuntimeService()`：单位 / 注册 / 车辆农具 / **WorkService.init** / 软件模式 / 网络状态  
7. `AppComponentConfig`（主题、Locale）  
8. `AppFlavorService` + `CommunicationManager` + Radio/USB 等  

随后 Launch 再：

9. `AppLaunchInitializer.initMap()`  
10. `startService(MainService)`  
11. `waitDeviceInitialized`（`CoreDeviceManagerService.isDeviceInitialized`，20×500ms）

## 5. 欢迎页与 `initRunTime`（重要）

```text
onWelcomeProgressReady:
  if (runtimePreparedBeforeWelcome) → NAVIGATE_TO_MAIN   // 当前主路径
  else → initAppParam → initRunTime                       // 当前不可达
```

| 路径 | 迁移检查动作 | 当前是否可达 |
|------|--------------|--------------|
| `initializeSelectedModelAndWaitDevice` | `WAIT_FOR_DEVICE` | **主路径** |
| `initRunTime` | `ENTER_MAIN_SCREEN` | **不可达（遗留）** |

`PERMISSION_REQUEST → WELCOME_INITIALIZING` 只写在 `isTransitionAllowed` 表中，**没有任何调用方**切到 `WELCOME_INITIALIZING`。

`initRunTime` / `enterMainAfterModelInitialized` 对应旧设计「先欢迎页，再 initAppParam」；现已被「权限后先设备初始化」统一。迁移文档中的 `ENTER_MAIN_SCREEN` 恢复分支仍保留，供该遗留路径使用。

## 6. 状态迁移表（代码约束）

`updateLaunchState` 仅允许下表边；越级返回 `false`。

| From | 允许 To |
|------|---------|
| `IDLE` | `SYSTEM_INITIALIZING` |
| `SYSTEM_INITIALIZING` | `LANGUAGE_SELECTION` / `USER_AGREEMENT` |
| `LANGUAGE_SELECTION` | `USER_AGREEMENT` |
| `USER_AGREEMENT` | `MODEL_SELECTION` / `PERMISSION_REQUEST` / `EXIT` |
| `MODEL_SELECTION` | `PERMISSION_REQUEST` |
| `PERMISSION_REQUEST` | `DEVICE_INITIALIZING` / `WELCOME_INITIALIZING`※ / `PERMISSION_DENIED` |
| `DEVICE_INITIALIZING` | `MODEL_SELECTION` / `DEVICE_INITIALIZATION_FAILED` / `ACTIVATION` / `WELCOME_INITIALIZING_AFTER_MODEL_SELECTION` |
| `DEVICE_INITIALIZATION_FAILED` | `MODEL_SELECTION` |
| `ACTIVATION` | `WELCOME_INITIALIZING_AFTER_MODEL_SELECTION` |
| `WELCOME_*` | `MODEL_SELECTION` / `NAVIGATE_TO_MAIN` |
| `PERMISSION_DENIED` | `EXIT` |
| `NAVIGATE_TO_MAIN` / `EXIT` | （终态） |

※ `WELCOME_INITIALIZING` 允许迁移，但当前无入口触发。

## 7. Activity 侧行为摘要

| `LaunchState` | Activity 典型行为 |
|---------------|-------------------|
| `LANGUAGE_SELECTION` | 显示语言 Fragment |
| `USER_AGREEMENT` | 显示协议 |
| `MODEL_SELECTION` | 显示型号选择；可触发 `initFactory` |
| `PERMISSION_REQUEST` | 申请权限并回调 `onPermissionResult` |
| `DEVICE_INITIALIZING` | Loading；同时观察迁移 `uiState` |
| `DEVICE_INITIALIZATION_FAILED` | 提示后 `onDeviceInitializationFailureConfirmed` |
| `ACTIVATION` | 激活 Fragment → `onActivationCompleted` |
| `WELCOME_INITIALIZING_AFTER_MODEL_SELECTION` | 欢迎进度 Surface；首帧 → `onWelcomeProgressReady` |
| `NAVIGATE_TO_MAIN` | `PageRoute.navigation(..., HOME_MAIN)` 后 finish |
| `EXIT` | 结束进程/关闭 |

## 8. 激活检查

> 主流程步骤号：**T4e**（设备 `isDeviceInitialized` 之后、欢迎页之前）。见 [main-flows §3](../../00-overview/main-flows.md)。

位置：`LaunchViewModel.continueAfterModelInitialized` → `waitDeviceInitialized` 成功后 → `checkDeviceActivated()`。

流程：

1. 取 `deviceProfile.sn`  
2. `DeviceActivationStatusChecker.fetchRemoteActivateInfo(sn)`  
3. 云端 `activationStatus == 1` → 同步铭牌与到期时间 → 视为已激活 → 欢迎页  
4. 云端失败 / 无结果 → 本地 `SettingsSystem.getNameplate()` 非空视为已激活  
5. 未激活 → `LaunchState.ACTIVATION`（激活页）；完成后 `onActivationCompleted` → 欢迎页  

旁路：

- `BuildConfig.DEBUG == true` 时：**不进激活页**（`activated || BuildConfig.DEBUG` 直接欢迎页）  
- 常量 `ENABLE_DEVICE_ACTIVATION = false` **目前未被任何分支引用**（历史开关，勿当作现行门控）

| 旧理解 | 当前代码 |
|--------|----------|
| `ENABLE_DEVICE_ACTIVATION=false` 完全跳过检查 | 仍会调用 `checkDeviceActivated`；DEBUG 包跳过激活**页** |

## 9. 失败与回退

| 失败点 | 处理 |
|--------|------|
| 拒绝协议 / 确认权限失败 | `EXIT` |
| `initAppFlavor` 失败 | 清 `AG_TYPE` → `MODEL_SELECTION` |
| 等设备超时 | 清型号 → `DEVICE_INITIALIZATION_FAILED` → 确认后 `MODEL_SELECTION` |
| 迁移需用户决策 | 协程暂停；UI 旁路；结束后 `resume` 原 `WAIT_FOR_DEVICE` 分支 |
| 迁移执行失败 | 见迁移文档回滚；用户确认结果后仍恢复启动（不强制成功才进 Home） |

## 10. 关键文件

| 路径 | 说明 |
|------|------|
| `app/.../launch/LaunchViewModel.kt` | 状态机 |
| `app/.../launch/LaunchActivity.kt` | UI 与跳转 |
| `app/.../launch/LaunchLegacyMigrationManager.kt` | 迁移旁路 |
| `app/.../launch/LaunchLegacyMigrationUiController.kt` | 迁移弹窗 |
| `app/.../init/AppLaunchInitializer.kt` | 系统 / Flavor / 地图 |
| `core/.../AppContext.kt` | `initRuntimeService` |
| `component-home/.../HomeContainerActivity.kt` | 主界面入口 |

## 11. 与旧文档差异

| 旧理解 | 当前代码 |
|--------|----------|
| 欢迎页后再 `initRunTime` | 主路径在欢迎页前已完成 Runtime；欢迎页只等首帧 |
| 迁移检查两处（WAIT + ENTER） | **可达**仅 `WAIT_FOR_DEVICE`；`ENTER_MAIN_SCREEN` 随 `initRunTime` 不可达 |
| 激活必经 | DEBUG 直接过；Release 看云端/铭牌；`ENABLE_DEVICE_ACTIVATION` 常量未使用 |
