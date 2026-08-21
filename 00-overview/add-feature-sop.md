# 增功能规范（给人 / 给 AI）

> **本文是「加功能」的执行规范**：你把功能说明交给开发或 AI 时，默认按本文 + 下列必读文档落地。  
> 原理细节不在此重复，以链接为准。

## 0. 必读依据（按顺序）

| 顺序 | 文档 | 管什么 |
|------|------|--------|
| 1 | **本文** | 步骤、输入模板、输出物、硬约束 |
| 2 | [架构分层方法](./layering-method.md) | L0～L5、依赖方向、禁区 |
| 3 | [功能实现落类指南](./feature-implementation-guide.md) | 一功能几类、职责、检查清单 |
| 4 | [主要功能模块说明](./main-feature-modules.md) | 落在哪个现有域、复用哪个门面 |
| 5 | [模块地图](./module-map.md) / [01-modules](../01-modules/README.md) | 具体 Gradle 模块 |
| 6 | 代码仓 `.coding-standards/rulers/general-ruler.mdc` | 工程总则（UI 一致性、模块边界） |
| 7 | 代码仓 `.coding-standards/skills/common-project-skill/SKILL.md` | Kotlin/MVVM/资源/弹窗/日志细则 |

冲突时：**硬约束以分层方法 + 落类指南 + coding-standards 为准**；业务细节以你提供的功能说明为准。

---

## 1. 你怎么用（推荐工作流）

```text
你：写/贴一份「功能说明」（建议用 §2 模板）
      ↓
AI/开发：按 §3 步骤映射分层 → 定模块 → 列类清单 → 查 UI 复用 → 实现 → 回写文档
      ↓
交付：代码 +（按需）02-features 专文或 flows + 总览索引一行
```

对 AI 一句话指令示例：

> 按 `ag6.0-doc_cc/00-overview/add-feature-sop.md` 实现下面功能；先输出落层/落类/UI 复用方案再改代码；优先用 common-view / common-res，不要违反分层禁区。

---

## 2. 功能说明模板（你交给我的输入）

复制下面填空即可；**标 ★ 的尽量给全**，缺了 AI 应先问再写代码。

```markdown
# 功能名称：★

## 背景 / 目标 ★
- 用户要完成什么？成功标准是什么？

## 入口与界面 ★
- 从哪进？（Home / 设置 / 作业 / 新页）
- 几个页面？列表/详情/弹窗？
- 是否需要跨模块路由？
- 参考哪个现有页面的交互/布局？（路径或截图说明）

## UI / 资源复用（尽量填；未填则实现方必须先搜再写）★
- 需要的控件类型：按钮 / 列表 / 下拉 / 步进器 / 单位输入 / 搜索栏 / Tab / 树 / …
- 已知可复用的自定义 View（若知道类名更好；不知道可写「按类型搜 common-view」）：
- 样式 / 颜色 / 背景：优先 `common-res` 已有 style、color、drawable；禁止随手新建一套皮肤
- 弹窗：确认 / 加载 / 提示 → 默认 `CommonDialogUtils`；自定义 Dialog → 项目 Dialog 基类
- Toast：默认 `AgToastUtils`（禁止新建分散 Toast 工具）
- 图标命名预期：`drawable_icon_` + 含义（与现网一致）
- 是否涉及单位显示/输入（长度、面积、速度等）→ 优先 `UnitTextView` / `UnitEditText` 等

## 状态归属 ★
- [ ] 仅页面内（随 Fragment 销毁）
- [ ] 进程内会话（多页共享，应进 core Service）
- [ ] 需持久化（哪张库：Main / User / Track / 设置 Key）

## 外部依赖
- 设备/板卡/电台：有 / 无；协议要点：
- 云/HTTP：有 / 无；
- 是否受 AppCapability / 地区 / flavor 门控：
- 是否涉及 GNSS 坐标（须考虑中央子午线偏移）：

## 与现有功能关系 ★
- 复用门面？（WorkService / DiffService / DBServiceManager / …）
- 是否改选择态、驾驶态、轨迹、地图？

## 多语言与主题 ★
- 新增文案（中文 + 必须同步英文 en）
- 是否切换语言/主题（**禁止重启 Activity**；ViewBinding 动态刷文案）

## 非功能
- 权限、性能、失败提示、日志是否含敏感信息（坐标轨迹/账号等禁止打全量）

## 明确不做
- …
```

说明越完整，落层与 UI 越准；只有一句话需求时，AI **必须先补齐 §2 再动代码**。

---

## 3. 执行步骤（AI / 开发必须按序）

### Step A — 归域与分层

1. 对照 [main-feature-modules](./main-feature-modules.md)：属于哪一域？能否扩展现有门面？  
2. 用分层方法判定 L1～L4 各要不要动；**禁止**为省事写进 `app` 遗留包或 UI 直连 DAO/串口。  
3. 输出一张「落层表」（可写在回复里，复杂功能写入 `02-features`）：

| 层 | 是否改动 | 模块 | 拟新增/修改的类 |
|----|----------|------|-----------------|
| L1 | | component-? | |
| L2 | | core-? | |
| L3 | | device/cloud/? | |
| L4 | | db-? | |

### Step B — 落类（对照落类指南）

按复杂度选最小集合（简单 / 中等 / 复杂），角色表见落类指南 §2。  
默认调用链：

```text
Fragment → ViewModel（同包）→ Service/门面 → DAO 或 Capability Client
```

### Step B2 — UI / 资源复用（做界面前必做）

**原则：先搜后写；能复用不新建。**

| 资源位置 | 用途 | 动作 |
|----------|------|------|
| `common/common-view` | 公共自定义控件 | 按控件类型搜索现有 View，优先直接用 |
| `common/common-res` | 颜色、style、背景、公共图标 | 布局引用现有 style/color/drawable |
| `common/base-component` | Activity/Fragment/Dialog 基类 | 新界面继承对应基类 |
| 业务模块 `res` | 仅本业务文案/布局 | 字符串用模块专属 xml（如 `strings-work.xml`）+ **en** |

**基类与基础设施（默认必用）**

| 场景 | 使用 |
|------|------|
| Fragment | `BaseViewBindingFragment` |
| Activity | `BaseViewBindingActivity` |
| 卡片式 Dialog | `BaseVBCardDialogFragment` |
| RecyclerView | `BaseVBAdapter`（及现有 Common* Adapter 若匹配） |
| 容器 | `FragmentContainerView` |
| 通用弹窗/加载 | `CommonDialogUtils` |
| Toast | `AgToastUtils` |
| 路由 | `PageRoute` + 必要时 `RouteModuleConfig` / `*PageLoader` |

**常见自定义 View 方向（举例，以源码为准，实现前再搜）**

- 按钮/图标态：`CommonIconButton`、`CommonLoadingIconButton`、`CommonIconState`
- 下拉/筛选/搜索：`ViewCommonDropSelectView`、`ViewCommonFilterBar`、`ViewSearchBar`
- 步进/进度：`UpDownStepperView`、`ViewNumberStepper`、`ViewProgressStepper`、`CommonValueProgressBar`
- 单位：`UnitTextView`、`UnitEditText`、`NumberUnitEditText`、`DegreeInputView`
- 其它：`CommonTabLayout`、`CommonCheckTreeView`、`ViewRequiredFieldText`、`InputRegexEditTextView` 等

**禁止**：为同一交互再造平行控件；布局里随手写一套与 `common-res` 冲突的颜色/圆角；系统 `Toast` / 新建 `XxxToastUtils`；无必要新增 style 皮肤。

若确需新建自定义 View / style：说明「为何现有不可用」，并优先落在 `common-view` / `common-res`（真正跨业务复用时），而不是某个 component 里私藏一份拷贝。

### Step C — 实现约束（硬规则）

**架构 / 异步**

- ViewModel：一屏一 VM、与界面同包；耗时用 `viewModelScope` / 项目 `runTask`·`query`；禁止 `GlobalScope`。  
- 跨页事件：生命周期感知 FlowBus；不当全局状态库。  
- 结果包装：通用「状态码+数据」优先 `CommResultWrapper` + `ResultCode`，不平行造包装类。  
- 能力门控：需要时走 `AppCapability`，处理不支持时的显隐/拦截。  
- 硬件 ID 映射优先 `SparseArray`；GNSS 坐标计算考虑中央子午线偏移。

**资源 / 多语言 / 日志**

- 禁止硬编码用户可见字符串；新增中文须同步 **en**。  
- **禁止重启 Activity 切语言/主题**；用 ViewBinding 动态更新文案。  
- 日志走 `common-log`（SLF4J）；禁止 `android.util.Log` / `println` / `printStackTrace`；不打密码、Token、完整账号、完整轨迹等敏感信息。

**编码习惯**

- 仅 Kotlin（无用户明确要求不写新 Java）；默认不新增 Kotlin 扩展方法；严禁反射（除非用户事先确认）。  
- Service/Utils 对外方法补中文注释（作用、参数、返回值）；保留原有注释；无逻辑改动不改格式缩进。  
- **最小改动**：不顺手重构无关代码；不引入不必要依赖；避免调用已标废弃/遗留模块。  
- 编码文件遵循 encoding-safe-edit；用户未要求则不擅自 commit / 不默认编译（除非用户规则要求）。

### Step D — 文档回写（功能落地后）

| 情况 | 更新 |
|------|------|
| 新用户可感知流程 | 新增 `02-features/flows/xxx-flow.md` + [flows/README](../02-features/flows/README.md) + [main-flows](./main-flows.md) 横切表一行 |
| 新领域门面或大块 API | `02-features` 专文或扩现有专文 |
| 新 Gradle 模块 | `01-modules` 一文 + [module-map](./module-map.md) |
| 仅扩展已有域的小功能 | 可只在对应 flow / 模块文补一小节，不必新建总览长文 |
| 新增可复用控件并希望后人知道 | 可在本文 §3 B2 举例表补一行，或在 common-view 模块文档补索引 |
| 发现与方法冲突的遗留 | 记在功能说明或 flow 的「设计遗留」，**不**为迁就遗留而破坏分层（除非用户明确要求兼容写法） |

代码仓与文档仓分开提交；文档在 `ag6.0-doc_cc`。

### Step E — 交付前自检

使用 [落类指南 §7](./feature-implementation-guide.md) + 下列项：

- [ ] 已输出落层表  
- [ ] 未 UI/VM 穿透 DAO/协议；进程级状态在 Service  
- [ ] **已搜索并优先使用** `common-view` / `common-res` / 基类 / `CommonDialogUtils` / `AgToastUtils`  
- [ ] 新建控件或 style 已说明「现有为何不够」  
- [ ] 字符串中+英；无硬编码用户文案；切语言不重启 Activity  
- [ ] 列表用 `BaseVBAdapter`；容器用 `FragmentContainerView`  
- [ ] 路由 / 能力门控已处理（若需要）  
- [ ] 日志规范；无敏感信息全量打印  
- [ ] 无擅自新增扩展方法 / 反射  
- [ ] 该回写的文档已回写或已说明「无需」

---

## 4. 决策速查

| 问题 | 答案 |
|------|------|
| 只有设置开关？ | L1 + 复用全局设置；通常不新建 Service |
| 多页共享会话？ | 必须 L2 Service |
| 要连设备/云？ | L2 编排 + L3 Client；UI 只发意图 |
| 能否堆进 `app`？ | **否**（除非用户明确要求改遗留桥接） |
| 现有 WorkService 能否再塞？ | 优先扩其下 Manager；避免无限膨胀公开 API |
| 按钮/列表/单位输入怎么做？ | **先搜** `common-view`；样式先搜 `common-res` |
| 要 Toast / 加载框？ | `AgToastUtils` / `CommonDialogUtils` |
| 要新 style 吗？ | 默认否；与现网不一致时才在 `common-res` 扩展 |
| 方法文档不够用？ | 先补方法/本规范，再改业务代码 |

---

## 5. 与相邻文档的分工

| 文档 | 角色 |
|------|------|
| **本文 add-feature-sop** | **增功能时怎么做**（流程 + UI 复用 + 模板） |
| layering-method | 层与依赖**原则** |
| feature-implementation-guide | 类角色与检查清单**原理** |
| main-feature-modules | 现网域与入口**地图** |
| coding-standards | 工程细则（日志、Git、扩展方法等） |
| 02-features/* | 某功能**跑起来**的细节 |

---

## 6. 维护

- 规范变更：改本文；原则变更：改分层方法 / 落类指南 / coding-standards，并在本文 §0 保持链接有效。  
- 若执行中反复卡住同一类问题（尤其是漏复用控件），把结论升格进本文 §3 B2 或 §4。
