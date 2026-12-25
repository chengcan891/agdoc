# 软件特性、Hub 特性与报文特性加载流程

> 对应代码：`AppFlavorService`、`AppCapabilityUpdater`、`DeviceProfile`、`HubCapabilityManager`  
> 使用清单（每项谁读、不支持怎么处理）：[capability-and-device-feature.md](../capability-and-device-feature.md)  
> 上游：[启动流程](./launch-flow.md)、[设备连接](./device-connect-flow.md)

## 1. 目标

说明三套开关**何时写入、何时被读**：

1. 软件特性 `AppCapability`
2. Hub 特性 `DeviceFeature`
3. 设备报文特性 `HubCapability`

## 2. 角色

| 类 | 职责 |
|----|------|
| `IAppFlavorCapabilityService` | 渠道 SPI：渠道标识、渠道能力默认值 |
| `AppFlavorService` | 软件特性内存表；渠道值与运行期值合并 |
| `AppCapabilityUpdater` | 按平板、板卡、地区、语言重算可动态变化的软件特性 |
| `DeviceProfile` | 拉 Hub 硬件码、Hub 特性、组件版本；计算修正后板卡 |
| `DeviceProfileFormat` | 国内单北斗套装的板卡型号修正与显示名 |
| `HubCapabilityManager` | 按 Hub 版本切换命令服务，并查询报文特性 |
| `DeviceHubCmdServiceImpl6002` | 发送 6071，解析 6070 |
| `CommonBoardWrapper` | 直连板卡初始化时读取当前 `ONLY_BDS` |

## 3. 总时序

```mermaid
sequenceDiagram
    participant L as Launch / AppLaunchInitializer
    participant F as AppFlavorService
    participant U as AppCapabilityUpdater
    participant M as MainService
    participant P as DeviceProfile
    participant H as HubCmdService
    participant C as HubCapabilityManager
    participant G as DeviceGnssManager

    L->>F: initFlavorCapabilities()
    F-->>F: 写入渠道默认值<br/>ISO_BUS 在未知平板前保持关闭

    L->>U: 应用已保存语言后 updateLWCapability()

    M->>P: initDevice → deviceProfile.init()
    P->>H: getAgHardwareId
    alt 有硬件码
        P->>H: 6011 getAgDeviceFeatures
        H-->>P: 6010 id:status
        P->>P: 计算 FORMATED_GNSS_MODEL
        P->>H: 6021 getAgComponentVersions
    else 无硬件码
        P->>P: hardwareResult=null，不再本地拼 Feature
    end

    M->>G: 按修正后板卡 initBoardService
    Note over G: 此时读取的 ONLY_BDS 可能仍是渠道默认值

    M->>C: updateCapability(Hub versionCode)
    C->>H: 切换命令实现
    C->>H: 6071 queryMessageCapabilities
    H-->>C: 6070 id:0/1

    M->>U: updateCapabilityByCurrentPadDevice()
    U->>F: 重算 APN / 星语 / ISO_BUS / ONLY_BDS / 补贴 / 罗网
```

## 4. 软件特性加载

```mermaid
flowchart TD
    S["initSystem"] --> INIT["initFlavorCapabilities"]
    INIT --> MAP["appCapabilityMap"]

    LAUNCH["LaunchActivity 应用语言"] --> LW["updateLWCapability"]
    SETLANG["设置中改语言"] --> LW
    SETREG["设置中改地区"] --> RG["updateCapabilityByRegion"]
    LW --> MAP
    RG --> LW

    DEV["MainService: initDevice 之后"] --> PAD["updateCapabilityByCurrentPadDevice"]
    PAD --> MAP
```

要点：

- 软件特性的第一次写入发生在 `AppLaunchInitializer.initSystem()`，早于选型号和连设备。
- `ISO_BUS` 在平板能力确认前保持关闭，避免不支持的平板误开。
- `SUPPORT_SET_APN`、`SUPPORT_STAR_LANGUAGE` 不在渠道初始化里赋值，要等设备初始化后的平板重算。
- `ONLY_BDS` 先落渠道默认值；设备连上后再用板卡、`DBD`、平板区域重算。
- 改地区会重算补贴和罗网；改语言会重算罗网。这两处都会更新软件特性表。
- `isSupport()` 只有 true / false。map 里没有的项视为 false。

## 5. Hub 特性加载

```mermaid
flowchart TD
    I["DeviceProfile.init"] --> HW["getAgHardwareId"]
    HW --> OK{"hardwareResult != null?"}
    OK -->|是| FEAT["6011 getAgDeviceFeatures"]
    OK -->|否| EMPTY["不加载 Feature / 版本"]

    FEAT --> DEC["DeviceFeaturesDecoder 解析 id:status"]
    DEC --> CREATE["MessageDeviceFeatures.createFeature"]
    CREATE --> MAP["deviceFeatureMap"]
    MAP --> FMT["GNSS_MODEL + DBD → FORMATED_GNSS_MODEL"]

    FEAT --> VER["6021 组件版本"]
    MAP --> EVT["监听 EVENT_ID_DEVICE_FEATURE_CHANGED"]
    EVT --> FEAT
    EVT --> VER

    FMT --> USE["业务 getFeatureInfo"]
```

要点：

- 没有硬件码时，当前实现不再走旧的 `LocalProfileDeviceQuery`。
- Hub 通知特性变化后，会同时重拉特性和组件版本。
- `FORMATED_GNSS_MODEL` 只在本地计算，Hub 不会上报 `10001`。
- 诊断页「刷新」会发 `EVENT_ID_DEVICE_FEATURE_CHANGED`，然后重绘 Hub 特性和版本；软件特性页签是当场读 `AppCapability`。

## 6. 报文特性加载

```mermaid
flowchart TD
    INIT["initDevice / reloadDeviceProfile"] --> VER["读取 HUB_VERSION.versionCode，缺省 0"]
    VER --> SEL["选择最高可达的 HubCapabilityVersion"]
    SEL --> SVC["updateServiceCapability 切换命令实现"]
    SVC --> Q["queryMessageCapabilities"]
    Q --> V0{"当前实现支持 6071?"}
    V0 -->|否，V0| EMPTY["返回空 map，支持集为空"]
    V0 -->|是，6002+| ASK["6071 查询全部已定义报文特性"]
    ASK --> OK{"6070 解析成功?"}
    OK -->|否| FAIL["支持集保持空"]
    OK -->|是| SET["status==1 的项进入 supportedCapabilities"]
```

要点：

- 版本门槛是 Hub **固件版本号**，不是 Hub 特性 `[100] 通讯协议`。
- `6002_000` 起才真正发 6071。`6010_000` 目前复用 6002 实现。
- 查询必须在 IO 线程，因为它会同步等待 Hub 应答。`MainService` 的 `initDevice` 已在 IO 协程中。
- 查询失败或旧固件时，`LOG_UPLOAD`、`STEER_READY` 都视为不支持。

## 7. 单北斗相关读取

```mermaid
flowchart TD
    DBD["Hub DBD"] --> FMT["FORMATED_GNSS_MODEL"]
    RAW["Hub GNSS_MODEL"] --> FMT
    FMT --> BOARD["initBoardService 选板卡"]
    FMT --> ONLY["运行期计算 ONLY_BDS"]
    DBD --> ONLY
    PAD["平板区域"] --> ONLY
    ONLY --> UI["状态栏 / 用户信息显示名"]
    ONLY --> INITB["板卡 init(board, onlyBDS)"]
```

`AppInitExecutor.initDiff` 仍读取原始 `GNSS_MODEL` 判断是否天硕板卡。PPP 公司参数读取的是修正后的 `FORMATED_GNSS_MODEL`。

## 8. 运行时谁在读

```mermaid
flowchart LR
    subgraph APP["AppCapability.isSupport"]
        ISO[ISO_BUS]
        SUB[CN_NAV_SUBSIDY]
        LANG[SELECT_LANGUAGE / REGION]
        CLOUD[ACCESS_CLOUD]
        LW[LUO_WANG]
        BDS[ONLY_BDS]
        APN[SUPPORT_SET_APN]
        STAR[SUPPORT_STAR_LANGUAGE]
        ACT[DEVICE_ACTIVATION / AUTO_AG_TYPE / USER_PROFILE_TAB]
    end

    ISO --> UI1["主页 / 农具 / 路由 / 调试 Tab"]
    SUB --> UI2["补贴页 + 大田云"]
    LANG --> UI3["启动页 / 设置灰掉"]
    CLOUD --> UI4["USB 模式 / 云同步"]
    LW --> UI5["罗网差分 / 到期提醒"]
    BDS --> UI6["状态栏 / 板卡显示 / 帮助页"]
    APN --> UI7["移动网络 APN"]
    STAR --> UI8["星语设置与灯光"]
    ACT --> UI9["启动激活 / 自动型号 / 我的页签"]

    subgraph FEAT["DeviceProfile.getFeatureInfo"]
        GNSS[FORMATED_GNSS_MODEL / GNSS_MODEL]
        MOT[MOTOR_MODEL]
        GY[车身陀螺]
        RAD[RADIO]
        UP[内置陀螺 UPDATE_TYPE]
        SN[GNSS_SN]
    end

    GNSS --> D1["板卡初始化 / PPP / 固件型号"]
    MOT --> D2["系统参数 / 固件选型"]
    GY --> D3["切车校验 / 升级拦截"]
    RAD --> D4["混合电台 / 固件选型"]
    UP --> D5["CAN 直连 vs Hub 透传"]
    SN --> D6["平板 SN / 云端模块信息"]

    subgraph MSG["HubCapabilityManager"]
        LOG[LOG_UPLOAD]
        SR[STEER_READY]
    end

    LOG --> M1["调试页 Hub 日志面板与频率命令"]
    SR --> M2["SteerReady start 命令拦截"]
```

## 9. 失败与边界

| 情况 | 行为 |
|------|------|
| SPI 找不到 `IAppFlavorCapabilityService` | `AppFlavorService` 抛 `IllegalStateException` |
| Hub 硬件码为空 | 不拉 Hub 特性，特性表为空 |
| Hub 特性某 id 缺失 | map 无该项，`getFeatureInfo==null` |
| 6071 失败 | 报文特性支持集为空 |
| Hub 版本低于 6002000 | 不发 6071；日志命令返回版本不支持 |
| 设备断开 `onDeviceDisconnect` | 清空 Profile 和消息缓存；报文特性要等下次 `initDevice` / `reloadDeviceProfile` 才重查 |
| 诊断页只点刷新 | 重拉 Hub 特性和版本展示，不单独重查报文特性 |

## 10. 相关文件

| 步骤 | 文件 |
|------|------|
| 渠道加载 | `AppFlavorService.kt`、`IAppFlavorCapabilityService.kt`、各渠道 `AppFlavorInit.kt` |
| 启动写入 | `AppLaunchInitializer.kt`、`LaunchActivity.kt` |
| 运行期重算 | `MainService.kt`、`AppCapabilityUpdater.kt` |
| Hub 拉取 | `DeviceProfile.kt`、`DeviceHubCmdServiceImpl.getAgDeviceFeatures` |
| 解析 | `DeviceFeaturesDecoder.kt`、`MessageDeviceFeatures.kt` |
| 板卡修正 | `DeviceProfileFormat.kt` |
| 报文特性 | `HubCapabilityManager.kt`、`DeviceHubCmdServiceImpl6002.kt`、`MessageCapabilitiesDecoder.kt` |
| 板卡初始化 | `CommonDeviceService.kt`、`CommonBoardWrapper.kt` |
