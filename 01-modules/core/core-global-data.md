# core-global-data

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:core:core-global-data` |
| 路径 | `core/core-global-data` |
| 包名 | `com.sinognss.ag.core.global.data` |
| 职责 | 应用级全局设置/作业上下文持久化，以及跨模块事件 |

## 关键入口

| 类 | 作用 |
|----|------|
| `AppGlobalDataManager` | 全局数据总入口 |
| `AppGlobalSettingsManager` | 全局设置读写 |
| `AppGlobalWorkManager` | 全局作业相关持久数据 |
| `AppGlobalSettingKey` / `AppGlobalWorkKey` | 键定义 |
| `AppGlobalSettingWrapper` / `AppGlobalWorkWrapper` | 便捷封装 |
| `FlowBus` | 基于 Flow 的事件总线 |
| `AppGlobalEvent` | 全局事件定义（如 WorkInfoChanged） |
| `CloudConfig` / `CloudAddressInquirer` | 云地址配置 |

## 依赖

- project：`libdata`、`common-utils-app`、`common-res`、`libhttp`、`page-route`
- 被绝大多数 core / component 依赖

## 核心能力

1. 全局设置持久化（含 `WORK_INFO` 等）
2. 跨模块事件分发（优先生命周期感知注册）
3. 显示模式、驾驶模式、相机配置等 DTO

## 开发注意

- FlowBus 用于跨组件事件，不要当单页状态存储。
- 键新增需同步 Key 定义，避免魔法字符串。
