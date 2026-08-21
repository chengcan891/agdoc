# 渠道能力与 HUB Feature 加载流程

> 对应代码：`AppFlavorService`、`DeviceProfile`、`CommonBoardWrapper`  
> 使用清单（每项谁读、不支持怎么处理）：[capability-and-device-feature.md](../capability-and-device-feature.md)  
> 上游：[启动流程](./launch-flow.md)、[设备连接](./device-connect-flow.md)

## 1. 目标

说明两套开关**何时写入、何时被读**，以及单北斗在直连板卡上的下发时机。

## 2. 角色

| 类 | 职责 |
|----|------|
| `IAppFlavorInitService` | 渠道 SPI：`appFlavor`、`getSupportAppCapability(regionCode)` |
| `AppFlavorService` | 内存能力表；`isSupport` / `setSupport` |
| `AppLaunchInitializer` | 型号确定后 `init(agType, padType, regionCode)` |
| `DeviceProfile` | 拉 HUB 硬件码 + Feature + 版本 |
| `LocalProfileDeviceQuery` | HUB 新协议不可用时的本地拼装 |
| `DeviceGnssManager` | 按 AGType 选板卡 Wrapper，再 `initBoardType` |
| `Board.setTargetBdsOnly` | 直连板卡把 `AppCapability.BDS` 写成天硕指令 |

## 3. 总时序

```mermaid
sequenceDiagram
    participant L as LaunchViewModel
    participant F as AppFlavorService
    participant SPI as IAppFlavorInitService
    participant A as AppLaunchInitializer
    participant C as CoreDeviceManagerService
    participant P as DeviceProfile
    participant H as HubCmdService
    participant G as DeviceGnssManager

    L->>F: 首次访问 appFlavor
    F->>SPI: ServiceLoader 加载
    L->>F: initCapabilities(regionCode)
    SPI-->>F: Map AppCapability→Boolean

    L->>A: initAppFlavor（型号已选）
    A->>F: init(agType, padType, regionCode)

    A->>C: MainService → initDevice
    C->>P: init(agType)
    P->>H: getAgHardwareId
    alt 有硬件码
        P->>H: getAgDeviceFeatures
        H-->>P: id:status 列表
    else 无硬件码
        P->>P: LocalProfileDeviceQuery 本地拼装
    end
    C->>G: init(agType, GNSS_MODEL)
    G->>G: initBoardType
    Note over G: 仅 AG601/AG501ProS 读 AppCapability.BDS
```

## 4. App 能力加载

```mermaid
flowchart TD
    S["startLaunch"] --> SPI["lazy 加载 IAppFlavorInitService"]
    SPI --> BDS{"appFlavor == BDS?"}
    BDS -->|是| LOCK["语言 zh + REGION_CODE=CN"]
    BDS -->|否| READ["读已存 REGION_CODE"]
    LOCK --> CAP["initAppFlavorCapabilities"]
    READ --> CAP
    CAP --> MAP["写入 appCapabilityMap"]

    M["型号确定 initAppFlavor"] --> INIT["init(agType, padType, regionCode)"]
    INIT --> MAP

    HOME["Home initDiff / 模拟模式"] --> DIFF["仅改写 DIFF"]
    DIFF --> MAP
```

要点：

- `regionCode` 来自 `AppGlobalSettingKey.REGION_CODE`，不是 HUB。  
- BDS 渠道会覆盖用户地区。  
- 设置页改地区**不会**再刷能力表。  
- `getCapabilitySupport()` 三态：`true` / `false` / `null`；`isSupport()` 把 `null` 收成 `false`。  
- 板卡单北斗配置必须用 `getCapabilitySupport()`，才能在 `null` 时 skip。

## 5. HUB Feature 加载

```mermaid
flowchart TD
    I["DeviceProfile.init(agType)"] --> HW["getAgHardwareId"]
    HW --> OK{"hardwareResult != null?"}
    OK -->|是| NEW["新协议"]
    OK -->|否| OLD["LocalProfileDeviceQuery"]

    NEW --> FEAT["getAgDeviceFeatures"]
    FEAT --> DEC["DeviceFeaturesDecoder<br/>id:status"]
    DEC --> CREATE["MessageDeviceFeatures.createFeature"]
    CREATE --> MAP["deviceFeatureMap"]

    NEW --> EVT["监听 EVENT_ID_DEVICE_FEATURE_CHANGED"]
    EVT --> FEAT

    OLD --> LOCAL["按 AGType / EquipmentBean 拼 Feature"]
    LOCAL --> MAP

    MAP --> USE["业务 getFeatureInfo"]
```

旧协议里写死/推断的值（与 HUB 真值可能不一致）：

| Feature | 旧协议取值 |
|---------|------------|
| 蓝牙 | `UNSUPPORTED` |
| DBD | `ALL_SYSTEM` |
| 天线 | AG501Pro=`DUAL`，其它=`SINGLE` |
| 通讯协议 | `0` |
| 前轮陀螺升级 | `UNSUPPORTED` |
| AG502 车身陀螺升级 | `UNSUPPORTED` |

## 6. 单北斗下发（仅直连板卡）

```mermaid
flowchart TD
    INIT["DeviceGnssManager.init"] --> W{"agType"}
    W -->|AG601 / AG501ProS| CB["CommonBoardWrapper"]
    W -->|AG502| A5["AG502BoardWrapper.initBoardType 空"]
    W -->|其它| HB["HubBoardWrapper.initBoardType 空"]

    CB --> READ["getCapabilitySupport(BDS)"]
    READ -->|null| SKIP["日志 skip，不改板卡"]
    READ -->|true/false| SET["board.setTargetBdsOnly"]
    SET --> TYPE["board.initBoardType"]
    TYPE --> CMD{"天硕?"}
    CMD -->|否| NOP["BoardInfo.initBdsOnly 默认空"]
    CMD -->|是| Q["factoryset BDSonly 查询"]
    Q -->|失败/已一致| SKIP2["skip"]
    Q -->|需切换| WRT["enable/disable + saveconfig + reset"]
    WRT --> V["最多 3 次回读确认"]
```

## 7. 运行时谁在读

```mermaid
flowchart LR
    subgraph APP["AppCapability.isSupport"]
        ISO[ISO_BUS]
        SUB[CN_NAV_SUBSIDY]
        LANG[SELECT_LANGUAGE / REGION]
        CLOUD[ACCESS_CLOUD]
        LW[LUO_WANG]
        OS[OVER_SEA]
        DIFF[DIFF]
        BDS[BDS]
    end

    ISO --> UI1["主页 / 农具 / 路由 / 调试 Tab"]
    SUB --> UI2["补贴页 + 大田云"]
    LANG --> UI3["启动页 / 设置灰掉"]
    CLOUD --> UI4["USB 模式 / 云同步"]
    LW --> UI5["默认单位 / 一键固定"]
    OS --> UI6["4G 网络设置"]
    DIFF --> UI7["差分客户端启停"]
    BDS --> UI8["状态栏 + 天硕 BDSonly"]

    subgraph FEAT["DeviceProfile.getFeatureInfo"]
        GNSS[GNSS_MODEL]
        MOT[MOTOR_MODEL]
        GY[车身陀螺]
        RAD[RADIO]
        UP[陀螺 UPDATE_TYPE]
        PROTO[COMMUNICATION_PROTOCOL]
    end

    GNSS --> D1["板卡初始化 / PPP 公司"]
    MOT --> D2["系统参数 / KY 固件"]
    GY --> D3["升级拦截 + mid"]
    RAD --> D4["作业电台 / 混合电台"]
    UP --> D5["CAN vs Hub 升级"]
    PROTO --> D6["用户信息展示"]
```

未画出的 Feature（DBD、蓝牙、天线、前轮角传、GNSS/电机/前轮/电台升级方式）只进 Profile 和调试页。

## 8. 失败与不可达

| 情况 | 行为 |
|------|------|
| SPI 找不到 `IAppFlavorInitService` | `AppFlavorService` 抛 `IllegalStateException` |
| HUB 硬件码为空 | 整份 Feature 走旧协议本地拼装 |
| HUB Feature 某 id 缺失 | map 无该项，`getFeatureInfo==null` |
| 天硕 BDSonly 查询失败 | 不改板卡 |
| 走 Hub/AG502 Wrapper | 即使 `AppCapability.BDS=true` 也不下发 |
| 改地区后不重启 | 能力表保持启动时的 map |

## 9. 相关文件

| 步骤 | 文件 |
|------|------|
| 渠道加载 | `AppFlavorService.kt`、`AutoServiceLoadUtils.kt` |
| 启动写入 | `LaunchViewModel.kt`、`AppLaunchInitializer.kt` |
| HUB 拉取 | `DeviceProfile.kt`、`DeviceHubCmdServiceImpl.getAgDeviceFeatures` |
| 解析 | `DeviceFeaturesDecoder.kt`、`MessageDeviceFeatures.kt` |
| 板卡 | `DeviceGnssManager.kt`、`CommonBoardWrapper.kt`、`TianShuoBoardInfo.kt` |
