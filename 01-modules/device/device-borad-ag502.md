# device-borad-ag502

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:device:device-borad-ag502` |
| 路径 | `device/device-borad-ag502` |
| 说明 | 目录名历史拼写为 **borad** |
| 职责 | AG502 专用板卡串口实现 |

## 关键入口

`BoardAg502`、`BoardCommandBuilder`、`BoardVersionInquirer`、`BoardMessageHandler`、`UsbOutputDataImpl` 等。

## 核心能力

- AG502 串口连接与状态  
- GGA/VTG/TRA/ZDA 等 NMEA 解码  
- 二进制消息解码  
- 版本/注册查询、固件升级、USB 输出  

## 协作

由 `device-common` 在对应 AGType 下选用；业务层走 `CommonDeviceService`。
