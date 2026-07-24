# core-isobus-data

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:core:core-isobus-data` |
| 路径 | `core/core-isobus-data` |
| 包名 | `com.sinognss.ag.core.isobus.data` |
| 职责 | AG 业务侧 ISOBUS/ISOXML 数据导出、处方图与 TC 任务同步 |

## 关键入口

| 类 | 作用 |
|----|------|
| `AgIsoDataService` | 按任务导出 TASKDATA |
| `IsobusTcWorkController` | TC 任务/处方/农具变更同步 |
| `IsobusFileController` | 输出目录与文件准备 |
| `IsoXmlImportService` / `IsoXmlExportService` | ISOXML 导入导出 |
| `AgIsoXmlMapper` | AG 实体 ↔ ISOXML |
| `PrescriptionDataRepository` / `PrescriptionPreviewService` | 处方图 |
| `AgIsoGNSSService` | ISOBUS 侧 GNSS |

## 依赖

`common-isoxml`、utils、db-base、db-manager、device-common、communication-common。  
**不依赖其他 core。**

## 协作

- `WorkSelectionCoordinator` 任务变更时通知 `IsobusTcWorkController`
- UI：`component-isobus`、`component-work`（处方图）等

## 开发注意

- 数据契约与 UI 分离：本模块不负责 VT 画面渲染。
- 导出路径/权限注意与 `AppSystemDirService` 目录约定一致。
