# 工厂模式存储切换流程

> 对应代码：`AppLaunchInitializer.initFactory` / `isInFactoryMode`、`AppContext.appSystemDirService`  
> 挂接：[启动流程](./launch-flow.md) 型号选择阶段可能触发 `initFactory`  
> 数据库：[三库与 Track 切换](./db-track-switch-flow.md)

## 1. 目标

说明工厂模式如何使用独立存储根，避免与终端用户数据互相污染。

## 2. 两种模式

| 模式 | 存储 | 行为要点 |
|------|------|----------|
| 工厂模式 | 工厂目录（`isUsingFactoryDir`） | `initFactory` 切工厂根；**不删**工厂数据 |
| 终端用户模式 | 正常 `/sdcard/AG` 等根 | 若存在工厂根则 `deleteFactoryRootIfExists`，再 `initSystemDir` |

## 3. 切换流程

```mermaid
flowchart TD
    A(["需要工厂存储"]) --> B["AppLaunchInitializer.initFactory"]
    B --> C["AppContext.initFactory → 工厂目录"]
    C --> D["releaseStorageLayers"]
    D --> D1["AppGlobalDataManager.release"]
    D --> D2["DBServiceManager.release"]
    D1 --> E["AppGlobalDataManager.init(工厂 dbDir)"]
    D2 --> E

    N(["initAppFlavor(inFactoryMode)"]) --> F{"inFactoryMode?"}
    F -->|是| G{"已在工厂目录?"}
    G -->|否| B
    G -->|是| H["继续 Flavor/DB/Runtime"]
    F -->|否| I["deleteFactoryRootIfExists"]
    I --> J["initSystemDir 正常根"]
    J --> K["release + 重建 GlobalData + DB"]
    K --> H
```

`isInFactoryMode()` = `appSystemDirService.isUsingFactoryDir()`。

## 4. 与启动状态机关系

- 型号选择页可提前 `LaunchViewModel.initFactory()`（工厂初始化 Job）  
- 权限通过后 `initializeSelectedModelAndWaitDevice` 会 `factoryInitJob?.join()`，再保存型号并 `initAppFlavor`  
- `AG_TYPE == NONE` 时仍不打开业务 DB

## 5. 风险与约束

| 点 | 说明 |
|----|------|
| 必须先 release | 切换目录前关闭全局存储与三库，防句柄指错路径 |
| 用户模式清工厂根 | 避免工厂残留污染正式数据 |
| 迁移 | 迁移读写的是正式 AG6.0 目标库；工厂模式场景需单独确认产品策略 |

## 6. 排查

| 现象 | 先查 |
|------|------|
| 工厂数据出现在用户模式 | `deleteFactoryRootIfExists` 是否执行；当前根路径日志 |
| 切模式后 DB 异常 | 是否漏 `release`；是否双开 |
| 型号确认卡住 | `factoryInitJob` 是否未结束 |

## 7. 关键文件

| 路径 | 说明 |
|------|------|
| `app/.../AppLaunchInitializer.kt` | initFactory / initAppFlavor |
| `core-app/.../AppContext.kt` | `initFactory` / `appSystemDirService` |
| `core-app/.../system/AppSystemDirService` | 目录实现 |
| `app/.../launch/LaunchViewModel.kt` | `initFactory` Job |
