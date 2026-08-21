# 三库与 Track 切换流程

> 对应代码：`DBServiceManager`、`WorkSelectionCoordinator`  
> 启动初始化：[启动流程](./launch-flow.md) `initAppFlavor`  
> 轨迹消费：[作业轨迹流程](./work-track-flow.md)

## 1. 目标

说明 Main / User / Track 三库如何创建，以及换田块时 Track 库如何安全切换。

## 2. 三库职责

| 库 | 接口 | 典型路径 | 内容 |
|----|------|----------|------|
| Main | `IMainDataBase` | `/sdcard/AG/Database/Main/main.db` | 农场/田块/任务/作业线/边界等 |
| User | `IUserDatabase` | `/sdcard/AG/Database/User/SuperBullUser.db` | 车辆/农具/校准/激活等 |
| Track | `ITrackDatabase` | `Track_Default` 或 `Track_<fieldId>/track.db` | 轨迹线/点/图形/面积 |

门面：`com.siongnss.ag.db.manager.DBServiceManager`。

## 3. 初始化

```mermaid
flowchart TD
    A(["AppLaunchInitializer.initAppFlavor"]) --> B{"AG_TYPE != NONE?"}
    B -->|否| X(["不 init DB，返回 false"])
    B -->|是| C["DBServiceManager.init(app, dbDir)"]
    C --> M["ApplicationDatabase → Main"]
    C --> U["AppUserDatabase → User"]
    C --> T["AppTrackDatabase → 默认 Track"]
    T --> R(["AppContext.initRuntimeService<br/>WorkService.init 再按田块绑定 Track"])
```

工厂模式 / 切目录前必须 `release()` 关闭三库。

## 4. Track 切换流程

```mermaid
flowchart TD
    S(["WorkService.updateSelection<br/>田块变化"]) --> P["WorkSelectionCoordinator<br/>syncPersistedAndRefreshTrackIfNeeded"]
    P --> Q["prepareTaskContextSwitch<br/>停录轨迹 / 取消 pending"]
    Q --> B["bindTrackDb(fieldBlockId)"]
    B --> D{"fieldId > 0?"}
    D -->|否| DEF["setDefaultTrackDb"]
    D -->|是| SET["setTrackDb(fieldId)"]
    DEF --> C
    SET --> C["close 旧 Track → init 新目录 Track"]
    C --> T["WorkTrackManager.session.onTaskChanged<br/>清/重载历史轨迹"]
    T --> E["WorkInfoChangedEvent → 地图刷新"]
```

`DBServiceManager.setTrackDb`：

1. `fieldId <= 0` → 默认库  
2. 否则 `AppTrackDatabase.closeDataBase()` → 引用置空 → 按 `DBConstant.fieldTrackDir` 重建  

## 5. release（切换存储根）

```text
DBServiceManager.release()
  → close Main / User / Track
  → 清空 application / dbRootPath 引用
```

调用场景：`AppLaunchInitializer.releaseStorageLayers()`（工厂切换、重新 initFlavor）。

## 6. 硬约束与坑

| 约束 | 说明 |
|------|------|
| 未 init 访问 Main | 抛 `MainDB has not init` |
| Track 切换窗口 | close→init 间隙避免并发读写；业务经轨迹命令队列串行 |
| 型号未选 | 不打开业务库，防污染 |
| 迁移流程 | 备份前会 `release`，失败再 restore + reinit（见迁移文档） |

## 7. 排查

| 现象 | 先查 |
|------|------|
| 轨迹串田 | `setTrackDb` 是否与当前 fieldId 一致 |
| 换田后轨迹空 | `onTaskChanged` 是否重载历史；任务 id |
| 数据库异常关闭 | 是否有未配对的 `release` / 双开路径 |
| 工厂数据混入正常模式 | `deleteFactoryRootIfExists` / 目录是否切对 |

## 8. 关键文件

| 路径 | 说明 |
|------|------|
| `db/db-manager/.../DBServiceManager.kt` | 三库门面 |
| `db/db-base/.../DBConstant` | 目录规则 |
| `app/.../AppLaunchInitializer.kt` | init / release |
| `core-work/.../WorkSelectionCoordinator.kt` | 换田绑定 Track |
