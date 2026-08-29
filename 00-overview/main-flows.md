# 程序主流程总览

> 对应代码：`D:\WorkSpace\git\ag6.0`  
> **本文只做时间线鸟瞰**：从冷启动到作业跑起来分几段、每段找谁、横切能力去哪查。  
> 状态机细节 → [flows](../02-features/flows/README.md)；按功能域找代码 → [主要功能模块](./main-feature-modules.md)。

---

## 本文怎么读（结构一览）

整篇按 **「一条主线 + 横切索引 + 速查工具」** 组织，不要当模块说明书读：

```text
┌─ A. 主线（用户路径）──────────────────────────────┐
│  §1 四段总览图                                      │
│  §2 四段各自干什么（入口 / 职责 / 深挖链接）          │
│  §3 ★ 关键事项何时发生（先读时序 T1～T15 / T4e，表按事项反查） │
├─ B. 横切（插在主线里）────────────────────────────┤
│  §4 设备 / 差分 / 云 / 轨迹… → 各 flow 一行索引     │
├─ C. 用的时候查 ───────────────────────────────────┤
│  §5 关键类速查                                      │
│  §6 出问题先定「卡在哪一段」                         │
└─ D. 维护约定 §7 ──────────────────────────────────┘
```

| 你现在要… | 跳到 |
|-----------|------|
| 先建立全局印象 | **§1 → §2** |
| **冷启动各事项何时就绪**（田块/HUB/激活/车辆参数/差分/地图…） | **§3**（先 3.1 时序，再 3.2 反查表） |
| 查差分/设备/上云等专文 | **§4** |
| 按类名搜代码 | **§5** |
| 排查卡住 | **§6** |
| 某段状态机细节 | §2 各段末尾的 flow 链接 |

---

## 1. 主线：端到端四段

用户从打开 App 到完成一次自动驾驶，逻辑上只有 **四段**：

```text
① 冷启动 Launch          ② 进主界面 Home
   语言/权限/Flavor/DB      地图/参数/算法/差分
   等设备 → 激活检查 → 欢迎页   运行时补齐
        │                      │
        └──────────┬───────────┘
                   ▼
         ③ 作业准备：选农场/田/任务/线/边界
                   │
                   ▼
         ④ 作业执行：采点 或 自动驾驶（互斥）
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

> **读法**：§1 只记四段名字和箭头；细节进 §2，不要在本图里抠每个状态。

---

## 2. 主线展开：四段职责

### 2.1 ① 冷启动（`app` / Launch）

| 项 | 说明 |
|----|------|
| 入口 | `LaunchActivity` + `LaunchViewModel` |
| 职责 | 语言、协议、型号、权限 → Flavor + DB + 运行时 → 等设备 → 欢迎页 → Home |
| 旁路 | AG501Pro 旧数据迁移（可暂停再恢复） |
| 深挖 | [launch-flow](../02-features/flows/launch-flow.md) · [legacy-migration-flow](../02-features/flows/legacy-migration-flow.md) |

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
- `WELCOME_INITIALIZING` + `initRunTime`（`ENTER_MAIN_SCREEN`）在状态表存在，**当前无入口，不可达**。
- `ENABLE_DEVICE_ACTIVATION = false` 时文档曾写「跳过激活页」——该常量**当前代码未引用**；实际在设备就绪后仍会 `checkDeviceActivated()`，**DEBUG 包**因 `BuildConfig.DEBUG` 直接进欢迎页，Release 未激活则进 `ACTIVATION`。详见 [launch-flow §8](../02-features/flows/launch-flow.md)、主流程 **T4e**。

### 2.2 ② 主界面运行时（`component-home`）

| 项 | 说明 |
|----|------|
| 入口 | `HomeContainerActivity` → `HomeRunTimeInitViewModel.initRunTime()` |
| 职责 | 地图显示、再等设备、下发车辆/安全参数、算法中心、恢复驾驶、差分客户端 |
| 与 ① 关系 | Launch 已完成「库 + WorkService.init + MainService」；Home 再做「面向作业 UI 的补齐」 |
| 深挖 | [home-runtime-init-flow](../02-features/flows/home-runtime-init-flow.md) |

**两段初始化不要混：**

```text
Launch：目录/全局存储 → 语言协议型号权限 → Flavor+DB+AppContext.initRuntimeService
        （含 WorkService.init）→ 可选迁移 → 地图+MainService → 等设备 → 欢迎页 → Home

Home：  地图显示/星语 → 再等设备 → Hub 车辆安全参数 → AlgorithmCenter + Pilot 恢复 → DiffClient
```

`WorkService.init()`：读 `WORK_INFO` → 按 ID 恢复选中实体 → 绑 Track 库 → 通知轨迹 / `WorkInfoChangedEvent`。  
前后台：`onAppEnteredForeground/Background` 记当前任务应用时长。

### 2.3 ③ 作业准备（`component-work` + `core-work`）

| 项 | 说明 |
|----|------|
| 入口 | 作业 UI → `WorkService.updateSelection(...)` |
| 职责 | 选农场/田/任务/线/边界；级联清空；持久化 `WorkInfo`；切 Track 库；通知地图与 ISOBUS |
| 深挖 | [work-main-flow](../02-features/flows/work-main-flow.md) §选择 |

### 2.4 ④ 作业执行（采点 / 自动驾驶）

| 意图 | 状态 | 关键入口 |
|------|------|----------|
| 作业线 / 边界采点 | `SURVEYING` / `BOUNDARY_SURVEYING` | `startSurveySession` / `finishSurveySession...` |
| 自动驾驶 | `DRIVING` | `initPilotSession` → `startPilotDriving` → `stopPilotDriving` |
| 校准 | `CALIBRATION` | `switchCalibrationMode` |

状态互斥由 `WorkStateController` 保证。深挖：[work-main-flow](../02-features/flows/work-main-flow.md) · [work-service](../02-features/work-service.md)。

---

## 3. 关键事项何时发生（冷启动就绪对照）

> 回答「启动时到底做了啥」：下列事项**不在同一时刻**就绪。  
> **先读 3.1 时序（带步骤号）**；3.2 表只做「按事项反查步骤号」。

**标题速记（最常问）**：田块 · HUB 通道 · 激活 · 差分 · 地图。

**表内一并点名（同属 §3，勿漏查）**：

| 类别 | 步骤 | 事项 |
|------|------|------|
| 基础设施 | **T1** | DB / Flavor / Runtime（含 `WorkService` 前置） |
| 田块 | **T2** | 加载当前田/线/边界到内存（不下发 HUB） |
| 地图 | **T3 / T5 / T6 / T11** | 引擎 → 挂 View → 显示参数 → 画业务图层 |
| HUB / 设备 | **T4a～T4d** | 开串口、**Feature/组件版本**、消息中心、**外置电台**（异步） |
| 激活 | **T4e** | 云端激活状态 / 本地铭牌兜底 |
| 车辆参数 | **T8** | 车辆/安全参数 → HUB |
| 算法 / Pilot | **T9～T11** | 算法中心、模式/作业线 → HUB、恢复驾驶会话 |
| 差分 | **T12**（等电台时兼 **T4d**） | `DiffClient.start` |
| 启动后 | **T13～T15** | 实时位姿、边界点列→HUB、再选田/换线 |

> 语言 / 协议 / 型号 / 权限 / 旧数据迁移等 **Launch 门禁与旁路** 见 **§2.1**，不列入上表。  
> 细节：[device-connect-flow](../02-features/flows/device-connect-flow.md) · [launch-flow §8 激活](../02-features/flows/launch-flow.md) · [home-runtime-init-flow](../02-features/flows/home-runtime-init-flow.md) · [work-map-render-flow](../02-features/flows/work-map-render-flow.md) · [diff-rtk-flow](../02-features/flows/diff-rtk-flow.md)。

### 3.1 时序（主阅读路径，步骤号 = 下文对照键）

```text
① Launch
  T1  initAppFlavor → DB 就绪
  T2  WorkService.init()                    ★ 加载当前田块/线/边界到 selection（不下发 HUB）
  T3  AppLaunchInitializer.initMap()        ★ 地图引擎 OPF（无业务图层）
  T4  startMainService → CoreDeviceManagerService.initDevice()
        T4a initDeviceConnect               ★ 开串口 = 与 HUB/板卡通讯通道就绪
            （DeviceConnector.openSerialPort；无单独「connectHub」API）
        T4b initDeviceProfile               ★ 查硬件 / Feature / 组件版本
            DeviceProfile.init
              → hub getAgHardwareId
              → deviceGnssManager.init（按 AGType 选板卡 Wrapper：AG502/Common/Hub）
              → loadDeviceProfile
                   → getAgDeviceFeatures / getAgComponentVersions
                     （含 HUB、内置/外置陀螺、电台等 Feature/版本；走 HUB 或 LocalProfile）
                   → HubVersionCheck.init(hubVersionCode)
        T4c initMessageService              ★ 消息中心
        T4d externalRadioDeviceManager.init ★ 外置电台：异步开串口 + requeryRadio（超时约 7s）
            Hub setAutoPilotStop
        → isDeviceInitialized = true
            （注意：T4d 电台 init 异步，标志为 true 时电台可能仍在查）
  T4e 设备激活检查 checkDeviceActivated()   ★ 云端 activationStatus / 本地铭牌兜底
        已激活 或 BuildConfig.DEBUG → 欢迎页
        未激活 → LaunchState.ACTIVATION（激活页）
        ※ 常量 ENABLE_DEVICE_ACTIVATION=false 目前**未被引用**；实际是否进激活页看上面判断
      Launch 等设备成功后 →（T4e）→ 欢迎页 → Home

② Home
  T5  initView: WorkMapRenderService.load   ★ 地图挂到 View（图层可能仍空）

  initRunTime（IO，顺序固定）:
  T6  阶段1 initStarLanguage + initMap      ★ 地图显示参数（视角/天空盒等）
  T7  阶段2 waitDeviceInitialized           ★ 再等 T4 完成（约 3s）
  T8  阶段3 initDeviceParam                 ★ 车辆/安全参数 → HUB（需 T4a 已通）
  T9  阶段4 checkVersionState               ※ 仅检查 hardwareId 是否为空 → deviceIdError
                                             （不是再次向 HUB 查版本；版本已在 T4b）
      WorkAlgorithmCenter.init
      initWork:
        无 currentFieldBlock → 跳到 T12（不建 Pilot）
        有田块:
  T10   setLineBorderRoute                  ★ 边界/作业「模式」→ HUB
        算法 init（边界点进算法 / 作业线算法）
  T11   pilotService.setLine                ★ 作业线「几何」→ HUB
        → updateMap()                       ★ 田/线/边界画到地图
  T12 阶段5 initDiff                        ★ 启动差分客户端
        若差分源是外置电台 → awaitInitialized() 等 T4d 查完再 start
        （AG601+NMEA 串口输出可能 release 外置电台并关掉外置电台差分）
      appRuntimeInitialized = true
```

```mermaid
flowchart TD
    T1["T1 DB"] --> T2["T2 加载田/线/边界"]
    T2 --> T3["T3 地图引擎"]
    T3 --> T4a["T4a 开串口=通 HUB"]
    T4a --> T4b["T4b 查硬件/Feature/版本"]
    T4b --> T4c["T4c 消息中心 + 停自动驾驶"]
    T4c --> T4e["T4e 设备激活检查"]
    T4e -->|已激活或 DEBUG| T5["T5 load 地图容器"]
    T4e -->|未激活| ACT["激活页 ACTIVATION"]
    T5 --> T6["T6 地图显示配置"]
    T6 --> T7["T7 等设备"]
    T7 --> T8["T8 车辆参数→HUB"]
    T8 --> T9["T9 checkVersionState<br/>仅 ID 空检查"]
    T9 --> T9b{"有田块?"}
    T9b -->|否| T12["T12 initDiff"]
    T9b -->|是| T10["T10 模式→HUB"]
    T10 --> T11["T11 作业线→HUB + updateMap"]
    T11 --> T12
```

启动之后（不在上图主链）：

| 步骤 | 何时 | 做什么 |
|------|------|--------|
| **T13** | 设备持续出 NMEA | 实时位姿刷新地图（`MESSAGE_NMEA` → `updatePosition`） |
| **T14** | 用户「应用边界」 | 边界多边形点 → HUB（`applyBoundary` → `setBoundaryPoints`） |
| **T15** | ③ 用户再选田/换线 | `updateSelection` → 再走类似 T10～T11 |

### 3.2 按事项反查（对应 3.1 的 T 号）

| 事项 | 步骤 | 入口 | 一句话 |
|------|------|------|--------|
| DB / Flavor / Runtime | **T1** | `initAppFlavor` → `DBServiceManager` / `AppContext.initRuntimeService` | 库与运行时就绪；其后才有 T2 |
| 加载当前田块/线/边界 | **T2** | `WorkService.init` → `initializeFromPersistedInfo` | 只进内存，不下发 HUB |
| 地图引擎起来 | **T3** | `AppLaunchInitializer.initMap` | 还没有田/线图层 |
| **连接 HUB（通讯通道）** | **T4a** | `initDeviceConnect` → `openSerialPort` | 串口通即能发 Hub 指令；无独立 connectHub |
| **GNSS 板卡 Wrapper** | **T4b** | `deviceGnssManager.init(agType, boardType)` | 按机型选 AG502/Common/HubBoard，**不是另开「外置板卡」USB 连接** |
| **查询 HUB/组件版本 + Feature** | **T4b** | `loadDeviceProfile` → Features/Versions | 含外置陀螺等 Feature；旧协议走 LocalProfile |
| 消息中心 / 启动停驾 | **T4c** | `initMessageService` / `setAutoPilotStop` | 随后 `isDeviceInitialized=true`（电台可能仍在 init） |
| **外置电台连接+查询** | **T4d** | `ExternalRadioDeviceManager.init` → `requeryRadio` | 异步；串口 `/dev/ttyHSL2` 或 P300 的 `ttyS1` |
| **设备激活检查** | **T4e** | `LaunchViewModel.checkDeviceActivated` | 云端 `fetchRemoteActivateInfo`；失败则本地铭牌非空视为已激活 |
| 地图挂到界面 | **T5** | `WorkMapRenderService.load` | 容器就绪 |
| 地图显示配置 | **T6** | `HomeRunTimeInitViewModel.initMap` | 视角/主题等 |
| 等设备 | **T7** | `waitDeviceInitialized` | 等 T4 标志 |
| **车辆/安全 → HUB** | **T8** | `initDeviceParam` | 依赖 T4a 已通 |
| 设备 ID 异常检查 | **T9** | `checkVersionState` | **不查版本**；只看 hardwareId 是否空 |
| **算法中心** | **T9** | `WorkAlgorithmCenter.init` | 阶段 4；与 Pilot 恢复同段 |
| 模式 → HUB | **T10** | `setLineBorderRoute` | 作业线 or 边界模式 |
| 作业线几何 → HUB | **T11** | `pilotService.setLine` | 需有田块（及线/边界模式） |
| 田/线/边界画到图 | **T11** | `updateMap`（`initPilotSessionSync` 内） | 车辆+农具空则可能不画 |
| **开差分** | **T12** | `initDiff` | **整段 initRunTime 最后** |
| 等外置电台再开差分 | **T12** | `initDiff` → `awaitInitialized` | 仅当 RTK 源是外置电台时（等 **T4d**） |
| 实时位姿 | **T13** | NMEA 消息 | 持续 |
| 边界多边形 → HUB | **T14** | `applyBoundary` | **一般不是冷启动** |
| 再选田/换线 | **T15** | `updateSelection` | 重新下发与重绘 |

### 3.3 易混点（读代码时别反了）

| 误解 | 实际（用步骤号记） |
|------|-------------------|
| 有单独的「连接 HUB」步骤 | **T4a** 开串口即通道；后续 Hub 指令走同一通道 |
| 版本是在 Home `checkVersionState` 查的 | **版本在 T4b**；T9 只检查 hardwareId 是否为空 |
| `ENABLE_DEVICE_ACTIVATION=false` 就完全不做激活检查 | 常量**目前未使用**；设备就绪后仍会跑 **T4e** `checkDeviceActivated`；DEBUG 包因 `BuildConfig.DEBUG` 直接当已激活进欢迎页 |
| 外置电台和 HUB 同一时刻就绪 | **T4d 异步**；真正等电台在 **T12**（差分源为外置电台时） |
| 「外置板卡」另有一套启动连接 | GNSS 板卡在 **T4b** 按 AGType 选 Wrapper；外置常见的是**电台/外置 NTRIP/外置陀螺 Feature** |
| 启动加载田块 = 已下发 HUB | **T2** 只加载；作业线下发在 **T10/T11** |
| 启动一定下发边界多边形 | **T2** 只恢复选中；点列在 **T14** |
| Launch 的 `initMap` = 已画线 | **T3** 引擎；画线在 **T11** `updateMap` |
| 差分和车辆参数同时下 | 车辆 **T8**；差分 **T12**（最后） |
| 无田块也能恢复驾驶会话 | **T9b** 否 → 跳过 T10/T11，仍会到 **T12** |

### 3.4 外设对照（外置电台 / 板卡 / 其它）

| 外设 | 连接在哪 | 查询/版本在哪 | 何时真正被业务用上 |
|------|----------|---------------|-------------------|
| **HUB** | **T4a** 主串口 | **T4b** HardwareId / ComponentVersions | T8 车辆参数、T10/T11 作业线… |
| **GNSS 板卡**（机内/经 Hub） | 随 **T4a** 通道；**T4b** `DeviceGnssManager.init` 选 Wrapper | 板卡侧 `queryVersion` 等在对应 BoardWrapper；型号 Feature 在 T4b | 写差分、NMEA 等 |
| **外置 USB 电台** | **T4d** 另开电台串口 + `requeryRadio` | 同 T4d（类型/信息/版本）；`getRadioVersion()` | **T12** 差分源为外置电台时 `awaitInitialized` 再 `DiffClient.start`；设置里改差分源时也会用 |
| **外置 NTRIP**（USB 4G 等） | 不在 `initDevice` 里插电台串口 | 差分配置在库；连接在 `DiffClient.connectExternalNtrip` | **T12** `DiffClient.start` / 用户改差分源 |
| **外置车身陀螺等** | 无独立启动 connect | **T4b** Feature / 升级通道（`EXTERNAL_VEHICLE_GYRO*`） | 升级中心、标定相关；不是差分启动前置 |

> 代码里**没有**与「主 GNSS 板卡」平行的第二套「外置板卡冷启动连接」；AG502 等是机型选 Wrapper，不是再插一块 USB 板卡的启动流程。

### 3.5 深挖出口

| 主题 | 文档 |
|------|------|
| 串口连接 / Profile / 版本查询 | [device-connect-flow](../02-features/flows/device-connect-flow.md)（T4a/T4b） |
| **设备激活检查** | [launch-flow §8](../02-features/flows/launch-flow.md)（对应 **T4e**） |
| 外置电台模块 | [device-radio-external](../01-modules/device/device-radio-external.md) |
| Home 五阶段 / 等外置电台再开差分 | [home-runtime-init-flow](../02-features/flows/home-runtime-init-flow.md) · [diff-rtk-flow](../02-features/flows/diff-rtk-flow.md) |
| 地图双通道 | [work-map-render-flow](../02-features/flows/work-map-render-flow.md) |
| 设备消息 / NMEA | [common-device-message-service](../02-features/common-device-message-service.md) |
| `initPilotSession` / 选对象 | [work-service](../02-features/work-service.md) · [work-main-flow](../02-features/flows/work-main-flow.md) |

---

## 4. 横切：贯穿多段的能力（只做索引）

这些**不是**第五、第六段用户故事，而是插在 ①～④ 里的子系统。  
**启动时机对照见 §3**；子系统细节打开右侧 flow。

| 能力 | 主要落点 | 详细流程 |
|------|----------|----------|
| 三库持久化 | `DBServiceManager` | [db-track-switch-flow](../02-features/flows/db-track-switch-flow.md) |
| 设备与消息 | `CommonDeviceService`、`CoreDeviceManagerService` | [device-connect-flow](../02-features/flows/device-connect-flow.md) · [消息服务用法](../02-features/common-device-message-service.md) |
| 差分 RTK | `DiffClient` / `DiffService` | [diff-rtk-flow](../02-features/flows/diff-rtk-flow.md) |
| 车辆农具 | `VehicleContextService` | [vehicle-param-flow](../02-features/flows/vehicle-param-flow.md) |
| 作业轨迹 | `WorkTrackManager` | [work-track-flow](../02-features/flows/work-track-flow.md) |
| 地图渲染 | `WorkMapRenderService` / `WorkMapDisplayController` | [work-map-render-flow](../02-features/flows/work-map-render-flow.md) |
| 页面路由 | `PageRoute` | [page-route-flow](../02-features/flows/page-route-flow.md) |
| ISOBUS | `ISOBUSLoader`、`IsobusTcWorkController` | [isobus-tc-flow](../02-features/flows/isobus-tc-flow.md) |
| 语言/主题 | `AppComponentConfig`、全局事件 | [language-theme-flow](../02-features/flows/language-theme-flow.md) |
| 渠道能力 / Feature | `AppFlavorService`、`DeviceProfile` | [capability-feature-flow](../02-features/flows/capability-feature-flow.md) |
| 上云 | `CloudService`、`*CloudManager` | [cloud-flow](../02-features/flows/cloud-flow.md) |
| 工厂模式 | `AppLaunchInitializer.initFactory` | [factory-mode-flow](../02-features/flows/factory-mode-flow.md) |
| 全局设置 | `AppGlobalDataManager` / `AppGlobalSettingKey` | 语言、型号、WorkInfo、导航模型等 |

完整流程清单：[flows/README](../02-features/flows/README.md)。

---

## 5. 关键类速查（按主线阶段）

| 阶段 | 类 | 模块 |
|------|----|------|
| ① 启动状态机 | `com.sinognss.ag.launch.LaunchViewModel` | `app` |
| ① 启动初始化 | `com.sinognss.ag.init.AppLaunchInitializer` | `app` |
| ① 迁移旁路 | `LaunchLegacyMigrationManager` + `LegacyMigrationCoordinator` | `app` |
| 运行时聚合 | `com.sinognss.ag.core.app.AppContext` | `core-app` |
| ② 主壳 | `com.sino.component.home.container.HomeContainerActivity` | `component-home` |
| ② Home 运行时 | `HomeRunTimeInitViewModel` | `component-home` |
| ③④ 作业门面 | `com.sinognss.ag.core.work.service.WorkService` | `core-work` |
| ④ 驾驶生命周期 | `WorkPilotLifecycleManager` | `core-work` |
| ④ 采点会话 | `WorkSurveySessionManager` | `core-work` |

---

## 6. 排查：先定「卡在哪一段」

| 现象 | 先定位到 |
|------|----------|
| 卡在语言/协议/权限/型号 | ① Launch → [launch-flow](../02-features/flows/launch-flow.md) |
| 卡在 Loading、进不了欢迎页 | ① `DEVICE_INITIALIZING` / 设备等待 / Flavor |
| 弹迁移后无法继续 | ① [legacy-migration-flow](../02-features/flows/legacy-migration-flow.md) |
| 进 Home 但参数/差分未好、开车灰、地图空 | ② [home-runtime-init-flow](../02-features/flows/home-runtime-init-flow.md)；对照 **§3**；③ 是否已选田/线 |
| 重启后选中丢失 | `WorkInfo` / `WorkService.init`（§3 加载行） |
| 重启后 HUB 无线/无边界点 | §3：作业线看 `initPilotSession.setLine`；边界多边形看是否走过 `applyBoundary` |
| 采点或驾驶互斥报错 | ④ `WorkState` → [work-main-flow](../02-features/flows/work-main-flow.md) |
| 差分无数据 | ② `initDiff`（§3 阶段5）+ [diff-rtk-flow](../02-features/flows/diff-rtk-flow.md) |
| 地图容器有、无线无边界 | §3：引擎/`load` vs `updateMap`；车辆农具是否为空 |
| 轨迹不显示 / 串库 | [db-track-switch-flow](../02-features/flows/db-track-switch-flow.md) |
| 路由打不开页 | [page-route-flow](../02-features/flows/page-route-flow.md) |

其它出口：分层/模块 → [架构](./project-architecture.md) · [模块地图](./module-map.md)；能力清单 → [capability](../02-features/capability-and-device-feature.md)。

---

## 7. 维护约定

1. **总览保持短**：段落边界 + **§3 时机表** + 索引；完整状态表放在 `flows/*`。  
2. 新增横切大流程：先在 **§4** 加一行 → 再写 `02-features/flows/*` → 更新 [flows/README](../02-features/flows/README.md)。  
3. 启动相关「谁先谁后」变更：优先改 **§3**，再改 home-runtime-init / 对应 flow。  
4. 与代码冲突时，以 `LaunchViewModel` / `HomeRunTimeInitViewModel` / 对应实现为准并回写本文。
