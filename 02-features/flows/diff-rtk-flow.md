# 差分 RTK 流程

> 对应代码：`core-gnss` 的 `DiffClient` / `DiffService` / `DiffChannelSelector`  
> 启动挂接：[主界面运行时初始化](./home-runtime-init-flow.md) 阶段 5  
> 写板卡依赖：[设备连接流程](./device-connect-flow.md)

## 1. 目标

说明差分源如何被选择、启动、切换，以及 RTCM/差分数据如何最终写入 GNSS 板卡。

## 2. 角色

| 类 | 职责 |
|----|------|
| `DiffClient` / `DiffClientImpl` | 门面：加载上次模式、启停、切换 NTRIP/电台/千寻等 |
| `DiffClientFactory` | 按 `GnssWorkModeType` 取具体客户端 |
| `NTripDiffClient` / `RadioDiffClient` / `ExternalRadioDiffClient` 等 | 各模式连接与收数 |
| `DiffChannelSelector` | 通道选择、可选 VD 封装、统一写出 |
| `DiffService` | `writeDiff` → `DeviceGnssManager.writeBoardData` |
| `DiffConnectStatusImpl` | 连接状态通知 UI |

## 3. 入口

| 场景 | 调用 |
|------|------|
| 开机恢复 | `HomeRunTimeInitViewModel.initDiff()` → `DiffClient.loadFromDatabase()` + `start()` |
| 设置页手动切换 | `DeviceRtkWorkModeViewModel` 等 → `connectNtrip` / 电台 API |
| 云端下发 | `MainService` 云监听 → `CloudNetDiff.apply(..., DiffClient)` |

## 4. 开机恢复流程

```mermaid
flowchart TD
    A(["Home initDiff"]) --> B["DiffChannelSelector.vdPackage<br/>按型号配置"]
    B --> C["AppCapability.DIFF<br/>Demo 模式关闭差分"]
    C --> D["外置电台 awaitInitialized<br/>失败则放弃恢复"]
    D --> E["DiffClient.loadFromDatabase<br/>读 RTK_SOURCE"]
    E --> F{"rtkSource.isOpened?"}
    F -->|否| G(["返回，不连接"])
    F -->|是| H["DiffClientFactory.getClient(type)<br/>.startCurDiffMode"]
    H -->|成功| I["DiffConnectStatus.onStarted"]
    H -->|失败| J["保留配置，不强制复位<br/>状态通知失败"]
```

`loadFromDatabase` 按 JSON `type` 反序列化为 `GnssWorkModeNTrip` / `Radio` / `LuoWang` / `QXWZ` / `ZY` / `ExternalRadio` / `ExternalNtrip` / `ExternalSerialRadio` / `BluetoothRTK` 等。

## 5. 手动切换模式（通用）

```mermaid
flowchart TD
    U(["用户选择新差分模式"]) --> P["setBackgroundConnecting(false)"]
    P --> C{"当前模式已打开?"}
    C -->|是| X["executeClose 关闭旧模式"]
    X --> S["DiffConnectStatus.onStopped"]
    C -->|否| N
    S --> N["DiffClientFactory 启动新模式"]
    N -->|成功| SAVE["更新 rtkSource<br/>RTK_SOURCE.saveDataBlock"]
    SAVE --> OK["onStarted → UI"]
    N -->|失败| FAIL(["UI 提示失败"])
```

要点：手动连接前清后台连接标记，避免与开机自动恢复竞态。

## 6. 数据写板卡链路

```mermaid
flowchart LR
    SRC["NTRIP / 外置电台 / 蓝牙等<br/>RTCM 回调"] --> CH["DiffChannelSelector.writeDiffData"]
    CH --> VD{"vdPackage?"}
    VD -->|是| PACK["VD 封装"]
    VD -->|否| RAW["原始数据"]
    PACK --> DS["DiffService.writeDiff"]
    RAW --> DS
    DS --> GNSS["DeviceGnssManager.writeBoardData"]
    GNSS --> PORT["CommonBoardWrapper<br/>board.portService.write"]
```

| 模式 | 数据路径特点 |
|------|----------------|
| NTRIP / 外置 NTRIP | 网络收 RTCM → `DiffChannelSelector` → 写板卡；并监听 GGA 上传 |
| 外置电台 / 串口电台 | 电台串口收 RTCM → 同上 |
| 内置电台 | Hub 配电台参数；RTCM 常随 Hub/板卡串口链路进入，不一定走 NTRIP 回调链 |
| 千寻 / 中移 / 落网 | 对应 SDK Client → 统一写通道 |

`DiffService.isSendDiff == false` 时可抑制写出（调试/特殊模式）。

## 7. 型号与能力分支

| 条件 | 行为 |
|------|------|
| AG601 / AG501ProS | `DiffChannelSelector.vdPackage = false` |
| Demo 模式 | `AppCapability.DIFF` 关闭，不启差分 |
| AG601 + NMEA 串口输出 | 可能 `release` 外置电台并关闭外置电台差分 |
| Pad 支持外置串口电台 | Home 阶段需等 `externalRadioDeviceManager` 初始化 |

## 8. 失败与排查

| 现象 | 先查 |
|------|------|
| 开机无差分 | `RTK_SOURCE` 是否 opened；外置电台 init；Demo；`DIFF` 能力 |
| 手动切换失败 | 旧模式是否关净；账号/主机参数；网络 |
| 有连接无固定解 | 板卡串口；`writeBoardData` 是否生效；`isSendDiff` |
| 外置电台冲突 | AG601 NMEA 输出与电台串口互斥 |
| Hub 板卡写失败 | 当前是否 `CommonBoardWrapper`（部分 Hub 封装不支持直写） |

## 9. 关键文件

| 路径 | 说明 |
|------|------|
| `core/core-gnss/.../diff/DiffClient.kt` | 门面实现 |
| `core/core-gnss/.../DiffClientFactory.kt` | 工厂 |
| `core/core-gnss/.../DiffChannelSelector.kt` | 通道写出 |
| `core/core-gnss/.../DiffService.kt` | 写板卡薄封装 |
| `core/core-gnss/.../ntrip/*`、`radio/*`、`rtkmode/*` | 各模式客户端 |
| `component-device` RTK 相关 ViewModel | 设置 UI |
| `component-home/.../HomeRunTimeInitViewModel.kt` | `initDiff` |
