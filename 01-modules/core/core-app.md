# core-app

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:core:core-app` |
| 路径 | `core/core-app` |
| 包名 | `com.sinognss.ag.core.app` |
| 职责 | 应用运行时聚合入口；单位、注册、升级、自检、文件交换等跨业务服务 |

## 关键入口

| 类 | 作用 |
|----|------|
| `AppContext` | 运行时服务总入口（含 `initAppFlavorService`） |
| `AppUnitService` | 长度/面积/速度等单位 |
| `RegisterService` | 注册与激活 |
| `UpdateManager` | 应用升级 |
| `AppStatueCheckService` | 开机/驾驶状态自检 |
| `AppSystemDirService` | 系统目录 |
| `LanguageManager` | 语言切换（禁止重启 Activity） |
| `UPanManager` | U 盘管理 |
| `CommonFileImportExecutor` / `CommonFileExportExecutor` | 通用导入导出 |

## 依赖（core 相关）

- api：`core-work`、`core-device`、`core-gnss`、`core-map`
- implementation：`core-global-data`、`page-route`、`core-isobus-data`
- 另依赖 common / db / cloud / device-common 等

## AppContext 聚合

```text
AppContext
├── appUnitService
├── workService          → WorkService.instance
├── vehicleService       → VehicleContextService
├── materialService      → MaterialContextService
├── diffService          → DiffService
└── appFlavorService
```

`initRuntimeService()` 顺序：单位 → 注册 → 车辆 → 物料 → 作业 → 网络检测。

## 开发注意

- UI/组件优先通过 `AppContext` 取运行时服务，避免各处 new。
- 语言切换必须 ViewBinding 动态刷新，禁止重启 Activity。
- 软件特性由 `AppCapabilityUpdater` 在设备初始化后重算，清单见 [三套特性](../../02-features/capability-and-device-feature.md)。
