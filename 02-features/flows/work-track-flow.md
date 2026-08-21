# 作业轨迹录制流程

> 对应代码：`WorkTrackManager` 及 `core-work/track` 子包  
> 依赖：[三库与 Track 切换](./db-track-switch-flow.md)、[设备消息](./device-connect-flow.md) NMEA  
> 驾驶联动：[作业主流程](./work-main-flow.md)

## 1. 目标

说明轨迹如何开录/停录、如何消费 NMEA、如何与任务切换和自动驾驶联动。

## 2. 结构

```text
WorkTrackManager
├── recording   WorkTrackRecording（开停录门面）
├── session     WorkTrackSession（任务上下文）
├── history     历史轨迹加载
└── runtime     WorkTrackRuntime + 串行 CommandDispatcher
```

实时输入：`WorkTrackRealtimeInput` 监听 `MESSAGE_NMEA` 与农具分段变化。

## 3. 开录 / 停录

```mermaid
flowchart TD
    U(["UI 手动录制 或 驾驶自动录制"]) --> C{"canStartTrackRecord?<br/>需有当前任务等"}
    C -->|否| X(["拒绝"])
    C -->|是| S["WorkTrackManager.recording.startRecord"]
    S --> Q["经 CommandDispatcher 串行入队"]
    Q --> R["WorkTrackRecordSession"]
    R --> A["面积预绑定 / 状态 PREPARING→RECORDING"]
    A --> L["WorkTrackLineService.startRecord<br/>写 Track DB + 3D 渲染"]

    NMEA(["NMEA 流"]) --> IN["WorkTrackRealtimeInput"]
    IN --> P["lineService.onTrackPoint"]
    IN --> AREA["areaController.refreshAreaSnapshot"]

    STOP(["stopRecord"]) --> SQ["队列串行"]
    SQ --> SL["lineService.stopRecord"]
    SL --> IDLE(["结束录制态"])
```

| 点 | 说明 |
|----|------|
| 无任务不可录 | `HomeWorkContainerViewModel` / `canStartTrackRecord` 拦截 |
| PREPARING | 历史未加载完时允许延迟开始 |
| 串行队列 | 所有写轨迹操作必须走 dispatcher，防竞态 |
| ISOBUS 幅宽 | 农具分段变化会刷新实时轨迹宽度 |

## 4. 任务 / 田块切换剧本

```mermaid
flowchart TD
    CH(["updateSelection 任务或田块变"]) --> P["session.prepareTaskContextSwitch"]
    P --> P1["停录 + 取消 pending"]
    P1 --> T{"田块是否变化?"}
    T -->|是| DB["DBServiceManager.setTrackDb"]
    T -->|否| OT
    DB --> OT["session.onTaskChanged"]
    OT --> H["清当前轨迹 / 重载历史 / 预热面积"]
    H --> M["地图历史层刷新"]
```

## 5. 与自动驾驶联动

| 时机 | 行为（概念） |
|------|----------------|
| 自动录制模式 + 开车成功 | `startTrackRecord` |
| 停驾 / 切手动 | `stopTrackRecord` |
| 开车前检查 | 自动录制开启时，录制条件不满足可阻断开车 |

具体开关与模式位在 `HomeWorkContainerViewModel`（如 MODE_AUTO）。

## 6. 失败与排查

| 现象 | 先查 |
|------|------|
| 点录制无反应 | 当前任务；Track DB 是否已绑定；队列是否卡死 |
| 轨迹画在错误田块 | `setTrackDb`；fieldId |
| 面积不对 | 面积控制器是否随任务重载；历史进度状态 |
| 驾驶自动录制不生效 | 录制模式；`canStartTrackRecord`；开车返回值 |
| 换任务残留线 | `prepareTaskContextSwitch` / `onTaskChanged` |

## 7. 关键文件

| 路径 | 说明 |
|------|------|
| `core-work/.../track/WorkTrackManager.kt` | 门面 |
| `core-work/.../track/controller/WorkTrackRecordController.kt` | 录制控制 |
| `core-work/.../track/controller/WorkTrackSessionCoordinator.kt` | 会话 |
| `core-work/.../track/input/WorkTrackRealtimeInput.kt` | NMEA 输入 |
| `core-work/.../track/WorkTrackLineService.kt` | 落库与线服务 |
| `component-home/.../HomeWorkContainerViewModel.kt` | UI / 驾驶联动 |
