# 旧数据迁移流程（AG501Pro → AG6.0）

> 对应代码：`app/.../launch/LaunchLegacyMigrationManager.kt`、`app/.../migration/legacy/*`  
> 挂接点：[启动流程](./launch-flow.md) 的 `DEVICE_INITIALIZING`（`WAIT_FOR_DEVICE`）  
> 工程内实现清单（更细的表映射）：`ag6.0/docs/ag501pro_to_ag60_migration_checklist.md`

## 1. 目标

在启动过程中，检测本机是否存在可迁移的 AG501Pro 历史数据；在 **AG6.0 目标库尚无业务数据** 时提示用户迁移；保证：

- 旧库**只读**（raw SQLite），不升级、不改写旧库内容  
- 失败可**回滚** AG6.0 目标库  
- 成功写 Marker，并可请求卸载旧包  
- 用户跳过或确认结果后，**恢复原启动分支**（当前为 `WAIT_FOR_DEVICE`）

## 2. 角色分工

| 类 | 职责 |
|----|------|
| `LaunchLegacyMigrationManager` | 启动侧：检测是否暂停、保存 pending、发 UI 状态、恢复启动 |
| `LaunchLegacyMigrationUiController` | LaunchActivity 弹窗：提示 / 进度 / 结果 |
| `LegacyMigrationCoordinator` | 检测 + 执行 + 回滚总控 |
| `LegacyMigrationSourceScanner` | 扫描旧数据源与指纹 |
| `LegacyTargetDatabaseInspector` | 检查 AG6.0 是否已有业务数据 |
| `Ag501ProDomesticMigrationAdapter` | 国内版导入 |
| `Ag501ProOverseasMigrationAdapter` | 国外版导入（适配器列表中优先） |
| `LegacyTargetDatabaseRollbackManager` | 目标库备份 / 恢复 |
| `LegacySourceDatabaseSnapshotManager` | 旧库归档到 AG6.0 目录 |
| `LegacyMigrationMarkerStore` | 成功 Marker |

## 3. 挂接时机（启动）

当前**唯一可达**挂接点：

```text
initializeSelectedModelAndWaitDevice
  → initAppFlavor 成功
  → canContinueLaunch(context, WAIT_FOR_DEVICE)
  → 若 false：暂停当前启动协程，发 UiState.Prompt
  → 用户跳过或确认结果后：continueLaunchAfterMigration → continueAfterModelInitialized
```

遗留挂接点（随 `initRunTime` **当前不可达**）：`ENTER_MAIN_SCREEN` → `enterMainAfterModelInitialized`。

## 4. 流程总图（三阶段）

### 4.1 启动检测与迁移提示

```mermaid
%%{init: {"themeVariables":{"fontSize":"18px"},"flowchart":{"useMaxWidth":false,"nodeSpacing":50,"rankSpacing":60}}}%%
flowchart TD
    A(["initAppFlavor 完成"]) --> B["LaunchLegacyMigrationManager<br/>canContinueLaunch"]
    B --> C["LegacyMigrationCoordinator<br/>detectPendingMigration"]
    C --> D["LegacyMigrationSourceScanner<br/>detectMigrationSource"]
    D --> E{"旧数据检测结果"}

    E -->|"未找到旧数据"| F["返回 true<br/>继续原启动流程"]
    E -->|"已有成功 Marker"| F
    E -->|"找到可迁移数据"| G["LegacyTargetDatabaseInspector<br/>inspectTargetDatabase"]

    G -->|"HAS_BUSINESS_DATA"| H["EXISTING_TARGET_DATA<br/>shouldPrompt=false"]
    H --> H1["不显示迁移入口"]
    H1 --> H2["不释放、不备份<br/>不重建 AG6.0 数据库"]
    H2 --> F

    G -->|"NO_BUSINESS_DATA"| I["保存 pendingSource / pendingContext<br/>pendingLaunchAction=WAIT_FOR_DEVICE"]
    I --> J["发布 UiState.Prompt"]
    J --> K["canContinueLaunch 返回 false<br/>暂停当前启动协程"]
    K --> L["LaunchLegacyMigrationUiController<br/>showMigrationPrompt"]

    L --> M{"用户选择"}
    M -->|"稍后迁移"| N["SKIP_MIGRATION"]
    N --> O(["进入 4.3 恢复启动"])
    M -->|"开始迁移"| P["START_MIGRATION"]
    P --> Q["UiState.Progress"]
    Q --> R(["进入 4.2 执行迁移"])
```

### 4.2 数据迁移、成功与回滚

```mermaid
%%{init: {"themeVariables":{"fontSize":"18px"},"flowchart":{"useMaxWidth":false,"nodeSpacing":50,"rankSpacing":60}}}%%
flowchart TD
    A(["收到迁移请求"]) --> B["LegacyMigrationCoordinator<br/>executeMigration"]
    B --> C["checkMigrationPreconditions"]
    C --> E{"执行前二次检查"}

    E -->|"已有成功 Marker"| F["MARKED_DONE"]
    E -->|"AG6.0 已有业务数据"| G["EXISTING_TARGET_DATA"]
    F --> RESULT
    G --> RESULT

    E -->|"允许迁移"| H["notifyPreparingStage"]
    H --> I["verifySourceUnchanged<br/>重新计算旧数据指纹"]
    I --> J{"源数据是否变化"}

    J -->|"已变化或无法识别"| FAIL["失败恢复"]
    J -->|"没有变化"| K["backupAndReinitializeTargetDatabase"]

    K --> K1["DBServiceManager.release"]
    K1 --> K2["createBackup"]
    K2 --> K3["reinitializeTargetDatabase"]

    K3 --> L["createSnapshot<br/>复制旧库及 WAL/SHM 到归档目录"]
    L --> M["importSourceSnapshot"]
    M --> N{"按 productId 选适配器"}

    N -->|"国内版"| CN["Ag501ProDomesticMigrationAdapter"]
    CN --> CN1["车辆、农具、校准"]
    CN1 --> CN2["田块和边界"]
    CN2 --> CN3["每条 Mission → WorkLine + Task"]
    CN3 --> CN4["轨迹绑定 FieldBlock / Task"]

    N -->|"国外版"| OS["Ag501ProOverseasMigrationAdapter"]
    OS --> OS1["多车辆和农具"]
    OS1 --> OS2["每车独立 VehicleParam"]
    OS2 --> OS3["Room 田块 / 线 / 任务"]
    OS3 --> OS4["各 Track_fieldId 轨迹库"]

    CN4 --> SUCCESS["completeSuccessfulMigration"]
    OS4 --> SUCCESS

    SUCCESS --> S1["writeSuccessMarkers"]
    S1 --> S2["写 AG6.0 主 Marker"]
    S2 --> S3["旧目录辅助 Marker<br/>不改旧数据库"]
    S3 --> S4["deleteBackup"]
    S4 --> S5["requestUninstall 旧应用"]
    S5 --> S6["writeReport → SUCCESS"]
    S6 --> RESULT

    K -.->|"异常"| FAIL
    L -.->|"异常"| FAIL
    M -.->|"异常"| FAIL
    CN -.->|"异常"| FAIL
    OS -.->|"异常"| FAIL
    S1 -.->|"异常"| FAIL

    FAIL --> R1["recoverFromMigrationFailure"]
    R1 --> R2["DBServiceManager.release"]
    R2 --> R3["restoreBackup"]
    R3 --> R4["reinitializeTargetDatabase"]
    R4 --> R5["deleteBackup + writeReport"]
    R5 --> R6["FAILED<br/>不写成功 Marker<br/>不请求卸载"]
    R6 --> RESULT

    RESULT["UiState.Result"] --> UI["showMigrationResult"]
    UI --> ACK["用户确认"]
    ACK --> END(["进入 4.3 恢复启动"])
```

### 4.3 恢复原启动分支

```mermaid
%%{init: {"themeVariables":{"fontSize":"18px"},"flowchart":{"useMaxWidth":false,"nodeSpacing":50,"rankSpacing":60}}}%%
flowchart TD
    A{"进入恢复的原因"}
    A -->|"稍后迁移"| B["SKIP_MIGRATION"]
    A -->|"确认迁移结果"| C["ACKNOWLEDGE_RESULT"]

    B --> D["continuePendingLaunch"]
    C --> D

    D --> E["读取 pendingContext / pendingLaunchAction"]
    E --> F["清理 pending* → UiState.Idle"]
    F --> G["LaunchViewModel.continueLaunchAfterMigration"]

    G --> I{"LaunchPostMigrationAction"}

    I -->|"ENTER_MAIN_SCREEN<br/>当前遗留"| J["enterMainAfterModelInitialized"]
    J --> J1["initMap + startMainService"]
    J1 --> J2["NAVIGATE_TO_MAIN"]

    I -->|"WAIT_FOR_DEVICE<br/>当前主路径"| K["continueAfterModelInitialized"]
    K --> K1["initMap + startMainService"]
    K1 --> K2["waitDeviceInitialized"]
    K2 --> L{"设备结果"}

    L -->|"超时"| M["DEVICE_INITIALIZATION_FAILED → 型号选择"]
    L -->|"成功"| N{"ENABLE_DEVICE_ACTIVATION"}
    N -->|"未启用"| WELCOME["WELCOME_INITIALIZING_AFTER_MODEL_SELECTION"]
    N -->|"已启用"| O{"是否已激活"}
    O -->|"是"| WELCOME
    O -->|"否"| Q["ACTIVATION → 完成后 WELCOME"]

    WELCOME --> R["onWelcomeProgressReady → NAVIGATE_TO_MAIN"]
    J2 --> HOME(["Home"])
    R --> HOME
```

## 5. UI 状态与用户操作

### 5.1 `LaunchLegacyMigrationUiState`

| 状态 | 含义 |
|------|------|
| `Idle` | 无迁移 UI |
| `Prompt(detection)` | 询问是否迁移 |
| `Progress(progress)` | 准备 / 导入 / 收尾进度 |
| `Result(result)` | 成功 / 失败 / 已标记 / 目标已有数据等 |

### 5.2 `LaunchLegacyMigrationUserAction`

| 操作 | 时机 | 效果 |
|------|------|------|
| `START_MIGRATION` | Prompt | 执行 `executeMigration` |
| `SKIP_MIGRATION` | Prompt | 不迁，直接恢复启动 |
| `ACKNOWLEDGE_RESULT` | Result | 确认结果后恢复启动 |

## 6. 硬约束（数据安全）

1. **目标库已有业务数据**：检测阶段 `shouldPrompt=false`；执行前再拦一次；**绝不** release/备份/重建。  
2. **旧库只读**：适配器只打开归档副本；现场旧目录除辅助 Marker 外不改库文件。  
3. **指纹二次校验**：用户点「开始」后重新扫描，源变化则失败回滚。  
4. **失败回滚**：restore 备份 → 重新 init DB → 不写成功 Marker、不卸载。  
5. **成功顺序**：写 Marker → 删备份 → 请求卸载 → 写报告。Marker 失败视为迁移失败。

## 7. 国内 / 国外适配器差异（概要）

| 维度 | 国内 `Ag501ProDomesticMigrationAdapter` | 国外 `Ag501ProOverseasMigrationAdapter` |
|------|----------------------------------------|----------------------------------------|
| 源库形态 | LiteOrm 风格主库表 | `SuperBullUser.db` + Room `Main/main.db` + `Track_<id>` |
| 作业模型 | Mission → 每条线一个 Task | Room Farm/Field/WorkLine/Task 直接映射 |
| 识别优先级 | 国外适配器在列表中更靠前；国内在存在 `Database` 目录时有互斥规则 | 排除 `/sdcard/AG` 避免误识 AG6.0 |

表级字段映射与验收项见工程内 `docs/ag501pro_to_ag60_migration_checklist.md`。  
已知问题（冷启动 / 进主页不下发 `calibrationParam` 的 gap/ratio/offsetC，待产品确认）及多车辆参数存储位置见同文档 **第 0 章（0.A / 0.B）**。旧全局姿态 → 每车 `calibrationParam.attitude*` 为预期迁移，**不**列入待确认缺陷。

## 8. 关键路径与产物

| 项 | 典型位置 |
|----|----------|
| AG6.0 DB 根 | `/sdcard/AG/Database` |
| 成功 Marker | `.../ag501pro_migration_marker.json`（及旧目录辅助） |
| 源归档 | `.../legacy_source_backup/<sourceHash>/` |
| 报告 | `.../legacy_migration_report_yyyyMMdd_HHmmss.json` |
| 旧包名 | `com.sinognss.sf.ag501pro` |
| AG6.0 包名 | `com.sinognss.agbull` |

## 9. 关键文件

| 路径 | 说明 |
|------|------|
| `app/.../launch/LaunchLegacyMigrationManager.kt` | 启动侧状态与恢复 |
| `app/.../launch/LaunchLegacyMigrationUiController.kt` | UI |
| `app/.../migration/legacy/LegacyMigrationCoordinator.kt` | 总控 |
| `app/.../migration/legacy/LegacyMigrationContracts.kt` | 契约模型 |
| `app/.../migration/legacy/Ag501ProDomesticMigrationAdapter.kt` | 国内 |
| `app/.../migration/legacy/Ag501ProOverseasMigrationAdapter.kt` | 国外 |
| `app/.../migration/legacy/LegacyReadOnlyDatabaseReader.kt` | 只读读库 |
| `app/.../migration/legacy/LegacyMigrationSupport.kt` | 备份/扫描/Marker 等支持类 |

## 10. 排查清单

| 现象 | 先查 |
|------|------|
| 有旧数据却不弹窗 | 是否已有 Marker；目标库是否 `HAS_BUSINESS_DATA`；适配器是否识别失败 |
| 弹窗后点开始失败 | 指纹是否变化；备份/导入日志；报告 JSON |
| 失败后库损坏感 | 是否走了 `recoverFromMigrationFailure`；DB 是否 reinit |
| 跳过迁移后卡死 | `continuePendingLaunch` 是否回调；`pendingLaunchAction` 是否为 `WAIT_FOR_DEVICE` |
| 成功后旧 App 还在 | 卸载权限 / 系统签名 / `PackageInstaller` 结果 |
