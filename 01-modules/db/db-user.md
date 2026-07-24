# db-user

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:db:db-user` |
| 路径 | `db/db-user` |
| 包名 | `com.sinognss.ag.db.user` |
| 职责 | User 库 Room 实现：车辆/机具/电台/NTRIP/激活/调参及 ISOBUS 快照等 |

## 关键入口

`AppUserDatabase`（实现 `IUserDatabase`）、`AppUserTypeConverters`

## 库文件

`{root}/User/SuperBullUser.db`（版本以代码为准，扫描时约 610）

## 核心数据域

Tractor / FarmTool / VehicleParam / RadioInfo / NTripCache / ActivateInfo / AdjustParams / Material / UTurn 用户数据 / ISOBUS ControlInfo / IsoXmlDeviceSnapshot

## 开发注意

- 车辆农具上下文（`VehicleContextService`）主要读此库。
- Schema 变更同样需要 Migration。
