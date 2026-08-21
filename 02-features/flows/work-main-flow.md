# 作业主流程（选择 / 采点 / 自动驾驶）

> 对应代码：`core-work` 的 `WorkService` 及 Manager；UI 主要在 `component-work` / `component-home`  
> API 细则：[WorkService](../work-service.md)  
> 前置：[主界面运行时初始化](./home-runtime-init-flow.md)

## 1. 目标

描述用户在主界面完成一次作业的**业务主链路**：

1. 选择农场 / 田块 / 任务 / 作业线 / 边界  
2. （可选）采点创建或完善作业线 / 边界  
3. 初始化驾驶会话并启停自动驾驶  

不展开每种线型算法细节；聚焦状态、调用顺序与副作用。

## 2. 核心门面与状态

```text
WorkService（单例）
├── selection   当前实体：Farm / FieldBlock / Task / WorkLine / Boundary / Material
├── runtime     WorkState + pilotWorkType + pilotService
├── WorkSelectionCoordinator
├── WorkSurveySessionManager
├── WorkPilotLifecycleManager
└── WorkStateController
```

### 2.1 `WorkState` 互斥

```text
                 startSurveySession
      IDLE ─────────────────────────► SURVEYING / BOUNDARY_SURVEYING
       │                                      │
       │ startPilotDriving                    │ finishSurveySession
       ▼                                      ▼
    DRIVING ─────────────────────────────► IDLE
       │
       │ stopPilotDriving
       ▼
      IDLE

      IDLE ◄──► CALIBRATION   （switchCalibrationMode）
```

规则（`WorkStateController`）：

- 仅 `IDLE` 可开始采点 / 启动驾驶会话  
- 仅采点态可结束采点  
- 仅 `DRIVING` 可停止驾驶  
- 驾驶中不可采点  

## 3. 流程总览

```mermaid
flowchart TD
    HOME(["Home 主界面已就绪"]) --> SEL["选择作业对象<br/>WorkService.updateSelection"]
    SEL --> SIDE["副作用：持久化 WorkInfo<br/>切换 Track 库 / 地图 / ISOBUS TC"]
    SIDE --> INTENT{"用户意图"}

    INTENT -->|创建/重测作业线或边界| SURVEY["采点流程 §5"]
    INTENT -->|自动驾驶| PILOT["驾驶流程 §6"]
    INTENT -->|改选对象| SEL

    SURVEY --> SEL
    PILOT --> SEL
```

## 4. 选择对象流程（作业准备）

### 4.1 调用链

```text
component-work 选择 UI
  → WorkService.updateSelection(farm?, fieldBlock?, task?, workLine?, fieldBoundary?)
  → WorkSelectionCoordinator.updateSelection
       ├── 级联清空下级选择
       ├── 任务切换时长 / IsobusTcWorkController.onWorkDataChanged
       ├── syncPersistedAndRefreshTrackIfNeeded（WorkInfo + Track DB）
       ├── WorkTrackManager.session.onPilotTypeChanged
       ├── 仅改任务时可能 restorePilotSessionAfterTaskSwitchIfNeeded
       └── AppGlobalEvent.WorkInfoChangedEvent
```

### 4.2 级联规则

| 变更 | 清空 |
|------|------|
| 换农场 | 田块、任务、作业线、边界 |
| 换田块 | 任务、作业线、边界 |
| 仅换任务 | **不清空**作业线；若仍有线则尝试重建 Pilot 会话 |
| 换线 / 边界 | 按参数写入；上级未变则保留上级 |

设置 `currentFieldBlock` 时还会同步地图基点（见 WorkService / selection 实现）。

### 4.3 持久化与轨迹库

| 项 | 说明 |
|----|------|
| 持久化 | `WorkInfo`（farmId / fieldBlockId / taskId / workLineId / fieldBorderId）→ 全局设置 |
| Track | 按田块切换 `DBServiceManager.setTrackDb`（概念上）；重启后由 `WorkService.init` 恢复 |
| 事件 | `WorkInfoChangedEvent` 通知地图、状态栏等刷新 |

### 4.4 选择流程图

```mermaid
flowchart TD
    A(["UI 选定对象"]) --> B["updateSelection"]
    B --> C{"变更级别"}
    C -->|Farm| D["清空田块及以下"]
    C -->|FieldBlock| E["清空任务/线/边界"]
    C -->|Task only| F["保留作业线<br/>必要时 re-initPilotSession"]
    C -->|WorkLine / Boundary| G["更新对应字段"]

    D --> H["任务时长 / ISOBUS"]
    E --> H
    F --> H
    G --> H
    H --> I["同步 WorkInfo + Track"]
    I --> J["WorkInfoChangedEvent"]
    J --> K(["地图与工具栏刷新"])
```

## 5. 采点流程

### 5.1 入口

| 方法 | 作用 |
|------|------|
| `startSurveySession(workLine)` | 进入 `SURVEYING` 或边界采点态 |
| `startSurveyTrack` / `stopSurveyTrack` / `switchSurveyTrackContinuous` | 地图测线轨迹控制 |
| `finishSurveySessionFromService(...)` | 异步结束采点，可恢复地图选择 |

UI 侧各线型 Survey ViewModel（直线 / 曲线 / 圆 / 对角耙等）在 `component-work`，底层统一经 `WorkSurveySessionManager` + 具体 `*SurveyService`。

### 5.2 状态与约束

```mermaid
flowchart TD
    A{"currentWorkState == IDLE?"}
    A -->|否| X(["拒绝开始采点"])
    A -->|是| B["startSurveySession"]
    B --> C["WorkState = SURVEYING<br/>或 BOUNDARY_SURVEYING"]
    C --> D["地图绘制采点轨迹<br/>drawSurveyTrack"]
    D --> E["用户完成采点"]
    E --> F["finishSurveySession..."]
    F --> G["落库作业线/边界点"]
    G --> H["WorkState = IDLE"]
    H --> I(["可选：updateSelection 选中新线"])
```

要点：

- 采点与驾驶互斥  
- 边界采点走 `BOUNDARY_SURVEYING`  
- 结束后通常回到 IDLE，再由选择/驾驶流程继续  

## 6. 自动驾驶流程

### 6.1 整体顺序

```text
（可选）switchPilotMode(WORK | BOUNDARY)
  → initPilotSession / initPilotSessionSync
  → startPilotDriving(token)
  → …作业中…
  → stopPilotDriving
```

Home 主界面开车按钮最终常落到 `HomeWorkContainerViewModel.startPilotDriving()` → `WorkService.startPilotDriving`。

### 6.2 `initPilotSession` 详细步骤

实现：`WorkPilotLifecycleManager.initPilotSession`

```mermaid
flowchart TD
    A(["initPilotSession"]) --> B{"canStartDriving?<br/>当前须 IDLE"}
    B -->|否| F1(["失败"])
    B -->|是| C{"currentFieldBlock != null?"}
    C -->|否| F1
    C -->|是| D{"非 BOUNDARY 模式<br/>是否有 currentWorkLine?"}
    D -->|否| F1
    D -->|是| E["prepareInitialPilotDirection"]
    E --> G["Hub setLineBorderRoute(pilotType)"]
    G -->|失败| F1
    G -->|成功| H{"pilotWorkType"}

    H -->|BOUNDARY| I["initBoundaryAlgorithm<br/>边界点 + 农具幅宽等"]
    H -->|WORK| J["initWorkAlgorithmWithResult(workLine)"]
    J --> K{"线型是否强制要求算法成功?"}
    K -->|是且失败| F1
    K -->|否或成功| L["PilotServiceBuilder.generatePilotService"]
    I --> L
    L --> M["pilotService.setLine(radius, workLine)"]
    M -->|失败| F1
    M -->|成功| N["runtime.pilotService = service"]
    N --> OK(["成功"])
```

强制要求算法成功的线型示例：`CURVE_2`、`FREE_TRACK`、`DIAGONAL_HARROW_2`、`CIRCULAR_MODE`（以代码 `when` 为准）。

### 6.3 `startPilotDriving` / `stopPilotDriving`

```mermaid
flowchart TD
    S(["startPilotDriving token"]) --> A{"canStartDriving?"}
    A -->|否| X(["失败"])
    A -->|是| B{"pilotService == null?"}
    B -->|是| C["先 initPilotSession"]
    C -->|失败| X
    B -->|否| D["取田块 / 边界 / 作业线"]
    C -->|成功| D
    D --> E["pilotService.startAutoPilot(...)"]
    E -->|失败| X
    E -->|成功| F["记录初始方向 + startPilotRecord"]
    F --> G["WorkState = DRIVING"]

    STOP(["stopPilotDriving"]) --> SA{"canStopDriving?"}
    SA -->|否| SX(["失败"])
    SA -->|是| SB["pilotService.stopAutoPilot"]
    SB --> SC["finishPilotRecord"]
    SC --> SD["WorkState = IDLE"]
```

`HomeWorkContainerViewModel` 额外可能：

- 轨迹录制前置检查 `canStartTrackRecord`  
- 成功后同步转弯参数到 Hub 等（与 UI 配置相关）

### 6.4 模式切换

`switchPilotMode(type)`：

- 类型未变则忽略  
- 类型变化：清空 `pilotService`，更新 `pilotWorkType`  
- 之后需重新 `initPilotSession` 才能开车  

Home 启动时 `initWork` 会按上次 `PILOT_MODE` 恢复 WORK / BOUNDARY。

### 6.5 AB 线微移（驾驶相关辅助）

委托当前 `pilotService`：

- `getLineOffset` / `moveABLine` / `transLineToCurrentPosition` / `clearMicroShift`

需已有有效 Pilot 会话。

## 7. 典型用户故事对照

### 7.1 选田 → 选线 → 开车

```text
1. 作业 UI 选农场/田块/任务/作业线
   → updateSelection → Track 切换 → 地图刷新
2. （Home 若已选田，启动时可能已 initPilotSession；换线后通常再 init）
3. 用户点自动驾驶
   → startPilotDriving(nmea.token)
4. 作业结束
   → stopPilotDriving → IDLE
```

### 7.2 新建直线作业线后开车

```text
1. 选择田块（IDLE）
2. 进入创建作业线 UI → startSurveySession
3. 采 A/B 点 → finishSurveySession → 落库 WorkLine
4. updateSelection(workLine=新建线)
5. initPilotSession → startPilotDriving
```

### 7.3 边界驾驶

```text
1. 选田块 + 边界（或边界采点完成）
2. switchPilotMode(BOUNDARY)
3. initPilotSession（走边界算法分支）
4. startPilotDriving
```

## 8. 与其它系统的联动

| 系统 | 触发点 | 行为 |
|------|--------|------|
| Track DB | 换田块 / 恢复选择 | 绑定对应轨迹库 |
| 地图 | selection / WorkState / 轨迹 | `WorkMapDisplayController` / `WorkMapRenderService` |
| ISOBUS TC | 任务变更 | `IsobusTcWorkController.onWorkDataChanged` |
| Hub | init/start Pilot | `setLineBorderRoute`、自动驾驶指令、约束 |
| 任务时长 | 任务切换 / 前后台 | `WorkTaskStateController`；`onAppEnteredForeground/Background` |
| 全局事件 | 选择变更 | `WorkInfoChangedEvent` |

## 9. 关键文件

| 路径 | 说明 |
|------|------|
| `core-work/.../WorkService.kt` | 门面 API |
| `core-work/.../WorkSelectionCoordinator.kt` | 选择与恢复 |
| `core-work/.../manager/WorkSurveySessionManager.kt` | 采点 |
| `core-work/.../manager/WorkPilotLifecycleManager.kt` | 驾驶生命周期 |
| `core-work/.../manager/WorkStateController.kt` | 状态规则 |
| `core-work/.../pilot/*` | 各线型 PilotService |
| `core-work/.../survey/*` | 各线型 SurveyService |
| `component-home/.../HomeWorkContainerViewModel.kt` | 主界面开车入口 |
| `component-work/.../workline/**` | 采点 / 选线 UI |

## 10. 排查清单

| 现象 | 先查 |
|------|------|
| 选线后地图不更新 | `WorkInfoChangedEvent`；Track 是否切换；DisplayController |
| 无法开始采点 | `WorkState` 是否非 IDLE；是否正在驾驶 |
| `initPilotSession` 失败 | 田块/线是否为空；`setLineBorderRoute`；算法是否必成 |
| 开车无反应 | `startPilotDriving` 返回值；token；轨迹录制拦截；Hub |
| 停不下来 | 是否真在 `DRIVING`；`pilotService` 是否为空 |
| 重启丢选择 | `WorkInfo` 持久化；`WorkService.init` / `initWorkInfoEntity` |
| 换任务后线消失在图上 | `restorePilotSessionAfterTaskSwitchIfNeeded` 是否执行 |

## 11. 设计要点（第一性）

1. **一个门面**：UI 不直接改 `WorkState` / 不直连 Hub 算法细节。  
2. **选择与运行分离**：IDs 持久化，实体在内存；运行态另册。  
3. **状态机前置校验**：非法跳转在 Manager 层挡掉。  
4. **副作用集中**：换选中时统一处理 Track、地图、ISOBUS、事件。  
