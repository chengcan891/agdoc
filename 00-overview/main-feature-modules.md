# 主要功能模块说明（按分层方法读代码）

> **本文职责（空间/领域）**：各业务域落在哪一层、读代码从哪个类进、主要遗留。  
> **不是**时间线文档——四段用户路径见 [主流程总览](./main-flows.md)；状态机见 [flows](../02-features/flows/README.md)。  
> 方法抽象见 [分层方法](./layering-method.md)、[落类指南](./feature-implementation-guide.md)。

## 1. 怎么用本文

| 你想… | 做法 |
|-------|------|
| 读某功能代码 | 先看下文「分层落点」表，再进「读代码入口」 |
| 改某功能 | 对照落类指南：UI/VM 只到 Service，不穿透 DAO/协议 |
| 判断现状是否合理 | 看各节「不合理 / 遗留」；汇总见文末 §14 |

**六层速记**：L0 应用壳 → L1 UI → L2 领域 → L3 能力适配 → L4 持久化 → L5 基础。

```text
用户意图
  → L1 Fragment + ViewModel
  → L2 Service / Manager（会话与编排）
  → L3 设备/云/算法 或 L4 DAO
```

---

## 2. 主要功能域总览

```text
                    ┌──────────── 横切 ────────────┐
                    │ 路由 / 能力开关 / 语言主题 / 三库 │
                    └──────────────┬───────────────┘
                                   │
┌──────────┐   ┌──────────┐   ┌────▼─────┐   ┌────────────┐
│ ① 冷启动  │→ │ ② Home   │→ │ ③ 作业域  │→ │ ④ 采点/驾驶 │
│ Launch   │   │ 运行时   │   │ 选对象   │   │ + 地图轨迹 │
└──────────┘   └────┬─────┘   └────┬─────┘   └─────┬──────┘
                    │              │               │
         ┌──────────┼──────────────┼───────────────┼──────────┐
         ▼          ▼              ▼               ▼          ▼
      设备连接    差分 RTK      车辆农具         ISOBUS      上云
```

| # | 功能域 | 复杂度 | L1 典型 | L2 门面 | L3 / L4 |
|---|--------|--------|---------|---------|---------|
| 1 | 冷启动 | 复杂 | `app` Launch | `AppLaunchInitializer` / `AppContext` | Flavor、DB、设备 |
| 2 | Home 运行时 | 复杂 | `component-home` | `HomeRunTimeInitViewModel` → 各 Service | 地图、差分、算法 |
| 3 | 作业选择 / 采点 / 驾驶 | 复杂 | home + work | **`WorkService`** | 算法、板卡、Track 库 |
| 4 | 作业地图 / 轨迹 | 复杂 | home 地图区 | `WorkMap*` / `WorkTrackManager` | `libagmap` / Track DAO |
| 5 | 设备连接 | 复杂 | device / home | `CommonDeviceService` | board / Hub / radio |
| 6 | 差分 RTK | 复杂 | device 设置 | `DiffService` | NTRIP / 电台 / 罗网 |
| 7 | 车辆农具 | 中等 | device | `VehicleContextService` | User 库 |
| 8 | 三库持久化 | 中等 | （无独立 UI） | `DBServiceManager` | Main/User/Track |
| 9 | ISOBUS | 复杂 | `component-isobus` | ISOBUS Loader / TC 控制器 | isobus-data |
| 10 | 上云 | 复杂 | common / home | `CloudService` + *CloudManager | libcloud / HTTP |
| 11 | 页面路由 | 中等 | 各 PageLoader | `PageRoute` | — |
| 12 | 软件特性 / Hub 特性 / 报文特性 | 中等 | 多处门控 | `AppFlavorService` / `DeviceProfile` / `HubCapabilityManager` | Flavor SPI / Hub 6010 / Hub 6070 |
| 13 | 设置 / 语言主题 | 简单～中等 | `component-setting` | 全局设置门面 | DataStore 等 |
| 14 | 远程协助 / 相机 | 中等 | setting / home | `core-remote-control` / `core-camera` | 对应 SDK |

---

## 3. ① 冷启动（Launch）

| 项 | 说明 |
|----|------|
| 业务 | 语言/协议/型号/权限 → Flavor+DB+运行时 → 等设备 → 欢迎页 → Home |
| 分层 | **L0** 主导；初始化触及 L2/L3/L4 |
| 落类 | Activity + ViewModel + Initializer（编排）+ 旁路迁移 Coordinator |

**分层落点**

| 层 | 落点 |
|----|------|
| L0 | `LaunchActivity`、`LaunchViewModel`、`AppLaunchInitializer`、`MainService` |
| L2 | `AppContext.initRuntimeService`、`WorkService.init` |
| L3/L4 | Flavor SPI、`DBServiceManager`、设备等待 |

**读代码入口**

1. `app/.../launch/LaunchViewModel`（状态机）  
2. `app/.../init/AppLaunchInitializer`  
3. 迁移：`core-legacy-migration` + Launch 旁路  

**详细文档**：[launch-flow](../02-features/flows/launch-flow.md)、[legacy-migration-flow](../02-features/flows/legacy-migration-flow.md)

**不合理 / 遗留**

- `WELCOME_INITIALIZING` + `initRunTime`（`ENTER_MAIN_SCREEN`）在状态表存在，**当前无入口，不可达**；读代码时勿当主路径。
- 启动编排大量留在 **L0 `app`**，与「新业务进 component+core」原则不完全一致（历史可接受，扩展启动逻辑时优先下沉）。

---

## 4. ② Home 运行时

| 项 | 说明 |
|----|------|
| 业务 | 进主壳后补齐：地图显示、再等设备、车辆/安全参数、算法中心、恢复驾驶、差分 |
| 分层 | **L1** 编排启动；真正会话在 **L2** |
| 落类 | Container Activity + 专用 Init ViewModel + 调用既有 Service（少新建类） |

**分层落点**

| 层 | 落点 |
|----|------|
| L1 | `HomeContainerActivity`、`HomeRunTimeInitViewModel`、作业主界面 Fragment |
| L2 | `WorkAlgorithmCenter`、`DiffService`、`VehicleContextService`、`WorkService` |
| L3 | 地图引擎、设备门面 |

**读代码入口**：`component-home` → `HomeRunTimeInitViewModel.initRunTime()`  

**详细文档**：[home-runtime-init-flow](../02-features/flows/home-runtime-init-flow.md)

**不合理 / 遗留**

- Launch 与 Home **两段初始化**，职责靠约定划分；新人易在两边重复查「设备/差分何时就绪」。以 flows 文档的阶段表为准。
- `HomeWorkContainerViewModel.deviceFeatureTypeChanged` 为空实现（Feature 变更未真正驱动 UI）。

---

## 5. ③ 作业域（选择 / 采点 / 驾驶）— 核心

| 项 | 说明 |
|----|------|
| 业务 | 选农场/田/任务/线/边界；采点会话；自动驾驶生命周期；状态互斥 |
| 分层 | **L2 `WorkService` 为绝对门面**；L1 只发意图 |
| 落类 | 多 Fragment/VM + 一个上帝级 Service + Survey/Pilot Builder + StateController |

**分层落点**

| 层 | 落点 |
|----|------|
| L1 | `component-work`（农田数据管理）、`component-home`（作业操作条/主图） |
| L2 | `WorkService`、`WorkStateController`、`WorkSurveySessionManager`、`WorkPilotLifecycleManager`、`SurveyServiceBuilder` / `PilotServiceBuilder`、`WorkAlgorithmCenter` |
| L4 | Main（对象）+ Track（轨迹）经 `DBServiceManager`；选中态 `WorkInfo` |

**标准调用链（对照落类指南「复杂」）**

```text
作业 UI / Home 操作
  → ViewModel
  → WorkService.updateSelection / startSurvey* / initPilotSession / startPilotDriving
  → Survey|Pilot 实现 + AlgorithmCenter + Track/Main DAO
  → LiveData / 事件回推 UI、地图
```

**读代码入口**：`core/core-work/.../WorkService.kt` → 再跟对应 Manager / Builder  

**详细文档**：[work-service](../02-features/work-service.md)、[work-main-flow](../02-features/flows/work-main-flow.md)

**不合理 / 遗留**

- `WorkService` 体量大（选择 + 采点 + 驾驶 + 持久化通知），符合「单一门面」但 **偏离单一职责**；读代码按 Manager 分包跟，改功能时优先扩 Manager 而非再堆公开 API。
- 勿与 `app` 遗留包里旧作业类混淆（见 [项目架构](./project-architecture.md) §6）；新逻辑只认 `com.sinognss.ag.core.work.service.WorkService`。

---

## 6. ④ 作业地图与轨迹

| 项 | 说明 |
|----|------|
| 业务 | 田块/线/轨迹渲染；作业中录轨迹；显示控制 |
| 分层 | L2 编排 + L3 地图/算法库 + L4 Track |
| 落类 | Render/Display Service + TrackManager + 地图 lib |

**分层落点**

| 层 | 落点 |
|----|------|
| L1 | Home 地图容器相关 Fragment |
| L2 | `core-work-map`（如 `WorkMapRenderService` / DisplayController）、`WorkTrackManager` |
| L3 | `libagmap` / `opfmaps` 等 |
| L4 | `db-track`（可按田块分库） |

**读代码入口**：选田后地图刷新 + 开车时轨迹写入；流程见 [work-map-render-flow](../02-features/flows/work-map-render-flow.md)、[work-track-flow](../02-features/flows/work-track-flow.md)、[db-track-switch-flow](../02-features/flows/db-track-switch-flow.md)

**注意**：选田切换会牵动 Track 库切换，读地图/轨迹务必同时看三库流程。

---

## 7. ⑤ 设备连接

| 项 | 说明 |
|----|------|
| 业务 | 板卡/Hub/电台连接、消息中心、设备画像 |
| 分层 | L3 门面在 `device-common`；L2 有 `core-device` 编排 |
| 落类 | UI → Device Service → Board/Radio 实现 → 协议解码 |

**分层落点**

| 层 | 落点 |
|----|------|
| L1 | `component-device`、Home 自检/状态栏 |
| L2 | `core-device`（如 CoreDeviceManagerService） |
| L3 | **`CommonDeviceService`**、`device-board` / `device-borad-ag502`、`device-radio-*`、`device-profile` |
| L5 | `communication-*`、`message-decoder` |

**读代码入口**：`device/device-common/.../CommonDeviceService.kt`  

**详细文档**：[device-connect-flow](../02-features/flows/device-connect-flow.md)

**不合理 / 遗留**

- 模块名 `device-borad-ag502` 拼写历史错误，搜索时注意。
- Hub 特性仍有若干项只在诊断页展示（见 [三套特性清单](../02-features/capability-and-device-feature.md)）；读 Feature 枚举不要假设每个都有业务分支。软件功能开关看 `AppCapability`，Hub 命令是否可发看 `HubCapability`。

---

## 8. ⑥ 差分 RTK

| 项 | 说明 |
|----|------|
| 业务 | NTRIP / 电台 / 千寻 / 罗网等差分源；定位质量 |
| 分层 | L2 `DiffService` 门面；具体客户端在 GNSS/设备侧 |
| 落类 | 设置 UI + DiffService + DiffClient + 配置持久化 |

**读代码入口**：`AppContext.diffService` / `core-gnss` → Home `initDiff`  

**详细文档**：[diff-rtk-flow](../02-features/flows/diff-rtk-flow.md)

**不合理 / 遗留**

- 罗网是否可用看运行期软件特性 `AppCapability.LUO_WANG`，不是只看渠道默认值。  
- 罗网同时出现在「差分/一键固定」与「上云」文档中，读代码时分清 **差分通道** vs **云保活**。

---

## 9. ⑦ 车辆 / 农具参数

| 项 | 说明 |
|----|------|
| 业务 | 车辆、机具尺寸/控制类型；下发安全/自动驾驶参数 |
| 分层 | L1 device UI → L2 `VehicleContextService` → L4 User 库 |
| 落类 | 中等：列表/表单 + Service + DAO |

**读代码入口**：`VehicleContextService`；流程 [vehicle-param-flow](../02-features/flows/vehicle-param-flow.md)

**与作业关系**：Home 运行时会下发参数；开车前依赖当前车辆上下文，勿只在 UI 层改库而不走 Service。

---

## 10. ⑧ 三库持久化

| 项 | 说明 |
|----|------|
| 业务 | Main（农场田线任务）/ User（车机具电台）/ Track（轨迹） |
| 分层 | **纯 L4**；业务经 `DBServiceManager`，契约在 `db-base` |
| 落类 | 无独立「功能页」；被所有领域复用 |

```text
业务 Service → DBServiceManager → Main | User | Track → DAO
```

**详细文档**：[db-track-switch-flow](../02-features/flows/db-track-switch-flow.md)、[module-map](./module-map.md) §5

**不合理 / 遗留**

- settings 含 `:core:unit`，源码目录未落地；单位能力实际在 `core-app` + `common-unit`（模块地图已注明）。读依赖时勿找空模块。

---

## 11. ⑨ ISOBUS（VT / TC 等）

| 项 | 说明 |
|----|------|
| 业务 | 虚拟终端、任务控制器、区段/处方等 |
| 分层 | L1 `component-isobus`；L2 `core-isobus-data`；受 **AppCapability.ISO_BUS** 门控 |
| 落类 | 复杂：多页 + Loader 拦截 + 与 Work 选中态协作 |

**读代码入口**：`IsobusPageLoader`（能力拦截）→ ISOBUS UI → TC 相关 Controller  

**详细文档**：[isobus-tc-flow](../02-features/flows/isobus-tc-flow.md)

**不合理 / 遗留**

- 无 ISO 能力时路由拒绝；调试/自检 Tab 也受能力影响。`ISO_BUS` 要渠道允许且当前平板支持。排查「进不去 ISO 页」先查软件特性，再查平板型号。

---

## 12. ⑩ 上云

| 项 | 说明 |
|----|------|
| 业务 | 司南 TCP 云、大田补贴、罗网、云端下发写库；另有文件分享 HTTP |
| 分层 | L0 `MainService` 安装；L2 `CloudService` 6s 调度；L3 `libcloud` / `libdtcloud` / `sino-cloud` |
| 落类 | 复杂：多 Manager + Host 实现在 app + issue 写库 |

**标准链**

```text
MainService
  → *CloudManager.install
  → CloudService（周期）
  → 协议 SDK / HTTP
  → issue 监听写库
```

文件分享是 **另一条路径**：`component-common` → `file-share` → `sino-cloud` HTTP。

**详细文档**：[cloud-flow](../02-features/flows/cloud-flow.md)、[01-modules/cloud](../01-modules/cloud/README.md)

**不合理 / 遗留**

- Host 实现（`SinoCloudHostImpl` / `DtCloudHostImpl`）在 **L0 app**，领域与产品壳耦合偏重。
- `MainService` 对云端升级消息 `onUpdate` 目前为空实现。
- TCP 业务云与文件分享易被当成同一「上云」；查同步问题先分路径。

---

## 13. ⑪ 页面路由 / ⑫ 能力与 Feature / ⑬ 设置语言

### 11 页面路由

| 层 | 落点 |
|----|------|
| L2 契约 | `page-route`：`PageRoute`、路径常量 |
| L1 注册 | 各 `*PageLoader` + AutoService |

作用：Domain **不**硬依赖所有 UI 模块。流程：[page-route-flow](../02-features/flows/page-route-flow.md)

### 12 渠道能力 vs HUB Feature（两套、互不写入）

| 体系 | 门面 | 语义 |
|------|------|------|
| AppCapability | `AppFlavorService` | 软件要不要某功能 |
| DeviceFeature | `DeviceProfile` | 机器有什么硬件/模式 |

**详细文档**：[capability-and-device-feature](../02-features/capability-and-device-feature.md)、[capability-feature-flow](../02-features/flows/capability-feature-flow.md)

**不合理 / 遗留（主要）**

| 点 | 说明 |
|----|------|
| 双轨未打通 | `AppCapability.BDS` 驱动天硕 BDSonly；`DeviceFeatureType.DBD` 业务未消费 |
| 未消费能力 | `UNLOCKOUT_GLONASS` 写入 map 无 `isSupport()` 调用方 |
| 改地区不重载能力 | 设置改 `REGION_CODE` **不会**再 `initAppFlavorCapabilities` |
| 大量 Feature 仅入库 | 蓝牙/天线/多数 UPDATE_TYPE 等无业务读取 |

### 13 设置 / 语言主题

| 项 | 说明 |
|----|------|
| L1 | `component-setting` |
| 规则 | **禁止重启 Activity 切语言**；ViewBinding 动态刷新 |
| 流程 | [language-theme-flow](../02-features/flows/language-theme-flow.md) |

轻量设置优先 `AppGlobalSettingKey` / `AppGlobalDataManager`，不要为每个开关新建领域 Service。

---

## 14. 主要模块「不合理 / 遗留」汇总

仅列**主要功能域**上、影响读代码或扩展的点（非全量 lint）：

| 域 | 问题 | 读代码时怎么办 |
|----|------|----------------|
| Launch | 欢迎页后置 init 路径不可达 | 只跟「权限后 DEVICE_INITIALIZING」主路径 |
| Launch / app | 编排与 Host 偏重 L0 | 新逻辑尽量 component+core；读云 Host 仍去 app |
| Home | 与 Launch 双段初始化 | 用 home-runtime-init 阶段表对照 |
| Home | Feature 变更回调空实现 | 勿假设 Feature 热更新 UI |
| 作业 | WorkService 过大 | 按 Manager/Builder 切片阅读与修改 |
| 作业 | 旧包名易混淆 | 只认 `core.work.service.WorkService` |
| 设备 | Feature 多数未消费 | 先查 capability 文档「使用状态」 |
| 差分 | DIFF 运行时可被关掉 | 结合演示/模拟状态 |
| 能力 | 双轨 BDS/DBD、改地区不重载 | 改渠道相关功能先读能力专文 §设计遗留 |
| 上云 | 双路径 + onUpdate 空 | TCP 周期 vs 文件分享分开查 |
| 模块地图 | `:core:unit` 空壳 | 单位看 core-app / common-unit |
| 命名 | `borad` 拼写 | 搜 AG502 板卡时用现名 |

> 这些是**架构/历史债说明**，本文不改代码；治理优先级由业务决定。

---

## 15. 推荐读代码顺序（新人）

1. [分层方法](./layering-method.md) + [落类指南](./feature-implementation-guide.md)（10～15 分钟）  
2. 本文 §2 总览表 → 按兴趣点进对应节  
3. [主流程](./main-flows.md) 走一遍四段  
4. 深挖时打开对应 **flow** + 从「读代码入口」类向下跳  
5. 改功能前过一遍落类指南检查清单；若踩到 §14 遗留，先在 CR 里标明「维持现状 / 顺带治理」

## 16. 与方法文档的对应关系

| 方法概念 | 在本软件中的抓手 |
|----------|------------------|
| L1 一屏一 VM | 各 `component-*` 同包 ViewModel |
| L2 进程级会话 | `WorkService`、`DiffService`、`CloudService`、设备门面 |
| L3 可替换适配 | board / radio / libcloud / 地图 lib |
| L4 契约下沉 | `db-base` + `DBServiceManager` |
| 路由反向发现 | `PageRoute` + `*PageLoader` |
| 禁止 UI 穿透 | 作业/差分/设备均应经上述门面 |

---

## 相关索引

- [总览 README](./README.md)
- [模块地图](./module-map.md)
- [项目架构](./project-architecture.md)
- [功能索引](../02-features/README.md)
- [flows 索引](../02-features/flows/README.md)
