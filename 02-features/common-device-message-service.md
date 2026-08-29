# CommonDeviceMessageService（设备消息服务）

> 对应代码：`device/device-common/.../message/CommonDeviceMessageService.kt`  
> 解码分发：`DeviceMessageCenter`  
> 整条连接时序：[设备连接与消息中心流程](./flows/device-connect-flow.md)  
> 门面入口：`CommonDeviceService.instance.messageService`

本文回答：**业务侧怎么订阅 / 取缓存 / 注意线程**；总线从串口到 `postMessage` 的链路见 device-connect-flow §4。

## 1. 一句话定位

| 类 | 层 | 职责 |
|----|-----|------|
| `DeviceMessageCenter` | L3 | 注册 Decoder，IO 协程解码，回调上层 |
| `CommonDeviceMessageService` | L3 门面 | **按事件类型**做 sticky 缓存 + Listener 扇出 |
| `CommonDeviceService.messageService` | 设备总门面字段 | 业务统一从此取服务 |

不是 FlowBus：只承载**设备解码后的强类型事件**（`DeviceMessageEvent`），不承载 UI 跨页业务事件。

## 2. 生命周期

```text
CoreDeviceManagerService.initDevice
  → CommonDeviceService.initMessageService()
  → messageService.init()
       → new DeviceMessageCenter + center.init()
       → center.setMessageListener { type, msg -> postMessage(type, msg) }
```

- **必须在设备初始化成功路径里 init**；未 init 时不要假设 Listener / `getMessage` 有数据。  
- `release()` 会释放 `DeviceMessageCenter`；正常进程内由设备栈管理，业务一般只 `add`/`remove` Listener。  
- 访问入口始终：

```kotlin
CommonDeviceService.instance.messageService
```

## 3. API 用法

### 3.1 订阅（推荐实时流）

```kotlin
val listener = DeviceMessageListener<RealNmeaInfoBean> { nmea ->
    // 处理；注意可能在 IO 线程回调，改 UI 需切主线程
}

messageService.addMessageListener(
    DeviceMessageEvent.MESSAGE_NMEA,
    sticky = true,   // 默认 true
    listener = listener
)

// 生命周期结束时务必移除，避免泄漏 / 重复回调
messageService.removeMessageListener(DeviceMessageEvent.MESSAGE_NMEA, listener)
```

| 参数 | 含义 |
|------|------|
| `sticky = true`（默认） | 注册时若 `messageStore` 已有该类型最近一条，**立刻**再调一次 `onMessage` |
| `sticky = false` | 只接收注册之后的新消息 |

### 3.2 取缓存（推荐轮询 / 一次性读）

```kotlin
val nmea = messageService.getMessage<RealNmeaInfoBean>(DeviceMessageEvent.MESSAGE_NMEA)
val nmeaOrDefault = messageService.getMessage(DeviceMessageEvent.MESSAGE_NMEA, defaultBean)
```

`postMessage` 每次都会覆盖 `messageStore[event]`，故 `getMessage` 拿到的是**该类型最近一条**。

### 3.3 内部写入（一般业务不要调）

```kotlin
messageService.postMessage(event, payload)
```

正常路径由 `DeviceMessageCenter` 解码后回调触发。业务若需注入测试数据可调用，但生产路径应走解码器。

### 3.4 NMEA 辅助

| API | 作用 |
|-----|------|
| `setNmeaBeanTransformer { bean -> ... }` | 在 Center 侧变换 NMEA（可在 `init` 前后设置；未 init 时先缓存到 Service） |
| `getLastNmeaUpdateTime()` | 最近一次收到 `MESSAGE_NMEA` 的本地时间戳 |

## 4. sticky 行为示意

```text
时刻 T0：解码出 NMEA#1 → postMessage → store=NMEA#1，通知已有 Listener
时刻 T1：新 Listener 以 sticky=true 注册
         → 立刻 onMessage(NMEA#1)
         → 再挂入列表
时刻 T2：NMEA#2 → store=NMEA#2 → 通知全部 Listener（含新 Listener）
```

适合「晚于设备就绪才启动」的模块（差分客户端、轨迹输入、算法中心），避免空等第一帧。

## 5. 线程与使用约束

| 约束 | 说明 |
|------|------|
| 回调线程 | `DeviceMessageCenter` 在 **Dispatchers.IO** 协程里 `handleMessage`；Listener **不要**直接改 View |
| 勿阻塞 | Listener 内禁止长时间 IO/重计算；重活丢自己的协程/队列 |
| 成对注销 | Fragment/Service 销毁时 `removeMessageListener`，同一 listener 实例移除 |
| 类型匹配 | `DeviceMessageEvent.result` 标明 payload 类型；`getMessage`/`Listener` 泛型应对齐 |
| Hub 发送窗口 | 部分 Hub 回包在 `CommonHubCmdSender.isSendingMessage` 时可能被 Center 忽略（防误触自动驾驶状态）；见 device-connect-flow |

## 6. DeviceMessageEvent 速查

来源：`DeviceMessageEvent.kt`（以代码为准）。

| 事件 | Payload 类型 | 典型用途 |
|------|--------------|----------|
| `MESSAGE_NMEA` | `RealNmeaInfoBean` | 地图/算法/轨迹/状态栏/ISOBUS GNSS |
| `MESSAGE_GPGGA_STANDARD` | `String` | NTRIP/罗网等差分上传 GGA |
| `MESSAGE_EQUIPMENT` | `EquipmentBean` | 设备信息、Profile 拼装、轮询 |
| `MESSAGE_AG_DEVICE_EVENT_STATUS` | `DeviceEventsBean` | `DeviceProfile` 设备事件 |
| `MESSAGE_RECEIVER_VERSION` | `ReceiverVersionBean` | 接收机版本 |
| `MESSAGE_STOP_PILOT` | `Int` | 停驾相关 UI/业务 |
| `MESSAGE_STRAIGHT_LINE_AUTO_PILOT` | `Int` | 直线自动驾驶相关 |
| `MESSAGE_A_SET` / `MESSAGE_B_SET` | `WheelPointBean` | A/B 点 |
| `MESSAGE_USE_LINE` | `DiagonalHarrowUseLine` | 对角耙用线 |
| `MESSAGE_PICKING_POINT` 等 | `PickingPoint` | 采点/边界/对角耙采点 |
| `MESSAGE_HAND_PANEL_KEY` | 手操 Key | 手操面板 |
| `MESSAGE_BORDER_LIMIT` | `Boolean` | 边界限制 |
| `MESSAGE_ANTENNA_*` | Int / Boolean | 天线掉电/恢复 |
| `MESSAGE_TURN_ROUTE_POINT_LIST` | `ArrayList` | 调头路径点 |
| `MESSAGE_TEST` | `String` | 测试 |

`MESSAGE_HARDWARE_INFO` 在枚举中已注释，勿再依赖。

## 7. 主要消费者（便于跳转代码）

| 消费者 | 模块 | 事件 |
|--------|------|------|
| `WorkAlgorithmCenter` | core-work | `MESSAGE_NMEA` |
| `WorkTrackRealtimeInput` | core-work | `MESSAGE_NMEA` |
| `WorkPilotRecordController` | core-work | `MESSAGE_NMEA` |
| `NtripDiffClient` / 外置 NTRIP / 三网 / 中移等 | core-gnss | `MESSAGE_GPGGA_STANDARD` |
| `LuowangDiffClient` | core-gnss | `getMessage(MESSAGE_NMEA)` |
| `DeviceProfile` | device-common | `MESSAGE_AG_DEVICE_EVENT_STATUS` |
| `LocalProfileDeviceQuery` | device-common | `MESSAGE_EQUIPMENT` |
| `HomeWorkContainer*` / `WorkRealTimeInfoViewModel` | component-home | NMEA / STOP_PILOT 等 |
| `AgIsoGnssService` | core-isobus-data | NMEA |
| `MainService` | app | `MESSAGE_NMEA`（进程内监听） |
| `GnssAttribute` / 轮询 Task | core-app / core-device | `getMessage` 读缓存 |

## 8. 与 TempDeviceMessageListenerService

`CommonDeviceService.tempMessageListenerService` 是另一套**临时监听**封装，不要和 `messageService` 混用。常规业务优先 `messageService.addMessageListener`。

## 9. 排查清单

| 现象 | 先查 |
|------|------|
| Listener 从不回调 | `initMessageService` 是否已走；串口/解码器是否有数据 |
| 有缓存无推送 | 是否 `sticky=false` 且注册太晚；是否已 `remove` |
| UI 随机崩溃/卡顿 | Listener 是否在 IO 线程直接碰 View / 重计算 |
| 差分无 GGA | 是否订了 `MESSAGE_GPGGA_STANDARD`（不是只有 NMEA） |
| getMessage 一直 null | 设备未就绪或该事件从未 post；先等 `isDeviceInitialized` |

## 10. 相关文件

| 路径 | 说明 |
|------|------|
| `.../message/CommonDeviceMessageService.kt` | sticky + Listener |
| `.../message/DeviceMessageCenter.kt` | Decoder 注册与 IO 分发 |
| `.../message/DeviceMessageEvent.kt` | 事件枚举 |
| `.../message/DeviceMessageListener.kt` | `fun interface` |
| `.../CommonDeviceService.kt` | `messageService` / `initMessageService` |
| `core/.../CoreDeviceManagerService.kt` | 调用 init |
| [flows/device-connect-flow.md](./flows/device-connect-flow.md) | 连接与总线总流程 |
