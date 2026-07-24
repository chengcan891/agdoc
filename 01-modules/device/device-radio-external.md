# device-radio-external

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:device:device-radio-external` |
| 路径 | `device/device-radio-external` |
| 包名 | `com.sino.ag.device.radio.external` |
| 职责 | 外置 USB 电台驱动：连接、查询、命令、解码、升级 |

## 关键入口

`Radio` / `RadioImpl`、`ExternalUsbRadio`、`RadioHandler`、司南/华信命令与 decoder。

## 依赖

api → `device-radio-data`；另 communication / usbserial / boardupdater 等。

## 协作

由 `device-common` 的 `ExternalRadioDeviceManager` 管理；差分侧 `core-gnss` 会使用外置电台通道。
