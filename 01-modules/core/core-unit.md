# core-unit（未落地）

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:core:unit`（settings.gradle 有 include） |
| 预期路径 | `core/unit` |
| 现状 | **目录与 Gradle 工程不存在** |

## 说明

单位换算能力实际位置：

| 位置 | 说明 |
|------|------|
| `core-app` → `AppUnitService` / `AppUnit` | 应用侧单位服务 |
| `common:common-unit` | 单位库（被 core-app api 依赖） |

## 文档建议

- 不要按「独立 core-unit 模块」写业务依赖。
- 单位相关改动查 `AppUnitService` 与 `common-unit`。
