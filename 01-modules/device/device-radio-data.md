# device-radio-data

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:device:device-radio-data` |
| 路径 | `device/device-radio-data` |
| 包名 | `com.sino.ag.device.radio.data` |
| 职责 | 电台纯数据定义：型号与协议枚举 |

## 关键入口

`RadioType`、`RadioProtocol`

## 依赖

无 project 依赖。

## 核心能力

- 电台型号：U50/U70/U702/HX 等  
- 协议与 commandId 映射  
- 按型号查询支持协议  

被 `device-profile`、`device-radio-external` 共同依赖。
