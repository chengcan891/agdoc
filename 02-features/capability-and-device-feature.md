# App 渠道能力与 HUB 设备 Feature 使用清单

> 对应代码：`common-flavor`、`device-profile`、`device-common.DeviceProfile`  
> 加载流程：[capability-feature-flow.md](./flows/capability-feature-flow.md)  
> 设备连接：[device-connect-flow.md](./flows/device-connect-flow.md)

本文回答两件事：

1. **App 渠道能力**（`AppCapability`）在哪些界面/业务被打开或关掉。
2. **HUB 设备 Feature**（`DeviceFeatureType`）在哪些地方被读取，不支持时怎么处理。

两套数据**互不写入**。渠道能力描述「这套软件要不要某功能」；HUB Feature 描述「这台机器有什么硬件 / 当前是什么模式」。

## 1. 一眼对照

```mermaid
flowchart LR
    subgraph APP["App 渠道能力 AppCapability"]
        A1["IAppFlavorInitService"] --> A2["AppFlavorService.appCapabilityMap"]
        A2 --> A3["isSupport() / getCapabilitySupport()"]
        A3 --> A4["UI 显隐 / 云通道 / 板卡 BDSonly"]
    end

    subgraph HUB["HUB 设备画像 DeviceFeature"]
        B1["getAgHardwareId"] --> B2["getAgDeviceFeatures"]
        B2 --> B3["DeviceProfile.deviceFeatureMap"]
        B3 --> B4["升级 / 电台 / 用户信息 / 调试页"]
    end

    A4 -.->|当前无互写| B4
```

| 维度 | App 渠道能力 | HUB Device Feature |
|------|--------------|--------------------|
| 来源 | 构建渠道 SPI + `regionCode` | HUB 协议 `AG_DEVICE_FEATURES`；失败则本地拼装 |
| 语义 | 软件功能开关 | 硬件型号 / 支持状态 / 升级通道 |
| 查询 API | `AppCapability.XXX.isSupport()` | `deviceProfile.getFeatureInfo(type)` |
| 不支持 | map 无值或 `false` → `isSupport()=false` | 各枚举 `0=UNSUPPORTED`，或 map 无该 id |
| 和单北斗关系 | `AppCapability.BDS` 驱动天硕 `factoryset BDSonly` | `DeviceFeatureType.DBD` 只进画像，业务未消费 |

**使用状态图例**

| 标记 | 含义 |
|------|------|
| 已落地 | 有真实业务分支（显隐、拦截、下发、选通道） |
| 仅展示 | 只用于界面展示 / 调试页 |
| 仅存储 | 能从 HUB 解析进 Profile，无业务读取 |
| 未消费 | 枚举已定义，无 `isSupport()` 调用方 |

---

## 2. App 渠道能力使用表

来源：`com.sinognss.ag.flavor.AppCapability`  
查询：`AppCapability.isSupport()` → `AppFlavorService.isCapabilitySupport()`（`null` 当 `false`）。

| 能力 | ID | 状态 | 不支持时 | 程序中的使用 |
|------|----|------|----------|--------------|
| `ISO_BUS` | 100 | 已落地 | 隐藏入口、路由拒绝 | 主页 ISOBUS 面板/信息区；农具控制类型 ISOBUS 项；工作页 VT；自检/调试 ISOBUS Tab；`IsobusPageLoader` / `DevicePageLoader` 拦截路径 |
| `BDS` | 101 | 已落地 | UI 不显示 BDS 字样；板卡不下发（`null` 时 skip） | 专业模式状态栏追加 `BDS`；`CommonBoardWrapper.initBoardType` 把明确的 true/false 写成天硕 `factoryset BDSonly` |
| `CN_NAV_SUBSIDY` | 102 | 已落地 | 隐藏补贴入口、不装大田云 | `HomeUserProfileFragment` 补贴按钮；`HomeSubsidyFragment` 进入即返回；`HomePageLoader` 屏蔽补贴页；`MainService` 才 `DtCloudManager.install`；`CloudService` / `DtCloudManager` / `DtCloudProductProfile` 提前 return。流程见 [cloud-flow](./flows/cloud-flow.md) |
| `SELECT_LANGUAGE` | 103 | 已落地 | 入口灰掉、点击无效 | 启动语言页、设置-全局：语言行 `isEnabled` + 透明度 0.5 |
| `SELECT_REGION` | 104 | 已落地 | 同上 | 启动语言页、设置-全局：地区行 |
| `LUO_WANG` | 200 | 已落地 | 默认亩；一键固定需中文兜底 | 默认面积单位：支持→公顷，否则亩；`DeviceRtkOneClickFixSupport`：`LUO_WANG \|\| 中文` 才开一键固定 |
| `OVER_SEA` | 201 | 已落地 | 4G 入口走旧逻辑（当前注释掉） | `MainTopBarFragment.to4GSet()`：海外才进网络设置 |
| `ACCESS_CLOUD` | 202 | 已落地 | USB 走 NTRIP；云同步跳过 | `AppLaunchInitializer` USB 模式：支持→罗网，否则 NTRIP；`SinoCloudManager` / `DtCloudManager` 不同步；`MenuActivity` 菜单分支；自检网络相关。流程见 [cloud-flow](./flows/cloud-flow.md) |
| `UNLOCKOUT_GLONASS` | 203 | **未消费** | — | 仅 `AppCapabilityUtils` 按国内/国际写入 map；**没有** `isSupport()` 调用。板卡 lockout/unlockout glonass 走 `GnssInfo`，不读该能力 |
| `DIFF` | 204 | 已落地（运行时改写） | 不启动差分客户端 | Home `initDiff`：演示模式强制 `setSupport(false)` 并 return；设置-模拟：开模拟关 DIFF，关模拟开 DIFF |

### 2.1 渠道能力谁写入

```mermaid
flowchart TD
    F["IAppFlavorInitService.getSupportAppCapability(regionCode)"] --> M["appCapabilityMap"]
    R["AppCapabilityUtils 按 Region"] --> F
    M --> Q["isSupport()"]

    D["演示 / 模拟"] --> S["DIFF.setSupport(false/true)"]
    S --> M
```

- 启动：`LaunchViewModel.startLaunch` → `initAppFlavorCapabilities(regionCode)`  
- 型号确定后：`AppLaunchInitializer.initAppFlavor` → `initAppFlavorService(agType, padType, regionCode)`  
- 运行时覆盖：**仅 `DIFF`** 会被演示模式改写。其它能力启动后不再刷新。

`AppFlavor.BDS`（构建渠道枚举）≠ `AppCapability.BDS`。渠道 `AppFlavor.BDS` 只强制语言中文、地区 `CN`。

---

## 3. HUB Device Feature 使用表

来源：`com.siongnss.ag.device.profile.feature.DeviceFeatureType`  
查询：`CommonDeviceService.instance.deviceProfile.getFeatureInfo(type)`。

HUB 新协议能解析全部 id；旧协议 `LocalProfileDeviceQuery` 会本地拼一份。调试页 `AppCheckDeviceProfileInfoFragment` **展示全部 Feature**，下表「状态」不含调试页。

| Feature | ID | 状态 | 不支持 / 空值 | 程序中的使用 |
|---------|----|------|---------------|--------------|
| `GNSS_MODEL` | 2 | 已落地 | `UNKNOWN` 时强制当 803 板卡 | `initDeviceProfile` 决定板卡类型；Home 差分 `PPPMaxRtk2PPPAgeService.setCompany`；用户信息显示板卡名；在线固件组装 GNSS 模块 mid |
| `MOTOR_MODEL` | 3 | 已落地 | `UNKNOWN/UNCONNECT` 显示占位 | 系统参数「方向盘类型」；用户信息电机名；固件包解析 KY 电机 vs 普通电机；在线固件组装电机 mid |
| `BUILT_IN_VEHICLE_GYRO` | 4 | 已落地 | `!isUpgradeSupported()` 拦截升级 | 升级中心前置校验弹窗；`FirmwareIssuer` / `GyroCanUpdateManager` 拒绝升级；在线固件组装内置陀螺 mid |
| `EXTERNAL_VEHICLE_GYRO` | 5 | 已落地 | 同上 | 升级中心外置陀螺校验；`FirmwareIssuer` 外置升级通道；在线固件组装外置陀螺 mid |
| `FRONT_WHEEL_ANGLE_SENSOR` | 6 | **仅存储** | `UNSUPPORTED(0)` | HUB/旧协议写入 Profile；**无业务读取**（车辆传感器 UI 不读该 Feature） |
| `RADIO` | 7 | 已落地 | `UNKNOWN` 时改走外置电台或升级回退 U70 | 作业模式电台协议校验；内外置混合 `getMutuleRadioType()`；电台透传升级选型；在线固件组装电台 mid |
| `BLUETOOTH` | 10 | **仅存储** | `UNSUPPORTED(0)` | 旧协议写死不支持；无业务读取 |
| `ANTENNA_CONFIG_MODE` | 20 | **仅存储** | `UNSUPPORTED(0)` | 旧协议按 AGType 猜单/双天线；无业务读取 |
| `COMMUNICATION_PROTOCOL` | 100 | 仅展示 | 空则显示「未知」 | 用户信息页协议版本数字 |
| `DBD` | 101 | **仅存储** | `ALL_SYSTEM(0)` / `BEIDOU_ONLY(1)` | 旧协议写死 `ALL_SYSTEM`；**不驱动** `AppCapability.BDS`，也不改天硕板卡 |
| `GNSS_UPDATE_TYPE` | 102 | **仅存储** | `UNSUPPORTED(0)` | 写入 Profile；GNSS 升级实际按 AGType 选 Wrapper，不读该 Feature |
| `MOTOR_UPDATE_TYPE` | 103 | **仅存储** | 旧协议固定 `HUB_PASS_THROUGH` | 无业务读取 |
| `BUILT_IN_VEHICLE_GYRO_UPDATE_TYPE` | 104 | 已落地 | 非 `APP_DIRECT` 不走 CAN | `FirmwareIssuer` / `FirmwareUpdateController`：`APP_DIRECT` → CAN 升级；`DeviceAttribute.vehicleGyroUpdateFeature`；调试控制台是否显示陀螺 Tab |
| `EXTERNAL_VEHICLE_GYRO_UPDATE_TYPE` | 105 | 已落地 | 同上 | `FirmwareIssuer.updateGyro(external=true)` 选升级通道 |
| `FRONT_WHEEL_GYRO_UPDATE_TYPE` | 106 | **仅存储** | 旧协议写死 `UNSUPPORTED` | 无业务读取 |
| `RADIO_UPDATE_TYPE` | 107 | **仅存储** | — | 电台升级走 `RadioPassThroughUpdater`，看 `RADIO` 型号而不是本 Feature |

### 3.1 Feature 消费关系

```mermaid
flowchart TB
    P["DeviceProfile.deviceFeatureMap"]

    P --> G2["GNSS_MODEL"]
    G2 --> G2A["DeviceGnssManager.init 选板卡"]
    G2 --> G2B["PPP 公司参数"]
    G2 --> G2C["用户信息 / 云端固件 mid"]

    P --> M3["MOTOR_MODEL"]
    M3 --> M3A["系统参数方向盘类型"]
    M3 --> M3B["KY 电机固件类型"]
    M3 --> M3C["用户信息 / 云端固件 mid"]

    P --> GY["内置/外置车身陀螺"]
    GY --> GYA["升级入口拦截"]
    GY --> GYB["CAN vs Hub 升级通道"]
    GY --> GYC["云端固件 mid"]

    P --> R7["RADIO"]
    R7 --> R7A["作业模式电台协议"]
    R7 --> R7B["内外置混合电台"]
    R7 --> R7C["电台固件选型"]

    P --> U104["内置/外置陀螺升级方式"]
    U104 --> U104A["APP_DIRECT → CAN 升级"]

    P --> C100["COMMUNICATION_PROTOCOL"]
    C100 --> C100A["用户信息展示"]

    P --> X["DBD / 蓝牙 / 天线 / 前轮角传<br/>GNSS/电机/前轮/电台升级方式"]
    X --> X1["仅 Profile + 调试页"]
```

---

## 4. 「不支持」处理对照

| 体系 | 不支持编码 | 调用方行为 |
|------|------------|------------|
| App 能力 | map 无 key 或 `false` | UI 隐藏/灰掉；路由 return；云/差分提前 return |
| App 能力 `BDS` 的 `null` | 尚未初始化 | **不下发**板卡指令（与 `false` 不同） |
| HUB 通用支持 | `CommonSupportFeature.UNSUPPORTED=0` | 目前只有蓝牙用该枚举，且无业务读 |
| 陀螺/天线/前轮/升级通道 | 各自枚举 `0=UNSUPPORTED` | 升级：`isUpgradeSupported()==false` 弹窗并中止 |
| HUB 未回某 id | `getFeatureInfo()==null` | `as?` 后当 UNKNOWN / 空字符串 / 跳过模块 |
| 天硕单北斗 | 查询失败 `null` | `initBdsOnly` skip；非天硕板卡默认空实现 |

```mermaid
flowchart TD
    Q{"查询结果"}
    Q -->|AppCapability null/false| HIDE["隐藏入口 / 不启动对应服务"]
    Q -->|AppCapability.BDS 明确 true/false| SET["直连板卡 factoryset BDSonly"]
    Q -->|AppCapability.BDS null| SKIP["跳过板卡配置"]
    Q -->|Feature UNSUPPORTED / !isUpgradeSupported| BLOCK["升级拦截弹窗"]
    Q -->|Feature null| FALL["当 UNKNOWN，占位或回退"]
```

---

## 5. 单北斗三条线（易混）

```mermaid
flowchart LR
    subgraph L1["构建渠道"]
        F["AppFlavor.BDS"] --> L["强制中文 + regionCode=CN"]
    end

    subgraph L2["软件能力"]
        C["AppCapability.BDS"] --> UI["状态栏显示 BDS"]
        C --> BRD["AG601/AG501ProS 改天硕 BDSonly"]
    end

    subgraph L3["HUB 画像"]
        D["DeviceFeatureType.DBD"] --> DBG["调试页展示"]
    end
```

| 符号 | 含义 | 谁用 |
|------|------|------|
| `AppFlavor.BDS` | 构建渠道是北斗包 | `LaunchViewModel` 锁语言地区 |
| `AppCapability.BDS` | 软件要单北斗 | 状态栏 + 直连板卡配置 |
| `DeviceFeatureType.DBD` | HUB 报的定位模式 | **仅存储**，与上两者断开 |
| `Board.isBDSOnly()` | 板卡当前是否 BDSonly | 天硕查询；华测写死 `true` |

直连板卡配置只发生在 `CommonBoardWrapper`（`AG601` / `AG501ProS`）。`HubBoardWrapper`、`AG502BoardWrapper` 的 `initBoardType()` 为空，**不会**按 `AppCapability.BDS` 改板卡。

---

## 6. 文件索引

| 主题 | 路径 |
|------|------|
| 渠道能力枚举 | `common/common-flavor/.../AppCapability.kt` |
| 能力服务 | `common/common-flavor/.../AppFlavorService.kt` |
| 地区默认能力 | `common/common-flavor/.../AppCapabilityUtils.kt` |
| `isSupport()` | `core/core-app/.../AppCapabilityExtension.kt` |
| Feature 枚举 | `device/device-profile/.../DeviceFeatureType.kt` |
| HUB 解析 | `common/commone-message/.../MessageDeviceFeatures.kt` |
| Profile 门面 | `device/device-common/.../DeviceProfile.kt` |
| 旧协议拼装 | `device/device-common/.../LocalProfileDeviceQuery.kt` |
| 单北斗下发 | `device/device-board/.../TianShuoBoardInfo.kt`、`Board.kt` |
| 调试展示 | `component-home/.../AppCheckDeviceProfileInfoFragment.kt` |

## 7. 设计遗留

1. `UNLOCKOUT_GLONASS` 已进能力表，无调用方。  
2. `DBD` 与 `AppCapability.BDS` 未打通。  
3. 蓝牙 / 天线 / 前轮角传 / 多数 `*_UPDATE_TYPE` 仅入库。  
4. `HomeWorkContainerViewModel.deviceFeatureTypeChanged` 为空实现。  
5. 设置页改地区只写 `REGION_CODE`，**不会**再 `initAppFlavorCapabilities`。
