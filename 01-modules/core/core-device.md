# core-device

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:core:core-device` |
| 路径 | `core/core-device` |
| 包名 | `com.sinognss.ag.core.device` |
| 职责 | 设备连接初始化、固件升级、手持面板 HID、NMEA 串口输出等设备域核心逻辑 |

## 关键入口

| 类 | 作用 |
|----|------|
| `CoreDeviceManagerService` | 设备初始化总控 |
| `FirmwareUpdateController` / `FirmwareVersionManager` | 固件升级与版本 |
| `HandPanelService` / `BluetoothHidController` | 手持面板蓝牙 HID |
| `NmeaMessageController` / `Ag601NmeaSerialOutputManager` | NMEA 输出 |
| 各类 `*PollingTask` | 设备/卫星/NMEA 轮询 |

## 依赖

- core：`core-global-data`
- 其他：device / communication / boardupdater / libboarddata 等

## 协作

- **被调**：core-app、core-work、component-home/device/setting、app
- **调用**：`CommonDeviceService`、通信层、电台模块、全局 GNSS 配置

## 开发注意

- 板卡协议细节在 `device-*`；本模块做业务流程编排（升级、输出、HID）。
- 升级路径注意缓存目录与版本校验。
