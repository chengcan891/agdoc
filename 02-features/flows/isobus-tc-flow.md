# ISOBUS VT / TC 作业联动流程

> 对应代码：`ISOBUSLoader`（外部 isobus-core）、`IsobusTcWorkController`、`IsobusVtFragment`  
> 作业选择触发：[作业主流程](./work-main-flow.md)  
> 农具切换触发：[车辆农具参数流程](./vehicle-param-flow.md)

## 1. 目标

说明 VT/TC 如何在 Home 拉起，以及作业对象（任务 / 农具 / 处方等）变化时 TC 任务如何导出并重启。

## 2. 角色

| 类 | 职责 |
|----|------|
| `ISOBUSLoader` | 外部模块：初始化 ISOBUS、提供 VT View、启停 VT/TC |
| `ISOBUSWorkManager` | 外部模块：任务选择 / startTask / stopTask |
| `IsobusVtFragment` | VT UI 容器；系统就绪后 `startVt` + `startTc` |
| `IsobusTcWorkController` | 作业数据变更 → 导出 ISO XML → 重启 TC 任务 |
| `AgIsoDataService` | `exportTaskToIsobus` 等导出 |
| `AgIsoGNSSService` | Home 初始化后启动 ISO GNSS |
| `HomeContainerActivity` | `ISOBUSLoader.initISOBUS(this)` |

## 3. VT / TC 启动

```mermaid
flowchart TD
    A(["HomeContainerActivity.initView"]) --> B["ISOBUSLoader.initISOBUS(activity)"]
    B --> C["用户进入 ISOBUS VT 页<br/>IsobusVtFragment"]
    C --> D["嵌入 ISOBUSLoader.getISOBUSView QML"]
    D --> E["onSystemInitFinished"]
    E --> F["ISOBUSWorkManager.startVt"]
    E --> G["ISOBUSWorkManager.startTc"]
    G --> H(["TC running，可接收作业联动"])
```

补充：

- 屏幕关闭 / VT 进入后台时，可能隐藏 QML Frame（省资源）  
- Home 设备初始化对话框结束后启动 `AgIsoGNSSService`

## 4. TC 作业联动（核心）

### 4.1 触发源

| 触发 | 典型 `TcWorkDataChange` |
|------|-------------------------|
| `WorkSelectionCoordinator.updateSelection` | `TaskApplied`（任务切换） |
| `VehicleContextService.setFarmTool` | `FarmToolChanged` |
| 处方 / 控制信息变更 | 对应 change 类型 |
| TC 连接就绪 | 需要用最新作业数据启动 |

### 4.2 重启流程

```mermaid
flowchart TD
    A(["onWorkDataChanged(context, change)"]) --> B["resolveTaskForRestart"]
    B --> C{"是否需要重启 TC 任务?"}
    C -->|否| Z(["结束 / 无操作"])
    C -->|是| D{"TC 是否 running?"}
    D -->|否| F["restartTaskWithLatestIsoXml 失败返回<br/>不静默成功"]
    D -->|是| E["stopTask"]
    E --> P["prepareTaskDataForTC<br/>AgIsoDataService.exportTaskToIsobus"]
    P -->|导出失败| X(["失败：不 startTask"])
    P -->|成功 isTaskDataPreparedForTc| S["ISOBUSWorkManager<br/>selectTask + startTask"]
    S --> OK(["TC 任务已用最新 ISO 数据运行"])
```

要点：

- **TC 未 running**：不假装成功  
- **导出失败**：绝不 `startTask`  
- 农具 offset 可能与 `VehicleContextService.getCurrentOrDefaultFarmTool()` / TC ControlInfo 合并后再用

## 5. 与作业域边界

```text
作业选择 / 农具变更（core-work）
    → IsobusTcWorkController（core-isobus-data）
    → 导出 XML（AgIsoDataService）
    → ISOBUSWorkManager（外部 isobus-core）
```

UI 与 VT 页面在 `component-isobus`；不要从作业 UI 直接操作外部 `ISOBUSWorkManager` 绕过 Controller。

## 6. 失败与排查

| 现象 | 先查 |
|------|------|
| VT 黑屏 | `initISOBUS`；Fragment 是否拿到 View；屏幕状态 |
| 换任务 TC 不更新 | `onWorkDataChanged` 是否调用；TC running；导出结果 |
| 换农具后 TC 异常 | `FarmToolChanged`；offset 合并；导出耗时 |
| ISO GNSS 无数据 | `AgIsoGNSSService.start` 是否在设备 init 之后 |

## 7. 关键文件

| 路径 | 说明 |
|------|------|
| `component-home/.../HomeContainerActivity.kt` | initISOBUS |
| `component-isobus/.../IsobusVtFragment.kt` | VT 页 |
| `core/core-isobus-data/.../IsobusTcWorkController.kt` | TC 联动 |
| `core/core-work/.../WorkSelectionCoordinator.kt` | 任务变更触发 |
| `core/core-work/.../VehicleContextService.kt` | 农具变更触发 |
| 外部 `com.sinognss.core.isobus.core.*` | Loader / WorkManager |
