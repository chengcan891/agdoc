# 模块文档索引

> **本文目录职责**：「代码落在哪个模块」——职责、入口、依赖边界。  
> 用户路径 / 状态机 → [主流程](../00-overview/main-flows.md) · [flows](../02-features/flows/README.md)；  
> 依赖速查图 → [模块地图](../00-overview/module-map.md)。

按层分目录，一文一模块。

## core

| 文档 | 模块 | 一句话 |
|------|------|--------|
| [page-route](./core/page-route.md) | `:core:page-route` | 跨模块页面路由 |
| [core-global-data](./core/core-global-data.md) | `:core:core-global-data` | 全局设置与事件 |
| [core-app](./core/core-app.md) | `:core:core-app` | 运行时聚合入口 |
| [core-work](./core/core-work.md) | `:core:core-work` | 作业领域核心 |
| [core-work-map](./core/core-work-map.md) | `:core:core-work-map` | 作业地图渲染 |
| [core-device](./core/core-device.md) | `:core:core-device` | 设备域核心逻辑 |
| [core-gnss](./core/core-gnss.md) | `:core:core-gnss` | 差分/RTK |
| [core-map](./core/core-map.md) | `:core:core-map` | 通用矢量地图 |
| [core-isobus-data](./core/core-isobus-data.md) | `:core:core-isobus-data` | ISOBUS/ISOXML 数据 |
| [core-camera](./core/core-camera.md) | `:core:core-camera` | 车载摄像头 |
| [core-remote-control](./core/core-remote-control.md) | `:core:core-remote-control` | 远程协助 |
| [core-cloud](./core/core-cloud.md) | `:core:core-cloud` | 上云编排（司南/大田/罗网/Farm HTTP） |
| [core-unit](./core/core-unit.md) | `:core:unit` | 未落地占位说明 |

## cloud

见 [cloud/README](./cloud/README.md)

| 文档 | 模块 | 一句话 |
|------|------|--------|
| [libcloud](./cloud/libcloud.md) | `:cloud:libcloud` | 司南云 TCP SDK |
| [libdtcloud](./cloud/libdtcloud.md) | `:cloud:libdtcloud` | 大田补贴 TCP SDK |
| [sino-cloud](./cloud/sino-cloud.md) | `:cloud:sino-cloud` | 司南 HTTP 云 |
| [file-share](./cloud/file-share.md) | `:cloud:file-share` | 云文件分享 |

## component

| 文档 | 模块 | 一句话 |
|------|------|--------|
| [component-home](./component/component-home.md) | `:component:component-home` | 主壳与作业主界面 |
| [component-work](./component/component-work.md) | `:component:component-work` | 农田数据管理 UI |
| [component-device](./component/component-device.md) | `:component:component-device` | 车辆/机具/RTK UI |
| [component-setting](./component/component-setting.md) | `:component:component-setting` | 系统设置与升级 |
| [component-common](./component/component-common.md) | `:component:component-common` | 通用容器与文件/云交换 |
| [component-isobus](./component/component-isobus.md) | `:component:component-isobus` | ISOBUS 业务 UI |

## device

| 文档 | 模块 | 一句话 |
|------|------|--------|
| [device-common](./device/device-common.md) | `:device:device-common` | 设备层门面 |
| [device-board](./device/device-board.md) | `:device:device-board` | 501Pro 板卡 |
| [device-borad-ag502](./device/device-borad-ag502.md) | `:device:device-borad-ag502` | AG502 板卡 |
| [device-profile](./device/device-profile.md) | `:device:device-profile` | 设备能力模型 |
| [device-radio-data](./device/device-radio-data.md) | `:device:device-radio-data` | 电台枚举数据 |
| [device-radio-external](./device/device-radio-external.md) | `:device:device-radio-external` | 外置 USB 电台 |

## db

| 文档 | 模块 | 一句话 |
|------|------|--------|
| [db-manager](./db/db-manager.md) | `:db:db-manager` | 三库门面与 Track 切换 |
| [db-base](./db/db-base.md) | `:db:db-base` | Entity/DAO 契约 |
| [db-main](./db/db-main.md) | `:db:db-main` | 业务主库 |
| [db-track](./db/db-track.md) | `:db:db-track` | 轨迹库 |
| [db-user](./db/db-user.md) | `:db:db-user` | 用户配置库 |
