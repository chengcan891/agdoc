# WorkService（作业服务）

> 类：`com.sinognss.ag.core.work.service.WorkService`  
> 模块：`core/core-work`  
> 获取：`WorkService.instance`  
> **注意**：`app` 中 `com.sinognss.sf.main.WorkService` 是旧接口，勿混用。

## 1. 定位

作业域**全局单例门面**，统一管理：

| 维度 | 内容 |
|------|------|
| 作业对象选择 | 农场 / 田块 / 任务 / 作业线 / 田块边界 |
| 作业运行态 | IDLE / SURVEYING / BOUNDARY_SURVEYING / DRIVING / CALIBRATION |
| 持久化 | `WorkInfo` ID 写入全局设置 |
| 采点会话 | 测线 / 测边界起停与地图轨迹 |
| 自动驾驶 | 初始化会话、启停驾驶、模式切换、AB 线微移 |

具体逻辑委托给内部 Coordinator / Manager。

## 2. 协作结构

```text
WorkService
├── selection: WorkSelectionState
├── runtime: WorkRuntimeState
├── persisted: WorkInfoPersistedController
├── WorkSelectionCoordinator
├── WorkSurveySessionManager
├── WorkPilotLifecycleManager
├── WorkStateController
└── FieldBoundaryService（经 PilotLifecycle 暴露）
```

外部常联动：`WorkMapDisplayController` / `WorkMapRenderService`、`WorkAlgorithmCenter`、`WorkTrackManager`、`IsobusTcWorkController`、`DBServiceManager`。

## 3. 数据模型

### 3.1 WorkInfo（持久化 ID）

`farmId` / `fieldBlockId` / `taskId` / `workLineId` / `fieldBorderId`  
键：`AppGlobalSettingKey.WORK_INFO`

### 3.2 WorkSelectionState（内存实体）

`currentFarm` / `currentFieldBlock` / `currentTask` / `currentWorkLine` /  
`currentSurveyingWorkLine` / `currentBoundary` / `currentMaterial`  

设置 `currentFieldBlock` 时会同步地图基点。

### 3.3 WorkRuntimeState

| 属性 | 含义 |
|------|------|
| `currentWorkState` / `workState` | 作业状态（含 LiveData） |
| `pilotWorkType` | 作业线 / 边界等驾驶模式 |
| `pilotService` | 当前 `BasePilotService` |
| `drawSurveyTrack` | 是否绘制采点轨迹 |
| `isBorderMode` | 是否边界驾驶模式 |

### 3.4 WorkState

| 状态 | 含义 |
|------|------|
| IDLE | 空闲 |
| DRIVING | 自动驾驶中 |
| SURVEYING | 作业线采点 |
| BOUNDARY_SURVEYING | 边界采点 |
| CALIBRATION | 校准 |

**互斥规则（WorkStateController）：**

- 仅 IDLE 可开始采点 / 启动驾驶会话  
- 仅 SURVEYING / BOUNDARY_SURVEYING 可结束采点  
- 仅 DRIVING 可停止驾驶  
- 驾驶中不可采点  

## 4. API 分组

### 初始化与恢复

| 方法 | 作用 |
|------|------|
| `suspend init()` | 加载 WorkInfo 并恢复实体 |
| `suspend initWorkInfoEntity()` | 按 ID 从 DB 恢复选择态 |

启动调用点：`AppContext.initRuntimeService()`。

### 选择与清空

| 方法 | 作用 |
|------|------|
| `updateSelection(...)` | 更新农场/田块/任务/线/边界；上级变更清空下级；同步持久化与轨迹库 |
| `clearCurrentTask()` | 清空任务并暂停旧任务时长 |
| `clearCurrentWorkLine()` / `clearCurrentBoundary()` | 清空并刷新地图 |

级联：换农场清空田块及以下；换田块清空任务/线/边界。

### 前后台时长

| 方法 | 作用 |
|------|------|
| `onAppEnteredForeground()` | 开启当前任务应用时长 |
| `onAppEnteredBackground()` | 关闭时长（NonCancellable） |

### 采点

| 方法 | 作用 |
|------|------|
| `startSurveySession(workLine)` | 进入采点态 |
| `finishSurveySessionFromService(...)` | 异步结束采点，可恢复地图选择 |
| `startSurveyTrack` / `stopSurveyTrack` / `switchSurveyTrackContinuous` | 地图测线轨迹 |
| `isSurveying()` / `isBoundarySurveying()` / `isDrawSurveyTrack()` | 判断 |

### 自动驾驶

| 方法 | 作用 |
|------|------|
| `switchPilotMode(type)` | 切换 pilotWorkType，清空旧 pilotService |
| `initPilotSession()` / `initPilotSessionSync()` | 初始化驾驶会话（Sync 后会 updateMap） |
| `startPilotDriving(token)` / `stopPilotDriving()` | 启停驾驶 |
| `applyBoundarySelection(...)` | 应用边界 |
| `isPiloting()` / `isPilotServiceInitialized()` | 判断 |

`initPilotSession` 概要：校验状态与田块（非边界模式还需作业线）→ `setLineBorderRoute` → 初始化算法 → `PilotServiceBuilder` + `setLine` → 挂到 `runtime.pilotService`。

### AB 线微移

`getLineOffset()` / `moveABLine(offset)` / `transLineToCurrentPosition()` / `clearMicroShift()`  
委托 `runtime.pilotService`。

### 校准

`switchCalibrationMode(true/false)` → `CALIBRATION` / `IDLE`。

### 其他

- `workInfo`：当前持久化信息（对外只读）  
- `basePoint`：当前田块基点  

## 5. 状态流转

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

## 6. 典型调用方

| 调用方 | 用途 |
|--------|------|
| `AppContext` | `init()` |
| `WorkMapDisplayController` | 读选择态/基点刷新地图 |
| Survey 相关服务 | 起停采点轨迹 |
| `HomeWorkContainerViewModel` 等 | 读作业上下文 |
| 姿态校准 ViewModel | 校准模式 + 恢复 Pilot |
| AlgorithmExecutor / PilotService | 读 selection、basePoint |
| Track 相关 | 取 taskId / 作业上下文 |

## 7. 相关文件

| 路径 | 说明 |
|------|------|
| `.../service/WorkService.kt` | 门面 |
| `.../WorkSelectionCoordinator.kt` | 选择与恢复 |
| `.../manager/WorkSurveySessionManager.kt` | 采点 |
| `.../manager/WorkPilotLifecycleManager.kt` | 驾驶 |
| `.../manager/WorkStateController.kt` | 状态规则 |
| `.../manager/WorkTaskStateController.kt` | 任务状态与时长 |
| `.../manager/WorkInfoPersistedController.kt` | WorkInfo 存取 |
| `.../model/WorkInfo.kt` 等 | 模型 |

## 8. 设计要点

1. 门面模式，对内拆 Selection / Survey / Pilot / State  
2. 选择态（实体）与持久化（ID）分离  
3. 状态机前置校验，避免非法跳转  
4. 选中变更副作用集中：轨迹库、地图、ISOBUS、全局事件  
5. `serviceScope` 处理异步；后台落库用 NonCancellable  
