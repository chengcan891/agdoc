# core-gnss

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:core:core-gnss` |
| 路径 | `core/core-gnss` |
| 包名 | `com.siongnss.ag.core.gnss`（注意拼写为 siongnss） |
| 职责 | 差分/RTK 通道管理，并将差分数据写入板卡 |

## 关键入口

| 类 | 作用 |
|----|------|
| `DiffService` | 差分服务门面 |
| `DiffClientFactory` | 按模式创建差分客户端 |
| `*DiffClient` | NTRIP / 电台 / 外置电台 / 蓝牙 / 珞玱等 |
| `RadioFrequencyManager` / `ExternalRadioManager` | 电台管理 |
| `QXWZAccountManager` / `QXWZClient` | 千寻 |
| `ThreeNetRtkManager` | 三网 RTK |
| `PPPMaxRtk2PPPAgeService` | PPP/RTK 年龄策略 |

## 依赖

- core：`core-global-data`
- 其他：libntrip / librtcm / device-radio* / device-board / db 等

## 协作

- `AppContext.diffService` 对外暴露
- UI 在 `component-device` RTK 相关页配置模式
- 实际写板卡走 `device-common`

## 开发注意

- GNSS 坐标计算需考虑中央子午线偏移（项目硬约束）。
- 模式切换时注意旧客户端释放，避免多路上数。
