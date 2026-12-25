# device-profile

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:device:device-profile` |
| 路径 | `device/device-profile` |
| 包名 | `com.siongnss.ag.device.profile` |
| 职责 | 纯 JVM 设备能力模型：板卡/电机/传感器/电台等 Feature（无 Android/Room） |

## 关键入口

`BoardType`、`MotorType`、`DeviceFeature` / `DeviceFeatureType`、各类 `*Feature`、`DeviceComponentVersion`。

## 依赖

api → `device-radio-data`

## 核心能力

描述「设备能做什么」：板卡类型、电台/电机/陀螺/天线等能力、组件版本类型。

Hub 特性逐项谁在读、和不支持怎么处理，见 [三套特性清单](../../02-features/capability-and-device-feature.md)；加载时序见 [capability-feature-flow](../../02-features/flows/capability-feature-flow.md)。`10001` 以上为 App 内部维护特性。

## 开发注意

- 不碰通讯实现；能力判断用本模块，通讯走 board/radio-external。
- 被 `device-common` api 暴露给上层。
