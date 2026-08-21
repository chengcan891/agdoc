# 上云流程

> 对应代码：`MainService`、`core-cloud`、`cloud/libcloud`、`cloud/libdtcloud`  
> 模块说明：[core-cloud](../../01-modules/core/core-cloud.md)、[cloud 索引](../../01-modules/cloud/README.md)  
> 能力开关：[capability-and-device-feature](../capability-and-device-feature.md)

## 1. 目标

说明设备进主界面后，**司南云 / 大田补贴 / 罗网 / 文件分享**如何启动、周期跑什么、云端下发如何落地。

## 2. 角色

| 类 | 职责 |
|----|------|
| `MainService` | 进程级安装：Host 注入、注册下发监听、`CloudService.start` |
| `CloudService` | 默认每 **6s** 调度各云通道 |
| `SinoCloudManager` | 司南 TCP 保活 + 实时任务 |
| `LocalDataSynchronizer` | 本地缓存参数/田块/任务上云 |
| `DtCloudManager` | 大田 IMEI、保活、作业开始/结束 |
| `LuoWangCloudManager` | 罗网位置保活 |
| `SinoCloudService` / `ChangFaCloudService` | 协议 SDK |
| `CloudDataIssueListener` | 云端下发回调 → `sino/issue/*` 写库 |

## 3. 启动时序

```mermaid
sequenceDiagram
    participant MS as MainService
    participant SC as SinoCloudManager
    participant DT as DtCloudManager
    participant LW as LuoWangCloudManager
    participant CS as CloudService
    participant SDK as SinoCloudService

    MS->>MS: setCloudDataIssueListener
    MS->>SC: install(SinoCloudHost, DiffClient)
    alt CN_NAV_SUBSIDY
        MS->>DT: install(DtCloudHost)
    end
    MS->>LW: install(LuoWangClient)
    MS->>CS: new CloudService + start()
    loop 每 6s
        CS->>SC: tick()
        CS->>CS: LocalDataSynchronizer.synchronize()
        CS->>CS: updateRealTaskInfo / UploadParamVersion
        CS->>LW: tick()
        alt CN_NAV_SUBSIDY
            CS->>DT: tick()
        end
    end
    SC->>SDK: keepingOnline / upload
```

入口代码：`MainService.startCloudAndQueryDeadTime()`（设备 `initDevice` 并行进行，云不阻塞串口初始化）。

## 4. CloudService 一周期做什么

```mermaid
flowchart TD
    T["CloudService.tick 6s"] --> A["SinoCloudManager.tick"]
    T --> B["LocalDataSynchronizer.synchronize"]
    T --> C["updateRealTaskInfo 最多 30s"]
    T --> D["UploadParamVersion"]
    T --> E["LuoWangCloudManager.tick"]
    T --> F{"CN_NAV_SUBSIDY?"}
    F -->|是| G["DtCloudManager.tick"]
    F -->|否| H["跳过"]
```

| 步骤 | 能力门槛 | 主要动作 |
|------|----------|----------|
| 司南 tick | `ACCESS_CLOUD` | 组 `CloudSyncInfo` → 保活；在线则报授权状态 |
| 本地同步 | 田块/任务 HTTP 可不依赖在线；参数上传需 `SinoCloudService.onLine` | 车/具/基础/高级参数；Farm HTTP 同步田块任务 |
| 实时任务 | 司南在线 + 任务有 `cloudUid` | 面积/姿态/速度/解状态 |
| 罗网 | 已 install 客户端 | 推位置保活 |
| 大田 | `CN_NAV_SUBSIDY` + `ACCESS_CLOUD` + 产品启用 | 换 IMEI → 连接 → ICCID/版本 → 驾驶开始/结束 |

## 5. 三条云通道对照

```mermaid
flowchart LR
    subgraph Sino["司南云"]
        S1["libcloud TCP"] --> S2["保活 / 上传 / 下发"]
        S3["Farm HTTP"] --> S4["IMEI / 田块任务"]
    end

    subgraph DT["大田补贴"]
        D1["Farm HTTP 换 IMEI"] --> D2["libdtcloud TCP"]
        D2 --> D3["作业开始/结束 + 轨迹"]
    end

    subgraph LW["罗网"]
        L1["LuoWangClient"] --> L2["位置保活"]
    end

    subgraph FS["文件分享"]
        F1["file-share"] --> F2["sino-cloud HTTP"]
    end
```

| 通道 | 协议模块 | 编排入口 | 典型业务 |
|------|----------|----------|----------|
| 司南 | `libcloud` + Farm HTTP | `SinoCloudManager` | 设备在线、参数同步、任务上报、云端下发 |
| 大田 | `libdtcloud` | `DtCloudManager` | 补贴报备、作业生命周期 |
| 罗网 | 差分客户端 + libcloud 辅助 | `LuoWangCloudManager` | 罗网差分通道保活 |
| 文件分享 | `sino-cloud` + `file-share` | UI / `FileSharaConfig` | 文件上传下载分享（**不进 6s tick**） |

## 6. 云端下发落地

`MainService` 注册 `CloudDataIssueListener` 后：

| 下发类型 | 处理类 | 结果 |
|----------|--------|------|
| 农场 | `IssueFarm` | 写入 Main 库 |
| 田块 | `IssueFieldInfo` | 写入 Main 库 |
| 注册码 | `CloudRegisterCode` | 调 `LegacyRegister` |
| 官方注册码 | `CloudOfficialRegisterCode` | 平板 SN + 注册 |
| 网络差分 | `CloudNetDiff` | 应用到 `DiffClient` |
| 车辆/基础/高级参数 | `CloudCarParam` 等 | 写用户库/缓存 |

```mermaid
flowchart LR
    SDK["SinoCloudService 解码"] --> L["CloudDataIssueListener"]
    L --> I["core-cloud/sino/issue/*"]
    I --> DB["DBServiceManager / DiffClient"]
```

## 7. 失败与开关

| 情况 | 行为 |
|------|------|
| `ACCESS_CLOUD=false` | 司南/大田 tick 直接 return；本地参数上传不走 TCP |
| `CN_NAV_SUBSIDY=false` | 不 install 大田，周期不 tick |
| 司南未在线 | 实时任务/部分参数上传跳过；田块任务仍可走 HTTP |
| SN 为空 | 大田换不到 IMEI，本周期跳过连接 |
| tick 内异常 | `runSafely` 吞掉，下一周期继续 |

## 8. 相关文件

| 步骤 | 路径 |
|------|------|
| 启动 | `app/.../MainService.kt` |
| 周期 | `core/core-cloud/.../CloudService.kt` |
| 司南 | `.../sino/SinoCloudManager.kt`、`LocalDataSynchronizer.kt` |
| 大田 | `.../dt/DtCloudManager.kt`、`DtCloudProductProfile.kt` |
| 罗网 | `.../luowang/LuoWangCloudManager.kt` |
| 下发 | `.../sino/issue/*` |
| Host | `app/.../cloud/sino/SinoCloudHostImpl.kt`、`DtCloudHostImpl.kt` |
| 文件分享初始化 | `AppLaunchInitializer` → `FileSharaConfig.initConfig` |

## 9. 设计遗留 / 注意

1. 文件分享与 TCP 业务云是两套路径，不要混查。  
2. `onUpdate`（云端升级消息）在 `MainService` 监听里目前为空实现。  
3. 大田是否启用另受 `DtCloudProductProfile.isDtSubsidyEnabled()` 约束（当前等同补贴能力开关）。
