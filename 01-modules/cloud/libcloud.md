# libcloud

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:cloud:libcloud` |
| 路径 | `cloud/libcloud` |
| 包名 | `com.sinognss.sf.cloud` |
| 职责 | 司南云 **TCP** 协议 SDK：登录、保活、位置/车辆/作业/参数上传、云端下发解码 |

## 关键入口

| 类 | 作用 |
|----|------|
| `SinoCloudService` | 司南云门面（`start` / `stop` / `onLine` / 各类 upload） |
| `SinoCloud` | 接口定义 |
| `CloudSyncInfo` | 周期同步所需信息载体 |
| `*Service`（`service/`） | Login / UploadVehicle / UploadWork / DiffAccount 等 |
| `decoder/` | 下行报文解码（农场、田块、注册码、差分账号、参数下发等） |
| `CloudDataIssueListener` | 下发回调接口（由 app 实现并注册） |
| `luowang/LuoWang` | 罗网差分相关协议辅助（与差分客户端配合） |

## 依赖

JVM 库：`common-gson`、`common-utils-java`、`libmessagedecoder`、`common-flavor`、OkHttp 等。

## 协作

- **被调**：`core-cloud` 的 `SinoCloudManager` / `LocalDataSynchronizer` / issue 链路
- **不直接**依赖 `core-work` / Room；业务数据由上层组装后传入

## 开发注意

- 本模块只管协议与连接状态，不写业务库。
- 下发结果通过 `CloudDataIssueListener` 抛给 `MainService`，再进 `core-cloud/sino/issue`。
