# 功能实现落类指南（MVVM 可复用）

> 回答两个问题：**做一个功能通常要几类？每类干什么？**  
> **执行步骤与需求模板**见 [增功能规范](./add-feature-sop.md)。  
> 分层原则见 [架构分层方法](./layering-method.md)。  
> 下文类名以 AG6.0 习惯为例，套用到其他项目时可改名，**职责不要混**。

## 1. 一句话结论

在 AG6.0 式 MVVM 多模块里，一个功能通常落在 **4～8 类角色** 上：

```text
Fragment(UI) → ViewModel(状态编排) → Service/Repository(领域/数据门面)
                                         ↓
                              DAO / Protocol Client / 外部 SDK
```

| 复杂度 | 最少角色 | 常见增量 |
|--------|----------|----------|
| 简单 | UI + ViewModel +（已有）Service/DAO | 布局、字符串 |
| 中等 | 再加 Entity 字段 / Adapter / Dialog / 路由注册 | 列表、表单、跳转 |
| 复杂 | 再加 Coordinator、协议 Client、状态机、跨库事务、地图/算法协作 | 会话生命周期 |

## 2. 标准角色清单（对照本项目）

| # | 角色 | AG6.0 典型落点 | 职责 | 不该做 |
|---|------|----------------|------|--------|
| 1 | **Fragment / Activity / Dialog** | `component-*` | 绑定 ViewBinding、收集用户输入、观察状态、调用 ViewModel | 直接访问 DAO、串口、云编解码 |
| 2 | **ViewModel** | 与界面**同包** | 一屏一 VM；协程调度；把 UI 意图转成领域调用；暴露 LiveData/Flow | 长期进程级会话（应交 Service） |
| 3 | **Adapter / Item UI** | `component-*` 或 `common-view` | 列表项绑定；复用 `BaseVBAdapter` 一类基类 | 写业务事务 |
| 4 | **Service / Manager / Coordinator** | `core-*` | 领域门面、状态机、跨页面共享会话、组合多个数据源 | 操作具体 View |
| 5 | **Repository / DataSource**（若已有抽象） | `core-*` 或数据模块 | 屏蔽 DAO/网络差异，聚合读写 | UI 控件逻辑 |
| 6 | **DAO + Entity** | `db-*` | 表结构与查询 | 业务状态机、Toast |
| 7 | **Capability Client** | `device-*` / `cloud-*` | 协议、连接、设备/云差异 | 感知具体业务页 |
| 8 | **路由注册** | `*PageLoader` + 路由表 | 跨模块可打开该页 | 在 Loader 里写业务逻辑 |
| 9 | **资源** | `strings` / layout / drawable | 文案、布局、图标 | 硬编码用户可见字符串 |
| 10 | **事件（可选）** | FlowBus / 全局事件 | 跨页通知「发生了什么」 | 当全局可变状态仓库 |

> 本项目规则倾向：`UI → ViewModel → Repository/DataSource → DAO/Network`；跨页用生命周期感知的 FlowBus。详见代码仓 common-project-skill。

## 3. 按层选「落哪个模块」

接到需求时先问：**状态归谁？数据存哪？要不要碰设备/云？**

| 问题 | 答案倾向 | 模块 |
|------|----------|------|
| 主要是展示与编辑，状态随页面销毁 | UI 状态 | `component-*` + 同包 ViewModel |
| 多页共享、进程内长期存活 | 领域会话 | `core-*` Service |
| 要落库 / 换库 | 持久化 | `db-*`（经 DB 门面） |
| 要连板卡 / 电台 / 云协议 | 能力 | `device-*` / `cloud-*`，由 core 编排 |
| 纯工具、无业务状态 | 基础 | `common-*` |

## 4. 调用链模板

### 4.1 页面内读写（最常见）

```text
用户点击
  → XxxFragment
  → XxxViewModel.runTask / query
  → YyyService / Repository
  → ZzzDao 或既有 DB 门面
  → LiveData/Flow 回推 UI
```

### 4.2 带设备或云

```text
UI 意图
  → ViewModel
  → CoreXxxService（编排）
  → Device/Cloud Client（L3）
  → 回调 / Flow 进入 Core 状态
  → UI 观察 Core 或 VM 转发状态
```

### 4.3 仅后台、无新页面

```text
已有入口（Home 运行时 / MainService）
  → Core Service 启动会话
  → 写库 / 通知 FlowBus
  → 已有 UI 刷新
```

此时**不必**强行新建 Fragment；避免「无界面功能硬凑一屏」。

## 5. 简单 / 中等 / 复杂示例

### 5.1 简单：设置项开关（单页、单键）

| 角色 | 是否需要 | 说明 |
|------|----------|------|
| Fragment | ✅ | 开关 UI |
| ViewModel | ✅ | 读/写设置、暴露状态 |
| Service | △ 复用已有 | 如全局设置门面，不必新建 |
| DAO | △ 或 Key-Value | 按项目既有存储 |
| 路由 | △ | 若页已在设置容器内可省略新路由 |
| 设备/云 | ❌ | |

**检查重点**：字符串进资源；VM 不直接操作 View；耗时进协程。

### 5.2 中等：业务列表 + 详情编辑（如田块/任务一类）

| 角色 | 是否需要 | 说明 |
|------|----------|------|
| 列表 Fragment + 详情 Fragment | ✅ | 可共用或各一 VM |
| ViewModel ×1～2 | ✅ | 列表查询、详情保存 |
| Adapter | ✅ | BaseVBAdapter |
| Dialog | △ | 删除确认等走公共 Dialog 工具 |
| core Service | △ | 若影响「当前选中作业」等全局态则必须走 WorkService 一类门面 |
| DAO/Entity | ✅ | 增字段要同步迁移策略 |
| PageLoader / 路由 | ✅ | 跨模块打开时注册路径 |
| 设备/云 | ❌ 或后期 | |

**检查重点**：当前选中态与列表删除的一致性；ID 映射；不要 UI 直接 `insert`。

### 5.3 复杂：差分连接 / 作业采点 / 设备初始化

| 角色 | 是否需要 | 说明 |
|------|----------|------|
| 设置或作业 UI + VM | ✅ | 只发「连接/开始/停止」意图 |
| core Service | ✅ | 拥有会话与状态机（如 Diff、Work） |
| Coordinator/Manager | ✅ | 拆子流程，避免上帝类无限膨胀 |
| Device/Cloud Client | ✅ | 协议与连接 |
| DAO | ✅ | 配置持久化、轨迹/作业对象 |
| 消息总线 / Listener | ✅ | NMEA、连接状态等下行 |
| 地图/算法协作 | △ | 采点、驾驶时常有 |
| 路由 | △ | 看是否新入口页 |

**检查重点**：生命周期（谁 start/stop）；主线程禁 IO；失败可恢复；UI 不被协议细节污染。  
参考流程：[设备连接流程](../02-features/flows/device-connect-flow.md)、[差分流程](../02-features/flows/diff-rtk-flow.md)、[作业主流程](../02-features/flows/work-main-flow.md)。

## 6. 「要不要新建类」决策树

```text
是否已有同职责 Service/页面？
  ├─ 有 → 扩展方法或加 UseCase/Manager，避免平行上帝类
  └─ 无 → 是否需要独立 UI？
            ├─ 否 → 只加 core Service/能力客户端
            └─ 是 → Fragment + 同包 ViewModel
                      └─ 是否跨模块跳转？→ 注册路由
                      └─ 是否新表/新字段？→ Entity + DAO + 迁移
                      └─ 是否新外部协议？→ L3 Client，禁止写进 Fragment
```

## 7. 功能开工检查清单（可复制）

### 7.1 设计阶段

- [ ] 功能归属哪一层？状态归页面还是归 Service？
- [ ] 依赖方向是否仍满足 `UI → VM → Domain → Capability/DB`？
- [ ] 是否复用现有门面（WorkService、DB 门面、设备门面、路由）？
- [ ] 需要哪些新类？是否每类职责单一？
- [ ] 用户可见文案是否进 strings（含英文）？

### 7.2 实现阶段

- [ ] Fragment/Activity 使用项目基类 + ViewBinding
- [ ] ViewModel 与界面同包；一屏一 VM
- [ ] 列表 Adapter 使用项目基类
- [ ] **优先复用** `common-view` 自定义控件与 `common-res` 的 style/color/drawable；弹窗 `CommonDialogUtils`；Toast `AgToastUtils`
- [ ] 禁止 UI/VM 直接 DAO（有 Repository/门面则必须走门面）
- [ ] 耗时操作在协程 / IO 调度
- [ ] Service/Utils 对外方法有中文注释（作用、参数、返回值）
- [ ] 跨页事件用生命周期感知注册；不当作状态仓库
- [ ] 跨模块页面已注册路由
- [ ] 未新增不必要的 Kotlin 扩展、未使用反射（除非已获确认）
- [ ] 字符串中+英；切语言不重启 Activity（详见 [增功能规范](./add-feature-sop.md)）

### 7.3 收尾阶段

- [ ] 模块边界：文件放在正确的 `component` / `core` / `db` / `device|cloud`
- [ ] 无硬编码用户字符串
- [ ] 与「当前选中对象 / 运行态」相关的写入走统一门面
- [ ] 文档：复杂链路是否需要补 `02-features` 或 flows 一文
- [ ] （代码仓）新文件已 `git add`；本文档仓改动在 `ag6.0-doc_cc` 单独提交

## 8. 与 AG6.0 文档的映射

| 你想做的事 | 先读 |
|------------|------|
| 理解层与依赖 | [架构分层方法](./layering-method.md)、[项目架构总览](./project-architecture.md) |
| 对照现有业务域读代码 | [主要功能模块说明](./main-feature-modules.md) |
| 找模块 | [模块地图](./module-map.md)、[01-modules](../01-modules/README.md) |
| 跟主路径 | [主流程总览](./main-flows.md)、[02-features/flows](../02-features/flows/README.md) |
| 作业领域门面 | [WorkService](../02-features/work-service.md) |
| 编码细则 | `ag6.0/.coding-standards/skills/common-project-skill/SKILL.md` |

## 9. 套用到其他项目时的最小裁剪

若新项目更小，可合并角色，但建议**至少保留**：

1. **UI 类**（不写 IO）  
2. **ViewModel 或 Presenter**（状态与协程）  
3. **领域或数据门面**（哪怕暂时是一个 `XxxRepository`）  
4. **DAO/API 客户端**（持久化或网络细节）

设备/云/路由/事件总线按产品复杂度渐进引入，**不要**一开始就让 UI 直连一切。
