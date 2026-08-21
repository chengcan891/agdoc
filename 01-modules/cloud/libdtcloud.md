# libdtcloud

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:cloud:libdtcloud` |
| 路径 | `cloud/libdtcloud` |
| 包名 | `com.sinognss.sf.dtcloud` |
| 职责 | 常发 **大田补贴** TCP 协议 SDK：注册、保活、作业开始/结束、轨迹等 |

## 关键入口

| 类 | 作用 |
|----|------|
| `ChangFaCloudService` / `ChangFaCloud` | 常发云门面（`onLine` / `uploadWork` / `uploadFinishWork` / `stop`） |
| `service/*` | 注册、取地址、上报 ICCID 等 |
| `decoder/*` | 下行响应解码 |
| `message/*` | 作业/位置/版本等报文模型 |

## 依赖

JVM 库：`common-gson`、`common-utils-java`、`libmessagedecoder`、`common-log`。

## 协作

- **被调**：`core-cloud` 的 `DtCloudManager` / `DtCloudKeepingOnline` / `DtCloudOnceUploader`
- 产品差异（终端码、是否启用）在 `DtCloudProductProfile`，不在本模块

## 开发注意

- 仅在 `AppCapability.CN_NAV_SUBSIDY` 开启时由上层 `install` + `tick`。
- IMEI 由 Farm HTTP（`FarmBusiness.getImei`）换取，再交给本 SDK 连接。
