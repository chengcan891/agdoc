# cloud 协议层模块

> Gradle 群组：`settings.gradle` 中的 `:cloud:libcloud` / `:cloud:libdtcloud` / `:cloud:sino-cloud` / `:cloud:file-share`  
> 上层编排见 [core-cloud](../core/core-cloud.md)；端到端流程见 [cloud-flow](../../02-features/flows/cloud-flow.md)。

## 1. 模块一览

| 模块 | 路径 | 类型 | 一句话 |
|------|------|------|--------|
| [libcloud](./libcloud.md) | `cloud/libcloud` | JVM | 司南云 TCP SDK、报文编解码、登录/上传服务 |
| [libdtcloud](./libdtcloud.md) | `cloud/libdtcloud` | JVM | 常发大田补贴 TCP SDK |
| [sino-cloud](./sino-cloud.md) | `cloud/sino-cloud` | Android | 司南 HTTP 云（设备/文件/用户/固件相关 API） |
| [file-share](./file-share.md) | `cloud/file-share` | Android | 云文件分享（依赖 sino-cloud） |

## 2. 依赖关系

```text
app / component
    │
    ▼
core-cloud（编排）
    ├── cloud:libcloud        ← 司南 TCP
    └── cloud:libdtcloud      ← 大田 TCP

component-common / 文件交换 UI
    │
    ▼
cloud:file-share
    └── cloud:sino-cloud      ← HTTP 文件/用户 API
```

## 3. 与能力开关

| 能力 | 影响 |
|------|------|
| `AppCapability.ACCESS_CLOUD` | `SinoCloudManager.tick` / `DtCloudManager.tick` 提前 return；USB 差分模式选罗网 |
| `AppCapability.CN_NAV_SUBSIDY` | 才 `DtCloudManager.install`，周期才跑大田 |

## 4. 阅读建议

1. 先读 [core-cloud](../core/core-cloud.md) 与 [cloud-flow](../../02-features/flows/cloud-flow.md)。  
2. 再按通道下钻：司南 → `libcloud`；大田 → `libdtcloud`；文件分享 → `file-share` + `sino-cloud`。
