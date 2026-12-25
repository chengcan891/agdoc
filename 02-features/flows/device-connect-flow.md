# 设备连接与消息中心流程

> 对应代码：`MainService`、`CoreDeviceManagerService`、`CommonDeviceService`、`DeviceMessageCenter`  
> 上游：[启动流程](./launch-flow.md) `startMainService`  
> 下游消费：算法 / 轨迹 / 差分 GGA / 驾驶 Hub 指令  
> 并行上云：[上云流程](./cloud-flow.md)（`MainService` 内与 `initDevice` 并行）

## 1. 目标

说明设备串口如何建立、消息如何解码分发，以及 Launch/Home 如何等待 `isDeviceInitialized`。

## 2. 角色

| 类 | 职责 |
|----|------|
| `MainService` | 进程级服务：触发 `initDevice`、云/U 盘/蓝牙、解码器启动 |
| `CoreDeviceManagerService` | 设备初始化编排；暴露 `isDeviceInitialized` |
| `CommonDeviceService` | 连接、Profile、GNSS、Hub、消息服务门面 |
| `DeviceMessageCenter` | 注册解码器，IO 协程分发 |
| `CommonDeviceMessageService` | sticky 缓存 + 业务 Listener |
| `MessageDecoderHandler` | 原始字节写入解码管线 |
| `CommunicationManager` | 通讯层注册 RawData 监听 |

## 3. 初始化总流程

```mermaid
flowchart TD
    L(["Launch startMainService"]) --> M["MainService.onCreate"]
    M --> IO["IO 协程 CoreDeviceManagerService.initDevice"]
    M --> PARA["并行：云 / U盘 / 蓝牙 / MessageDecoderHandler.start / NMEA 监听"]

    IO --> C1["CommonDeviceService.initDeviceConnect(agType)"]
    C1 -->|失败| F["isDeviceInitialized=false<br/>return false"]
    C1 -->|成功| C2["initDeviceProfile(agType)<br/>getAgHardwareId + Features + ComponentVersions<br/>HubVersionCheck.init"]
    C2 --> C3["deviceGnssManager.setGnssInfo"]
    C3 --> C4["initMessageService<br/>创建 DeviceMessageCenter"]
    C4 --> C5["externalRadioDeviceManager.init（异步）<br/>开电台串口 + requeryRadio"]
    C5 --> C6["Hub setAutoPilotStop"]
    C6 --> OK["isDeviceInitialized=true<br/>（不等待电台查完）"]
```

要点（与 [main-flows §3](../../00-overview/main-flows.md) **T4a/T4b/T4d** 对齐）：

- **连接 HUB**：`initDeviceConnect` 开串口即通讯通道，无单独 `connectHub`。  
- **查特性与版本**：`DeviceProfile.init` 在拿到硬件码后拉 Hub 特性 `6011/6010` 和组件版本；随后按 Hub 版本查询报文特性 `6071/6070`。无硬件码时当前不再本地拼 Feature。三套开关见 [capability-feature-flow](./capability-feature-flow.md)。  
- **外置电台**：`initDevice` 末尾 **异步** `externalRadioDeviceManager.init()`（开电台串口 + `requeryRadio`，超时约 7s）；`isDeviceInitialized=true` **不等待**电台查完。Home `initDiff` 在差分源为外置电台时再 `awaitInitialized()`。  
- **GNSS 板卡**：`deviceGnssManager.init` 按 AGType 选 Wrapper，不是第二套「外置板卡」冷启动连接。  
- Home 的 `checkVersionState` **不再查版本**，只检查 hardwareId 是否为空。

外设时机总表见 [main-flows §3.4](../../00-overview/main-flows.md)。

Launch 侧等待：约 `20 × 500ms`。  
Home 侧等待：约 `6 × 500ms`（仅用于决定是否下发车辆参数）。

## 4. 消息总线

```mermaid
flowchart LR
    PORT["串口 RawData"] --> CM["CommunicationManager"]
    CM --> DEC["MessageDecoderHandler.write"]
    DEC --> DMC["DeviceMessageCenter<br/>各 Decoder"]
    DMC --> MSG["CommonDeviceMessageService.postMessage"]
    MSG --> L1["WorkAlgorithmCenter<br/>NMEA→地图/算法"]
    MSG --> L2["WorkTrackRealtimeInput<br/>轨迹点"]
    MSG --> L3["NtripDiffClient<br/>GGA 上传"]
    MSG --> L4["其它 sticky Listener"]
```

要点：

- `DeviceMessageCenter` 在 IO 线程分发，Listener 内避免阻塞 UI  
- sticky：后注册者可拿到最近一条同类消息  
- Hub 回包在 `CommonHubCmdSender.isSendingMessage` 时可能被忽略，防止误触发自动驾驶状态

**业务如何订阅 / 取缓存 / 事件表 / 消费者清单**：见专文  
→ [CommonDeviceMessageService 用法](../common-device-message-service.md)

### 4.1 用法摘要（细节见专文）

```text
入口：CommonDeviceService.instance.messageService

订阅：addMessageListener(event, sticky=true) { ... }
注销：removeMessageListener(event, listener)
缓存：getMessage<T>(event) / getMessage(event, default)
```

初始化：`CoreDeviceManagerService.initDevice` → `CommonDeviceService.initMessageService()` → `messageService.init()`。  
高频事件：`MESSAGE_NMEA`、`MESSAGE_GPGGA_STANDARD`、`MESSAGE_EQUIPMENT`、`MESSAGE_AG_DEVICE_EVENT_STATUS`。

## 5. 与业务的交界

| 业务 | 依赖的设备能力 |
|------|----------------|
| 差分写板卡 | `deviceGnssManager.writeBoardData` |
| 驾驶会话 | Hub `setLineBorderRoute` / `startAutoPilot` 等 |
| 车辆参数 | Hub `setTractorInfo` / 跟踪参数 / 高级参数 |
| 轨迹 / 地图 | `MESSAGE_NMEA` 实时流 |
| ISOBUS GNSS | `AgIsoGNSSService.start`（Home 初始化后） |

## 6. 销毁与生命周期注意

| 点 | 说明 |
|----|------|
| `MainService.onDestroy` | 可能 `System.exit(0)`，行为激进，排查「进程突然退出」时注意 |
| 每次启动停自动驾驶 | `initDevice` 末尾强制 `setAutoPilotStop` |
| 未初始化访问 | Launch/Home 轮询 `isDeviceInitialized`；业务勿假设永远就绪 |

## 7. 失败与排查

| 现象 | 先查 |
|------|------|
| Launch 设备初始化失败 | 串口权限；`initDeviceConnect`；型号 Flavor |
| Home 参数 Toast 失败 | 设备未就绪就下发；Hub 无响应 |
| 无 NMEA | 消息中心是否 init；解码器；串口数据 |
| 开车指令无回包 | Hub 发送中标志；板卡连接 |
| 外置电台不可用 | `padType.supportExternalSerialRadio`；`externalRadioDeviceManager.init` |

## 8. 关键文件

| 路径 | 说明 |
|------|------|
| `app/.../MainService.kt` | 服务入口 |
| `core/core-device/.../CoreDeviceManagerService.kt` | 编排 |
| `device/device-common/.../CommonDeviceService.kt` | 设备门面 |
| `device/device-common/.../message/DeviceMessageCenter.kt` | 解码分发 |
| `device/device-common/.../message/CommonDeviceMessageService.kt` | 消息服务（用法专文见下） |
| `app/.../launch/LaunchViewModel.kt` | `waitDeviceInitialized` |
| `component-home/.../HomeRunTimeInitViewModel.kt` | Home 侧等待 |

**专文**：[CommonDeviceMessageService 用法](../common-device-message-service.md) — API、sticky、事件表、消费者、排查。
