# core-cloud

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:core:core-cloud` |
| 路径 | `core/core-cloud` |
| 包名 | `com.sinognss.ag.core.cloud` |
| 职责 | 上云业务编排：司南云保活/同步/下发、大田补贴、罗网保活、Farm HTTP |

## 关键入口

| 类 | 作用 |
|----|------|
| `CloudService` | 6s 周期调度总入口（司南 / 本地同步 / 实时任务 / 参数版本 / 罗网 / 大田） |
| `SinoCloudManager` | 司南云保活与实时任务上报 |
| `DtCloudManager` | 大田补贴（常发）保活、作业开始/结束、IMEI |
| `LuoWangCloudManager` | 罗网差分云保活 |
| `LocalDataSynchronizer` | 本地车辆/农具/参数/田块/任务上云 |
| `FarmBusiness` / `FarmApiService` | Farm HTTP（换 IMEI、田块任务同步等） |
| `sino/issue/*` | 云端下发落地（农场、田块、注册码、差分、车辆参数等） |

## 依赖

- 协议/SDK：`cloud:libcloud`、`cloud:libdtcloud`
- 领域：`core-work`、`core-gnss`、`core-app`、`core-global-data`
- 设备/数据：`device-common`、`device-profile`、`db-base`、`db-manager`
- 能力开关：`common-flavor`（`ACCESS_CLOUD` / `CN_NAV_SUBSIDY`）

## 协作

- **被调**：`app` 的 `MainService`（`install` + `CloudService.start`）
- **调用**：`SinoCloudService`（libcloud）、`ChangFaCloudService`（libdtcloud）、`WorkService` / `WorkTrackManager`、`DiffClient`、`DBServiceManager`
- **宿主注入**：`SinoCloudHost` / `DtCloudHost` 由 app 实现（铭牌、到期时间等）

## 包结构

```text
com.sinognss.ag.core.cloud
├── CloudService.kt              # 周期调度
├── sino/                        # 司南云编排 + upload + issue
├── dt/                          # 大田补贴编排
├── luowang/                     # 罗网保活
├── http/                        # Farm HTTP 客户端
└── register/                    # 注册码相关
```

## 开发注意

- 能力开关：`ACCESS_CLOUD` 控制司南同步；`CN_NAV_SUBSIDY` 控制是否 `DtCloudManager.install/tick`。
- 协议细节在 `cloud/lib*`；本模块只做业务编排与本地落库。
- 下发监听在 `MainService` 注册 `CloudDataIssueListener`，真正写库在 `sino/issue/*`。

详细流程见 [cloud-flow.md](../../02-features/flows/cloud-flow.md)。
