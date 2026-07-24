# device-board

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:device:device-board` |
| 路径 | `device/device-board` |
| 包名 | `com.sinognss.board`（含 sino / tianshuo） |
| 职责 | 501Pro 系 GNSS 板卡实现（司南 + 天硕） |

## 关键入口

`Board`；API：`BoardInfo` / `BoardUpdater` / `BoardPeriodicMessage` / `NEMAInfo`；厂商命令与 decoder。

## 核心能力

- 板卡类型识别  
- 授权 / PPP / RTK 等查询  
- 周期定位与卫星跟踪  
- 固件升级  
- Sino / TianShuo 双协议分支  

## 协作

由 `DeviceGnssManager` 经 Wrapper 接入；上层一般不直接依赖本模块。
