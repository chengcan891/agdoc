# 软件特性、Hub 特性与设备报文特性

> 对应代码：`AppCapability`、`DeviceFeatureType`、`HubCapability`  
> 加载流程：[capability-feature-flow.md](./flows/capability-feature-flow.md)  
> 诊断页：故障诊断 → 设备特性 → `AppCheckDeviceProfileInfoFragment`

本文回答三件事：

1. 故障诊断页上的 **软件特性**、**Hub 特性** 分别是什么。
2. 最近新增的 **设备报文特性** 和前两套有什么不同。
3. 业务代码该读哪一套、不支持时怎么处理。
4. 三套枚举里的每一项分别是干什么的。

三套数据各自存放、各自查询。它们会在少数交叉点互相影响（例如 Hub 的单北斗会参与算出软件的「仅北斗」），但不会互相覆盖对方的存储。

---

## 1. 一眼区分

故障诊断 → **设备特性** 页能直接看到前两套：

| 页签 | 代码名 | 这一页展示什么 |
|------|--------|----------------|
| **Hub 特性** | `DeviceFeatureType` | Hub 上报的硬件型号、支持状态、升级方式；外加 App 自己算出的「修正后板卡类型」 |
| **软件特性** | `AppCapability` | 平板型号，以及当前软件功能开关：支持 / 不支持 |
| 版本 / 电台 / 板卡注册信息 / 快捷功能 | 不是特性开关 | 组件版本、电台参数、GNSS 板卡注册功能、调试操作 |

**设备报文特性** 目前不出现在这个页签里。它回答的是：这台 Hub 固件支不支持某类协议命令。入口是 `HubCapabilityManager`。

```mermaid
flowchart TB
    subgraph SW["软件特性 AppCapability"]
        F["渠道 FlavorCapability"] --> MAP["AppFlavorService.appCapabilityMap"]
        PAD["平板 / 板卡 / 地区 / 语言"] --> UPD["AppCapabilityUpdater"]
        UPD --> MAP
        MAP --> UI["isSupport() → 入口显隐、云、差分、板卡 BDSonly"]
    end

    subgraph HUB["Hub 特性 DeviceFeature"]
        Q1["6011 查询 / 6010 应答"] --> PROF["DeviceProfile.deviceFeatureMap"]
        PROF --> BIZ["getFeatureInfo() → 板卡、升级、电台、用户信息"]
    end

    subgraph MSG["设备报文特性 HubCapability"]
        VER["Hub 版本号选命令实现"] --> Q2["6071 查询 / 6070 应答"]
        Q2 --> CAP["HubCapabilityManager.supportedCapabilities"]
        CAP --> CMD["isCapabilitySupport() → 是否允许下发对应报文"]
    end

    PROF -.->|DBD / 修正后板卡| UPD
```

| 维度 | 软件特性 | Hub 特性 | 设备报文特性 |
|------|----------|----------|--------------|
| 界面名称 | 软件特性 | Hub 特性 | 代码注释称「报文特性」，诊断页暂未单列 |
| 枚举 | `AppCapability` | `DeviceFeatureType` | `HubCapabilityManager.HubCapability` |
| 回答的问题 | 这套软件现在要不要开某个功能 | 这台机器装了什么硬件、处于什么模式 | 这台 Hub 固件能不能走某类协议 |
| 值的形态 | `true` / `false` | 型号、枚举、SN、协议版本号 | `true` / `false` |
| 来源 | 构建渠道 + 运行期平板/设备/地区/语言 | Hub 协议 `6011/6010`；`10001` 由 App 本地计算 | Hub 版本门槛 + 协议 `6071/6070` |
| 查询 API | `AppCapability.XXX.isSupport()` | `deviceProfile.getFeatureInfo(type)` | `HubCapabilityManager.instance.isCapabilitySupport(...)` |
| 缺省 | map 无值视为 `false` | `getFeatureInfo()==null`，调试页显示 `--` | 未查到或应答不是 `1` 视为不支持 |
| 会不会随设备变化 | 会。连上设备后按平板、板卡、地区、语言重算部分项 | 会。Hub 事件 `EVENT_ID_DEVICE_FEATURE_CHANGED` 后重拉 | 会。设备初始化 / 重载 Profile 时按 Hub 版本重查 |

**使用状态图例**

| 标记 | 含义 |
|------|------|
| 已落地 | 有真实业务分支：显隐、拦截、下发、选通道 |
| 仅展示 | 只用于界面展示或调试页 |
| 仅存储 | 能解析进内存，当前没有业务读取 |
| 已定义未消费 | 枚举已加，还没有调用方 |

---

## 2. 不要和这些概念混用

| 名称 | 实际是什么 | 和三套特性的关系 |
|------|------------|------------------|
| 设置 → 功能管理 | 专业 / 经典软件模式、经典模式建线同步建田、B 点重置按钮 | 用户偏好，不是特性开关 |
| 设备特性页的「版本」 | `DeviceComponentVersion` | Hub 组件版本。报文特性用其中的 Hub 版本号选命令实现 |
| 「板卡注册信息」 | GNSS 板卡 `func reglist` | 板卡授权功能，和 Hub 特性、报文特性都不是同一套 ID |
| 「通讯协议」`[100]` | Hub 特性里的协议版本数字 | 用户信息页展示用。选 Hub 命令实现看的是 **Hub 固件版本号**，不是这个字段 |
| `CommonDeviceMessageService` | 设备解码后的事件订阅 / sticky 缓存 | 名字带 Message，职责是消息总线，不是报文特性 |
| `FlavorCapability` | 渠道 SPI 能配置的软件能力子集 | 只给软件特性提供渠道默认值 |
| `PadCapability` | 平板是否支持 ISOBUS / 星语 | 运行期输入，最终写入软件特性 `ISO_BUS`、`SUPPORT_STAR_LANGUAGE` |

`AppCapability` 注释写着「由渠道配置和设备能力共同决定」。这里的「设备能力」是运行期计算结果，不是把 Hub 特性原样拷进软件特性表。

---

## 3. 软件特性 `AppCapability`

界面文案来自 `AppCheckDeviceProfileInfoFragment.getAppCapabilityName`。  
查询：`AppCapability.isSupport()` → `AppFlavorService.isCapabilitySupport()`，缺省 `false`。

当前枚举（以 `AppCapability.kt` 为准）：

| 软件特性 | ID | 界面名 | 怎么变成最终值 | 状态 | 不支持时 | 程序中的使用 |
|----------|----|--------|----------------|------|----------|--------------|
| `ISO_BUS` | 100 | ISOBUS | 渠道允许 **且** 平板支持。渠道初始化时若还没有运行期结果，先保持关闭 | 已落地 | 隐藏入口、路由拒绝 | 主页 ISOBUS 面板/信息卡；农具控制类型；`IsobusPageLoader` / `DevicePageLoader`；自检与调试 ISOBUS Tab；注册状态刷新；系统参数格式化 |
| `ONLY_BDS` | 101 | 仅北斗 | 渠道强制打开 **或** 运行期判定为单北斗 | 已落地 | 状态栏不追加 BDS；板卡按非单北斗初始化 | 状态栏；帮助页电话入口；用户信息板卡显示名；`CommonBoardWrapper.initBoardService` 把结果传给板卡 `init` |
| `CN_NAV_SUBSIDY` | 102 | 中国导航补贴 | 渠道允许 **且** 当前地区是中国 | 已落地 | 隐藏补贴入口，不装大田云 | 用户/服务页补贴按钮；`HomeSubsidyFragment`；`HomePageLoader`；`MainService` / `HeatBeatService`；`CloudService` / `DtCloudManager` / `DtCloudProductProfile` |
| `SELECT_LANGUAGE` | 103 | 选择语言 | 只看渠道 `LOCALE_SELECTION` | 已落地 | 入口灰掉，点击无效 | 启动语言页、设置-全局 |
| `SELECT_REGION` | 104 | 选择地区 | 只看渠道 `LOCALE_SELECTION` | 已落地 | 同上 | 启动语言页、设置-全局 |
| `SUPPORT_SET_APN` | 105 | 设置接入点名称 | 运行期：平板类型为朗道 | 已落地 | 隐藏 APN 入口 | `HomeMobileNetworkFragment` |
| `SUPPORT_STAR_LANGUAGE` | 106 | 星语导航灯 | 运行期：`PadCapability.isSupportStarLanguage`，当前仅朗道 P500 | 已落地 | 设置里不启用星语 | `SettingNavigationFragment`；Home `initStarLanguage` |
| `USER_PROFILE_TAB` | 107 | 用户页签 | 只看渠道 | 已落地 | 经典「我的」不显示用户页签 | `HomeUserFragment` |
| `DEVICE_ACTIVATION` | 109 | 首次设备激活 | 只看渠道 | 已落地 | 启动流程视为已激活，跳过激活检查 | `LaunchViewModel.checkDeviceActivated` |
| `AUTO_AG_TYPE` | 109 | 自动生成设备类型 | 只看渠道 | 已落地 | 启动时要求已选型号，并做硬件号与型号一致性检查 | `LaunchViewModel`、`AppLaunchInitializer`、Home `checkDeviceId` |
| `LUO_WANG` | 200 | 罗网差分服务 | 渠道允许 **且** 当前语言中文 **且** 当前地区为中国 | 已落地 | 不走罗网差分，不做到期提醒 | RTK 作业模式；Home 到期提醒；`DiffClient` / `LuowangDiffClient`；语言或地区变化后 `stopLuoWangIfUnsupported` |
| `ACCESS_CLOUD` | 202 | 访问云服务 | 只看渠道 | 已落地 | USB 走 NTRIP；云同步跳过 | `AppLaunchInitializer` USB 模式；`SinoCloudManager` / `DtCloudManager` |

`DEVICE_ACTIVATION` 与 `AUTO_AG_TYPE` 当前都写成 `id = 109`。业务查询走枚举本身，不靠这个 ID；对外协议若要用 ID，需要先拆开。

### 3.1 渠道默认值

两个构建渠道目前都实现了 `IAppFlavorCapabilityService`：

| 渠道能力 | SINOGNSS | TP100 |
|----------|----------|-------|
| `ONLY_BDS` | false | false |
| `CN_NAV_SUBSIDY` | true | false |
| `LOCALE_SELECTION` | true | true |
| `ISO_BUS` | true | true |
| `ACCESS_CLOUD` | true | true |
| `LUO_WANG` | true | true |
| `USER_PROFILE_TAB` | true | false |
| `DEVICE_ACTIVATION` | true | false |
| `AUTO_AG_TYPE` | false | true |

`appLwSupport` 在两个渠道里都有赋值，但 `AppFlavorService` 计算 `LUO_WANG` 时没有读这个字段。实际罗网开关是：渠道 `LUO_WANG` 为 true，并且语言中文、地区中国。

### 3.2 谁写入软件特性

```mermaid
flowchart TD
    SYS["AppLaunchInitializer.initSystem"] --> INIT["initFlavorCapabilities"]
    INIT --> MAP["appCapabilityMap"]

    LANG["启动应用语言 / 改语言"] --> LW["updateLWCapability"]
    REGION["改地区"] --> RG["updateCapabilityByRegion"]
    DEV["MainService.initDevice 完成"] --> PAD["updateCapabilityByCurrentPadDevice"]

    PAD --> MAP
    RG --> MAP
    LW --> MAP
```

运行期可改写的项只有：

| 软件特性 | 运行期输入 | 合并规则 |
|----------|------------|----------|
| `SUPPORT_SET_APN` / `SUPPORT_STAR_LANGUAGE` | 当前平板 | 直接采用运行期结果 |
| `ONLY_BDS` | 修正后板卡、Hub `DBD`、平板区域、是否有 Google 服务 | 渠道为 true，或运行期为 true |
| `ISO_BUS` | 平板是否支持 ISOBUS | 渠道允许且平板支持 |
| `LUO_WANG` | 语言 + 地区 | 渠道允许且运行期为 true |
| `CN_NAV_SUBSIDY` | 地区是否中国 | 渠道允许且运行期为 true |

`ONLY_BDS` 的运行期判定：

1. 先取 Hub 特性里的修正后板卡 `FORMATED_GNSS_MODEL`。
2. 若是天硕 `BOARD_TS_BX50_TAP`：平板区域国内 → true；海外 → false；区域未知时，没有 Google 服务视为单北斗。
3. 其他板卡：板卡本身属于单北斗型号（`803M` / `902MS` / `823M`），或 Hub `DBD == BEIDOU_ONLY`，则为 true。

### 3.3 逐项说明

下面按 `AppCapability` 枚举逐项说明。诊断页「软件特性」显示的就是这些项当前是支持还是不支持。

#### `ISO_BUS`（100，ISOBUS）

控制软件要不要开放 ISOBUS。最终值是「渠道允许 **且** 当前平板支持」。`PadCapability.isSupportISOBus` 目前只对朗道 P500 返回 true。渠道初始化时如果还没确认平板，先保持关闭。

支持时：主页 ISOBUS 面板和信息卡可用，农具控制类型可选 ISOBUS，ISOBUS 路由放行，自检和调试台显示 ISOBUS Tab，并刷新 ISOBUS 注册状态。  
不支持时：上述入口隐藏，`IsobusPageLoader` / `DevicePageLoader` 会直接拒绝对应路由。

当前两个渠道的渠道开关都是 true，所以现网能不能开，主要看平板是不是朗道 P500。

#### `ONLY_BDS`（101，仅北斗）

表示当前软件按「仅北斗」模式工作。它不是 Hub 上报值的原样拷贝，而是渠道强制打开，或运行期根据板卡、`DBD`、平板区域算出来的结果。

支持时：状态栏定位文案追加 `BDS`；帮助页显示电话入口；用户信息里的板卡名按单北斗规则显示；直连板卡初始化时把 `onlyBDS=true` 传给板卡。  
不支持时：状态栏不加 `BDS`；板卡按非单北斗初始化。

Hub 特性 `DBD`、修正后板卡 `FORMATED_GNSS_MODEL` 会参与计算，但业务界面读的是这项软件特性。两个渠道目前都默认 false，现网通常靠设备和板卡结果打开。

#### `CN_NAV_SUBSIDY`（102，中国导航补贴）

控制中国农机补贴，当前指大田。最终值是「渠道允许 **且** 当前保存地区是中国」。改地区后会重算。

支持时：用户页、服务页显示补贴入口，启动大田云，心跳和云服务走补贴逻辑。  
不支持时：补贴按钮隐藏，补贴页进入后返回，大田云不安装、不同步。

SINOGNSS 渠道允许，TP100 渠道关闭。所以 TP100 即使用在中国地区也不会开补贴。

#### `SELECT_LANGUAGE`（103，选择语言）

控制用户能不能自己选语言。它不负责切换语言本身，只控制入口能不能点。只看渠道 `LOCALE_SELECTION`，不跟平板、板卡重算。

支持时：首次启动的语言/地区页、设置-全局里的语言行可点，进入语言选择。  
不支持时：该行灰掉，透明度为 0.5，点击无效。

当前两个渠道都支持。真正切语言仍走 `LanguageManager`，并且按项目约定动态刷新界面，不重启 Activity。

#### `SELECT_REGION`（104，选择地区）

控制用户能不能自己选国家/地区。同样只控制入口，不负责保存地区。也只看渠道 `LOCALE_SELECTION`。

支持时：启动页和设置-全局的地区行可点。  
不支持时：地区行灰掉，点击无效。

当前两个渠道都支持。它和 `SELECT_LANGUAGE` 是两个枚举，但现在共用同一个渠道开关，所以会一起开、一起关。地区保存后，补贴和罗网会按新地区重算，那是 `CN_NAV_SUBSIDY`、`LUO_WANG` 的事。

#### `SUPPORT_SET_APN`（105，设置接入点名称）

控制移动网络页要不要显示 APN 设置。不看渠道表，设备初始化后按当前平板计算：平板类型是朗道才支持。

支持时：移动网络页显示 APN 分割线和入口。  
不支持时：这两处隐藏。

渠道初始化不会给这项赋值，连上设备并完成 `updateCapabilityByCurrentPadDevice()` 之前，查询结果是 false。

#### `SUPPORT_STAR_LANGUAGE`（106，星语导航灯）

控制顶部星语导航灯。枚举注释写的是「星语」。不看渠道表，按平板计算；`PadCapability.isSupportStarLanguage` 目前只对朗道 P500 返回 true。

支持时：设置-导航里保留星语入口；Home 初始化时，若用户打开了星语，就启用灯光。  
不支持时：设置页移除星语入口，Home 不会打开星语灯。

和 APN 一样，要等设备初始化后的平板重算才会写成最终值。

#### `USER_PROFILE_TAB`（107，用户页签）

控制「我的」页面要不要显示用户页签。只看渠道。

支持时：「我的」先显示用户页，再显示设备页。  
不支持时：不显示用户页签，直接进入设备页。

SINOGNSS 支持，TP100 不支持。

#### `DEVICE_ACTIVATION`（109，首次设备激活）

控制启动流程要不要做首次设备激活检查。只看渠道。

支持时：启动进入设备初始化后，会查本地离线激活和云端激活状态，未激活则进入激活页。  
不支持时：`checkDeviceActivated()` 直接返回已激活，跳过激活检查。

SINOGNSS 支持，TP100 不支持。注意它和 `AUTO_AG_TYPE` 当前都写成 ID 109。

#### `AUTO_AG_TYPE`（109，自动生成设备类型）

控制设备型号是用户手选，还是连上设备后由 App 自动推断。只看渠道。

支持时：启动跳过型号选择；初始化时先把 `agType` 设为 `NONE`，等设备硬件码和板卡信息出来后再生成型号；Home 也不做「硬件号和已选型号不一致」检查。  
不支持时：启动必须已有保存型号，否则初始化失败；Home 会检查硬件号映射出的型号是否和当前型号一致。

SINOGNSS 不支持，走手选型号。TP100 支持，走自动推断。

#### `LUO_WANG`（200，罗网差分服务）

控制罗网差分和一键固定。最终值是「渠道允许 **且** 当前语言是中文 **且** 当前地区是中国」。改语言或改地区后会重算；如果重算后不再支持，会停掉正在运行的罗网。

支持时：RTK 作业模式列表首位显示一键固定；Home 做到期提醒；差分客户端允许加载罗网模式。  
不支持时：不展示一键固定，不做到期提醒，已缓存的罗网模式不会继续用。

两个渠道的渠道开关都是 true。`appLwSupport` 虽然有渠道赋值，但当前计算没有读它。

#### `ACCESS_CLOUD`（202，访问云服务）

控制软件能不能访问云。只看渠道，当前两个渠道都是 true。

支持时：USB 4G 默认走罗网模式；司南云、大田云允许同步和保活。  
不支持时：USB 4G 改走 NTRIP；`SinoCloudManager`、`DtCloudManager` 直接跳过同步。

大田云还要同时满足 `CN_NAV_SUBSIDY`。`ACCESS_CLOUD` 为 true 但补贴关闭时，大田云仍然不会同步。

---

## 4. Hub 特性 `DeviceFeatureType`

界面在「Hub 特性」页签，标题格式是 `[id] 名称`，右侧直接显示 `feature.status`。  
查询：`CommonDeviceService.instance.deviceProfile.getFeatureInfo(type)`。

协议：

- App → Hub：`6011` 或 `6011,featureId1,featureId2,...`，不带 ID 表示读全部
- Hub → App：`6010,ID:STATUS,ID:STATUS,...`

`STATUS` 多数是整数；也支持 `b` 开头的二进制。`GNSS_SN` 按字符串保存。无法识别的 ID 落成 `UnknownFeature`，调试页仍可能看不到，因为列表只展示 `featureDisplayOrder` 里的已知项。

`1000` 以上是 App 内部维护特性。当前只有：

| Feature | ID | 来源 |
|---------|----|------|
| `FORMATED_GNSS_MODEL` | 10001 | App 根据 `GNSS_MODEL` + `DBD` 计算，不向 Hub 查询 |

截图里的 `[10001] 修正后板卡类型 = BOARD_803M`，就是国内套装把 `803S` 按单北斗修正后的结果。

### 4.1 清单与当前用法

| Feature | ID | 界面名 | 状态 | 空值 / 不支持 | 程序中的使用 |
|---------|----|--------|------|---------------|--------------|
| `GNSS_MODEL` | 2 | GNSS型号 | 已落地 | 缺失则后续板卡初始化拿不到型号 | 生成 `FORMATED_GNSS_MODEL`；`AppInitExecutor.initDiff` 判断是否天硕板卡；用户信息先读原始型号再按 `ONLY_BDS` 转显示名 |
| `MOTOR_MODEL` | 3 | 电机型号 | 已落地 | 空则用户信息显示占位 | 用户信息电机名；系统参数方向盘类型；固件包按电机型号选型；在线固件组装电机 mid |
| `BUILT_IN_VEHICLE_GYRO` | 4 | 内置车身陀螺 | 已落地 | `UNSUPPORTED` / 未连接会拦截 | 关于页是否显示内置陀螺版本；切车时校验内置陀螺；升级前 `isUpgradeSupported()`；云端 / 内置固件组装 |
| `EXTERNAL_VEHICLE_GYRO` | 5 | 外置车身陀螺 | 已落地 | 同上 | 切车时校验外置陀螺；升级校验；云端 / 内置固件组装 |
| `FRONT_WHEEL_ANGLE_SENSOR` | 6 | 前轮车身陀螺 | 已落地 | `UNSUPPORTED` / `UNCONNECT` / `UNKNOWN` 隐藏版本行 | 关于页前轮陀螺版本显隐；云端模块信息 |
| `RADIO` | 7 | 电台 | 已落地 | `UNKNOWN` 时混合电台回退 | `DeviceProfile.getMutuleRadioType()`；RTK 作业模式读内置电台；电台升级选型；云端 / 固件组装 |
| `BLUETOOTH` | 10 | 蓝牙 | 仅展示 | `0=UNSUPPORTED` | 仅 Hub 特性页 |
| `ANTENNA_CONFIG_MODE` | 20 | 单/双天线 | 仅展示 | `0=UNSUPPORTED` | 仅 Hub 特性页 |
| `GNSS_SN` | 30 | GNSS板卡SN | 已落地 | 空字符串 | `DeviceAttribute.gnssSnFeature`；非朗道平板用板卡 SN 生成平板 SN；云端模块信息 |
| `COMMUNICATION_PROTOCOL` | 100 | 通讯协议 | 仅展示 | 空则「未知」 | 用户信息页协议版本数字。不用于选择 Hub 命令实现 |
| `DBD` | 101 | 单北斗 | 已落地 | `0=全系统`，`1=仅北斗` | 参与计算 `FORMATED_GNSS_MODEL`；参与计算软件特性 `ONLY_BDS` |
| `GNSS_UPDATE_TYPE` | 102 | GNSS升级方式 | 仅展示 | `0=UNSUPPORTED` | 仅 Hub 特性页。板卡升级当前看是否直连板卡 |
| `MOTOR_UPDATE_TYPE` | 103 | 电机升级方式 | 仅展示 | — | 仅 Hub 特性页 |
| `BUILT_IN_VEHICLE_GYRO_UPDATE_TYPE` | 104 | 内置车身陀螺升级方式 | 已落地 | 非 `APP_DIRECT` 不走 CAN 收包 | `DeviceAttribute.vehicleGyroUpdateFeature`；调试台 IMU / ISOBUS Tab；`FirmwareUpdateController` 在 `APP_DIRECT` 时不走 Hub 透传解码 |
| `EXTERNAL_VEHICLE_GYRO_UPDATE_TYPE` | 105 | 外置车身陀螺升级方式 | 仅展示 | — | 仅 Hub 特性页。升级控制器外置陀螺仍复用内置陀螺的升级方式判断 |
| `FRONT_WHEEL_GYRO_UPDATE_TYPE` | 106 | 前轮陀螺升级方式 | 仅展示 | — | 仅 Hub 特性页 |
| `RADIO_UPDATE_TYPE` | 107 | 电台升级方式 | 已落地 | — | 升级中心用它判断电台是否有独立写入进度：`HUB_PASS_THROUGH` 时没有独立写入进度 |
| `FORMATED_GNSS_MODEL` | 10001 | 修正后板卡类型 | 已落地 | 没有原始 `GNSS_MODEL` 时不会生成 | 设备初始化选板卡服务；`ONLY_BDS` 计算；PPP 公司参数；在线 / 内置 / 产品固件按修正后型号取包 |

升级方式取值（`DeviceComponentUpdateType`）：

| 值 | 含义 |
|----|------|
| 0 | 不支持升级 |
| 1 | Hub 直接收固件并升级 |
| 2 | Hub 透传，App 与模块通讯升级 |
| 3 | App 与模块直连升级 |

### 4.2 修正后板卡

`DeviceProfile.updateFeature()` 在写入 Hub 原始特性后立刻计算：

```text
GNSS_MODEL + (DBD == 仅北斗)
  → DeviceProfileFormat.getFormatBoardType
  → FORMATED_GNSS_MODEL
```

`DBD=true` 时的修正：

| 原始型号 | 修正后型号 |
|----------|------------|
| 803 / 803S | 803M |
| 823S | 823M |
| 其他 | 保持原值 |

用户信息页显示名还会再走一次 `getDisplayedBoardType`：天硕 `BX50-TAP` 在 AG501ProS 显示 803M，在 AG601ProS 显示 902MS。这一步读的是软件特性 `ONLY_BDS`，不是直接读 Hub `DBD`。

### 4.3 旧协议本地拼装已停用

`LocalProfileDeviceQuery.kt` 整文件已注释。`DeviceProfile.init()` 在 `getAgHardwareId()` 失败时只把 `hardwareResult` 置空，不再本地拼 Feature。此后 `updateFeature()` 直接返回，Hub 特性表保持空。

### 4.4 逐项说明

诊断页右侧显示的是特性对象的 `status`。型号类会显示枚举名，例如 `BOARD_803S`、`BEIDOU_ONLY`。下面按 `DeviceFeatureType` 逐项说明。

#### `GNSS_MODEL`（2，GNSS型号）

Hub 上报的原始 GNSS 板卡型号。解析后变成 `BoardType`，常见值包括 `8030=BOARD_803`、`8031=BOARD_803M`、`8033=BOARD_803S`、`8232=BOARD_823S`、`9022=BOARD_902MS`、`20500=BOARD_TS_BX50_TAP`。无法识别时为 `UNKNOWN`。

它是后续计算的原料：App 用它和 `DBD` 生成 `FORMATED_GNSS_MODEL`。差分初始化用原始型号判断是不是天硕板卡。用户信息页先读原始型号，再按软件特性 `ONLY_BDS` 转成显示名。  
这项缺失时，修正后板卡不会生成，板卡服务也拿不到型号。

#### `MOTOR_MODEL`（3，电机型号）

Hub 上报的电机型号，解析为 `MotorType`。已知值包括 `0=未连接`、`100=神牛 SN01`、`750/753/754/755=KY 系列`。

用户信息页显示电机名；系统参数里的「方向盘类型」读这项；固件包按它区分 KY 电机和普通电机；在线固件用它的 `mid` 组装电机模块。  
缺失、未连接或未知时，界面显示占位。

#### `BUILT_IN_VEHICLE_GYRO`（4，内置车身陀螺）

内置车身姿态传感器的型号和在位状态，解析为 `VehicleAttitudeSensorType`。`0` 表示不支持，`1` 表示未连接，其余是具体型号，例如原极 614、INS-AG1、AHRS501、司南 630AG。

关于页用它决定是否显示内置陀螺版本；切换车辆时，若车辆使用内置陀螺，会检查它是否支持、是否连接；升级前要求 `isUpgradeSupported()` 为 true，否则拦截。云端和内置固件也用它组装陀螺模块。

#### `EXTERNAL_VEHICLE_GYRO`（5，外置车身陀螺）

外置车身姿态传感器，取值体系和内置陀螺相同。

切换车辆时，若车辆安装了外置车身陀螺，这项为不支持、未连接或未知都会让切车失败。升级中心和固件组装也会读它。调试页会显示原始状态。

#### `FRONT_WHEEL_ANGLE_SENSOR`（6，前轮车身陀螺）

前轮转角传感器。诊断页名称写成「前轮车身陀螺」，代码类型是 `FrontWheelSensorType`。`0` 不支持，`1` 未连接，`10/11` 是瑞芬，`20` 是原极 G200。

关于页在不支持、未连接或未知时隐藏前轮陀螺版本行；接上已知型号后显示版本。云端模块信息也会带上这项。它不参与软件特性计算。

#### `RADIO`（7，电台）

内置电台型号，解析为 `RadioType`。`0` 未知，`1=U50`，`2=U70`，`3=QD302F`，`9=U702`，`11=HX`。

`DeviceProfile.getMutuleRadioType()` 用它和外部电台合成当前电台：外部电台可用时优先外部，否则用这项。RTK 作业模式、电台升级选型和固件组装都会读内置电台型号。值为未知时，混合结果回退到外部或未知。

#### `BLUETOOTH`（10，蓝牙）

Hub 是否支持蓝牙模块。`0` 不支持，`1` 支持。

当前只在 Hub 特性页展示。手持面板蓝牙权限、扫描和恢复走的是 Android 蓝牙接口，不读这项 Hub 特性。

#### `ANTENNA_CONFIG_MODE`（20，单/双天线）

天线配置能力。`0` 不支持配置，`1` 可配单天线或双天线，`2` 仅双天线，`3` 仅单天线。

当前只在 Hub 特性页展示，车辆或 GNSS 设置没有按这项开关天线模式。

#### `GNSS_SN`（30，GNSS板卡SN）

GNSS 板卡序列号，按字符串保存，不是整数状态。诊断页截图里的 `09851044` 就是这项。

`DeviceAttribute.gnssSnFeature` 对外提供该 SN。非朗道平板读不到系统序列号时，用 `PD` 加板卡 SN 前 8 位生成平板 SN。云端模块信息也会上报板卡 SN。空字符串时，生成平板 SN 会得到空值。

#### `COMMUNICATION_PROTOCOL`（100，通讯协议）

Hub 上报的通讯协议版本数字。截图里的 `6000` 就是这项。

用户信息页把它显示成协议版本。它**不**用来选择 Hub 命令实现。命令实现看的是 Hub 固件版本号，例如是否达到 `6002000`。

#### `DBD`（101，单北斗）

Hub 报告的定位模式。`0` 全系统，`1` 仅北斗。截图里的 `BEIDOU_ONLY` 表示当前是单北斗。

它有两处实际作用：和原始板卡型号一起算出 `FORMATED_GNSS_MODEL`；以及参与软件特性 `ONLY_BDS` 的运行期判断。界面上的 BDS 字样不直接读 `DBD`，而是读算完后的 `ONLY_BDS`。

#### `GNSS_UPDATE_TYPE`（102，GNSS升级方式）

Hub 声明的 GNSS 板卡升级通道，取值见上文升级方式表。截图里的 `APP_DIRECT` 表示 App 与板卡直连升级。

当前只在 Hub 特性页展示。实际板卡升级看的是当前板卡服务是否直连，不读这项。

#### `MOTOR_UPDATE_TYPE`（103，电机升级方式）

Hub 声明的电机升级通道。当前只在 Hub 特性页展示，电机升级流程没有按这项分支。

#### `BUILT_IN_VEHICLE_GYRO_UPDATE_TYPE`（104，内置车身陀螺升级方式）

内置车身陀螺怎么升级。`APP_DIRECT` 表示 App 直连，常见于 CAN 升级。

`DeviceAttribute.vehicleGyroUpdateFeature` 读这项。调试台据此决定 IMU 是否走 CAN，以及 ISOBUS 调试 Tab 的附加条件。升级过程中，若是 `APP_DIRECT`，控制器不再按 Hub 透传去解码陀螺升级回包。  
不是 `APP_DIRECT` 时，走 Hub 侧升级通道。

#### `EXTERNAL_VEHICLE_GYRO_UPDATE_TYPE`（105，外置车身陀螺升级方式）

外置车身陀螺的升级通道，取值同样是升级方式表。

当前只在 Hub 特性页展示。升级控制器处理外置陀螺时，仍然复用内置陀螺的 `BUILT_IN_VEHICLE_GYRO_UPDATE_TYPE`，没有单独读这项。

#### `FRONT_WHEEL_GYRO_UPDATE_TYPE`（106，前轮陀螺升级方式）

前轮陀螺的升级通道。当前只在 Hub 特性页展示，没有业务分支读取。

#### `RADIO_UPDATE_TYPE`（107，电台升级方式）

电台升级通道。升级中心用它判断电台升级有没有独立写入进度：如果是 `HUB_PASS_THROUGH`，传输完成后直接等待结果，不把传输完成当成升级成功。AG502 和外置串口电台另有自己的判断。

#### `FORMATED_GNSS_MODEL`（10001，修正后板卡类型）

这不是 Hub 上报项。Hub 特性拉回来以后，App 用原始 `GNSS_MODEL` 和 `DBD` 本地计算。`DBD` 为仅北斗时，`803/803S` 修正为 `803M`，`823S` 修正为 `823M`。截图里原始型号是 `BOARD_803S`，修正后是 `BOARD_803M`。

设备初始化用修正后型号选择板卡服务；软件特性 `ONLY_BDS`、PPP 公司参数、在线固件、内置固件和产品固件包，都按修正后型号取板卡和固件。没有原始 `GNSS_MODEL` 时，这项不会生成。

---

## 5. 设备报文特性 `HubCapability`

这是 2026-12-22 提交「添加设备报文特性，根据特性是否支持开放不同功能」引入的第三套开关。

它和 Hub 特性容易混，因为都从 Hub 问出来，但协议、ID 空间、用途都不同：

| | Hub 特性 | 设备报文特性 |
|--|----------|--------------|
| 查询 / 应答 | 6011 / 6010 | 6071 / 6070 |
| ID 例子 | 2、30、101、10001 | 8000、10000、11000 |
| 值 | 型号或状态码 | 只表示该报文能力可用 / 不可用 |
| 目的 | 知道硬件是什么 | 知道当前固件允不允许发这类命令 |

### 5.1 协议

```text
App -> Hub: 6071
App -> Hub: 6071,msgId1,msgId2,...
Hub -> App: 6070,msgId1:status1,msgId2:status2,...
```

`MessageCapabilitiesDecoder` 跳过前两段，只接受 status 为 `1` 或 `0`。  
`DeviceHubCmdServiceImpl6002.queryMessageCapabilities()` 在未指定项时，查询 App 已定义的全部 `HubCapability`。

### 5.2 当前定义

| 报文特性 | ID | 状态 | 不支持时 | 程序中的使用 |
|----------|----|------|----------|--------------|
| `STEER_READY` | 8000 | 已落地（命令侧） | `start()` 返回能力不支持，错误码 `-101` | `CommonSteerReadyControlServiceImpl.start()` 经 `withCapabilityCheck`。上层目前还没有其它业务调用 `steerReadyControlService` |
| `COMMON_AG_AL_CONFIG` | 10000 | 已定义未消费 | — | 只参与 6071 全量查询，没有读取方 |
| `LOG_UPLOAD` | 11000 | 已落地 | 调试页隐藏 Hub 日志面板；设置频率直接返回；6002 实现里发频率命令也会被拦住 | `AppCheckDebugConsoleFragment`；`HubDebugLogService.applyFrequency`；`sendDebugNormalLogFreq` / `sendDebugCustomLogFreq` |

旧命令实现 `DeviceHubCmdServiceImpl`（Hub 版本低于 `6002_000`）：

- `queryMessageCapabilities()` 返回空 map，管理器因此得到空支持集
- 调试日志频率命令返回版本不支持，错误码 `-100`

`DeviceHubCmdServiceImpl6010` 目前只是继承 6002，没有新增报文。

### 5.3 逐项说明

报文特性的 ID 和 Hub 特性、软件特性都不在同一个编号空间。查询结果只有支持 / 不支持。

#### `STEER_READY`（8000）

表示当前 Hub 是否支持 Ready 控制。`BaseSteerReadyControlService` 把这项定为 Ready 命令的能力门槛。

支持时：`CommonSteerReadyControlServiceImpl.start()` 通过检查后继续执行。当前实现里，通过后返回的是测试结果 `test success`。  
不支持时：`withCapabilityCheck` 直接返回能力不支持，错误码 `-101`，提示「功能不支持」。

这项已经在命令服务侧生效，但业务页面还没有调用 `steerReadyControlService`。旧 Hub 版本查不到 6070 时，这项视为不支持。

#### `COMMON_AG_AL_CONFIG`（10000）

枚举名表示一类通用农机配置报文能力。App 已经把它列入 6071 全量查询，Hub 若返回 `10000:1`，管理器会记为支持。

当前没有任何界面、命令封装或业务判断读取这项。它处于「已定义、能查询、未消费」。不要把这个 ID 和代码里其它超时时间 `10000` 混在一起。

#### `LOG_UPLOAD`（11000）

表示当前 Hub 是否支持调试日志上报。对应的实际命令是常态日志频率 `11011`、自定义日志频率 `11021`。`11000` 本身是能力开关，不是发频率的命令号。

支持时：故障诊断 → 调试页显示 Hub 日志面板；`HubDebugLogService` 允许设置两个通道的输出频率。  
不支持时：日志面板隐藏；设置频率直接返回；即使走到 6002 命令实现，发频率前也会再检查一次，失败则返回 `-101`。

Hub 版本低于 `6002000` 时，旧命令实现不查询 6071，这项为不支持，发频率命令返回版本不支持 `-100`。

### 5.4 Hub 版本门槛

`HubCapabilityManager.updateCapability(hubVersionCode)` 同时做两件事：

1. 按 Hub 版本选择命令服务  
2. 向当前命令服务查询报文特性

| 版本门槛 | 值 | 命令实现 |
|----------|----|----------|
| `V0` | 0 | `DeviceHubCmdServiceImpl` |
| `V6002_0` | 6002000 | `DeviceHubCmdServiceImpl6002` |
| `V6010_0` | 6010000 | `DeviceHubCmdServiceImpl6010` |

版本号取自 `DeviceProfile` 的 `HUB_VERSION.versionCode`。取不到时按 `0` 处理。

查询失败（`result.value == null`）时，支持集保持空，所有报文特性都视为不支持。  
查询成功但某 ID 缺失或为 `0`，该项不支持。

`CommonDeviceService.initDevice()` 和 `reloadDeviceProfile()` 会调用 `updateCapability`。诊断页「刷新」只重拉 Hub 特性和版本展示，不会单独重查报文特性。

---

## 6. 三套特性的交叉点

### 6.1 单北斗现在是一条链，不再是三套断开

```mermaid
flowchart LR
    DBD["Hub 特性 DBD"] --> FMT["FORMATED_GNSS_MODEL"]
    MODEL["Hub 特性 GNSS_MODEL"] --> FMT
    FMT --> ONLY["软件特性 ONLY_BDS"]
    DBD --> ONLY
    PAD["平板区域 / Google 服务"] --> ONLY
    FLAVOR["渠道 ONLY_BDS"] --> ONLY
    ONLY --> UI["状态栏 / 帮助页 / 板卡显示名"]
    ONLY --> BOARD["直连板卡 init 传入 onlyBDS"]
```

旧文档里「`DBD` 只存储、不驱动软件单北斗」已经不符合现状。现在 `DBD` 会进入 `ONLY_BDS` 计算，软件侧再用 `ONLY_BDS` 决定界面和板卡初始化参数。

渠道里的 `ONLY_BDS` 目前两个包都是 `false`，所以现网单北斗主要由设备和板卡结果打开。

### 6.2 软件特性会读 Hub 特性，但业务开关仍看软件特性

典型顺序：

```text
Hub 上报 GNSS_MODEL、DBD
  → App 写出 FORMATED_GNSS_MODEL
  → 设备初始化按修正后板卡选 GNSS 服务
  → MainService 再 updateCapabilityByCurrentPadDevice()
  → 写出 ONLY_BDS / ISO_BUS / APN / 星语 / 补贴 / 罗网
```

因此：

- 判断「界面要不要显示 ISOBUS / 补贴 / 罗网」读 `AppCapability`
- 判断「当前板卡型号、陀螺在不在、电台是什么」读 `DeviceFeature`
- 判断「这台 Hub 能不能收日志上报命令」读 `HubCapability`

### 6.3 板卡初始化与 `ONLY_BDS` 的时序

`MainService` 当前顺序是：

```text
initDevice()
  → DeviceProfile.init()
  → 按 FORMATED_GNSS_MODEL 初始化板卡，此时读取 ONLY_BDS.isSupport()
updateCapabilityByCurrentPadDevice()
  → 这时才按板卡 / DBD / 平板重算 ONLY_BDS
```

板卡 `init` 发生在运行期重算 `ONLY_BDS` 之前。若这次启动前软件特性表里还没有运行期单北斗结果，板卡初始化读到的会是渠道默认值。渠道当前默认 `ONLY_BDS=false`。界面侧的状态栏会在重算之后读到新值。

---

## 7. 「不支持」怎么处理

| 体系 | 不支持怎么表现 | 调用方行为 |
|------|----------------|------------|
| 软件特性 | map 无 key 或 `false` | 隐藏 / 灰掉入口；路由直接 return；云、罗网、补贴提前 return |
| Hub 特性缺失 | `getFeatureInfo()==null` | 调试页 `--` 且半透明；业务 `as?` 后当未知、未连接或跳过 |
| Hub 特性值为不支持 / 未连接 | 各枚举自己的 0 / 1 | 升级拦截；切车失败；关于页隐藏对应版本行 |
| 报文特性不支持 | 不在 `supportedCapabilities` | UI 隐藏；服务直接 return；命令返回 `-101` |
| 报文特性版本不够 | 旧命令实现 | 查询得到空集；日志频率命令返回 `-100` |

```mermaid
flowchart TD
    Q{"业务要判断什么"}
    Q -->|软件功能开不开| SW["AppCapability.isSupport"]
    Q -->|硬件型号 / 在位 / 升级方式| HF["deviceProfile.getFeatureInfo"]
    Q -->|Hub 能不能走某类报文| MC["HubCapabilityManager.isCapabilitySupport"]

    SW -->|false| HIDE["隐藏入口 / 不启动服务"]
    HF -->|null 或不支持| FALL["占位、拦截或跳过该模块"]
    MC -->|false| BLOCK["不展示功能，命令返回不支持"]
```

---

## 8. 文件索引

| 主题 | 路径 |
|------|------|
| 软件特性枚举 | `common/common-flavor/.../AppCapability.kt` |
| 软件特性表与合并规则 | `common/common-flavor/.../AppFlavorService.kt` |
| 渠道能力 SPI | `common/common-flavor/.../IAppFlavorCapabilityService.kt` |
| 渠道实现 | `app/src/sinognss/.../AppFlavorInit.kt`、`app/src/tp100/.../AppFlavorInit.kt` |
| 运行期重算 | `core/core-app/.../AppCapabilityUpdater.kt` |
| 平板能力 | `device/device-common/.../PadCapability.kt` |
| Hub 特性枚举 | `device/device-profile/.../DeviceFeatureType.kt` |
| Hub 特性解析 | `common/commone-message/.../DeviceFeaturesDecoder.kt`、`MessageDeviceFeatures.kt` |
| Hub 特性缓存 | `device/device-common/.../DeviceProfile.kt` |
| 板卡型号修正 | `device/device-common/.../DeviceProfileFormat.kt` |
| 报文特性管理 | `device/device-common/.../HubCapabilityManager.kt` |
| 6070 解析 | `common/commone-message/.../MessageCapabilitiesDecoder.kt` |
| 6071 查询 | `device/device-common/.../DeviceHubCmdServiceImpl6002.kt` |
| 诊断页 | `component-home/.../AppCheckDeviceProfileInfoFragment.kt` |

---

## 9. 当前遗留

1. `DEVICE_ACTIVATION` 与 `AUTO_AG_TYPE` 的 ID 都是 109。  
2. `appLwSupport` 已按渠道赋值，但没有参与 `LUO_WANG` 计算。  
3. 蓝牙、天线、GNSS/电机/前轮/外置陀螺升级方式仍主要停在 Hub 特性页。  
4. 外置陀螺升级收包判断复用了内置陀螺的 `BUILT_IN_VEHICLE_GYRO_UPDATE_TYPE`。  
5. `COMMON_AG_AL_CONFIG` 已能查询，尚无业务读取。  
6. `STEER_READY` 已在命令服务侧拦截，业务入口尚未接上。  
7. 诊断页能看软件特性和 Hub 特性，还不能看报文特性查询结果。  
8. `LocalProfileDeviceQuery` 仍留在仓库中，但已整文件注释，不能再当作旧设备回退路径。  
9. 板卡 `init` 读取 `ONLY_BDS` 早于 `MainService` 的运行期重算，见 §6.3。
