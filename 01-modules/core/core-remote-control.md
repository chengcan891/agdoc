# core-remote-control

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:core:core-remote-control` |
| 路径 | `core/core-remote-control` |
| 包名 | `com.sinognss.ag.core.remote.control` |
| 职责 | 向日葵/远程协助（投屏、保活、控制会话） |

## 关键入口

| 类 | 作用 |
|----|------|
| `RemoteControlController` | 远程会话总控 |
| `RemoteControlConfig` | 配置 |
| `RemoteControlUiBridge` | UI 桥接 |
| `MediaProjectionAndKeepAliveService` | 投屏与保活前台服务 |
| `ControlTypeProvider` / `ImageQualityProvider` | 控制类型与画质 |

## 依赖

- core：`core-global-data`
- 其他：common-res、common-utils-app；Oray Sunlogin SDK

## 协作

- 被 `component-home`、`app` 调用

## 开发注意

- 依赖系统 MediaProjection 授权；保活服务需符合前台服务规范。
- 远程能力与产品注册/权限策略相关，改动前确认业务开关。
