# 00 总览 — 从这里开始

总览只放**短文**：建立地图、选定下一篇深挖文档。细节在 `01-modules` / `02-features`。

## 推荐阅读路径

按序号读；每步对应一篇文档（点开即可）：

```text
① 项目架构（现状分层）
    → ② 主流程（用户四段路径）
        → ③ 主要功能模块（按域找入口 / 遗留）
            → ④ 需要时再看：分层方法 + 落类指南
                → ⑤ 深挖：01 模块文 或 02 flows / 专文
```

| 步 | 读什么 | 文档 |
|----|--------|------|
| **①** | 现状分层、六大运行时入口、典型链路 | [project-architecture.md](./project-architecture.md) |
| **②** | 冷启动→Home→作业时间线、关键事项何时发生、排查 | [main-flows.md](./main-flows.md) |
| **③** | 按功能域找 L0～L5 落点、入口类、遗留 | [main-feature-modules.md](./main-feature-modules.md) |
| **④** | 可复用分层原则；一功能几类 / 检查清单 | [layering-method.md](./layering-method.md) · [feature-implementation-guide.md](./feature-implementation-guide.md) |
| **⑤** | 模块职责文；状态机 / 调用链 / 专文 | [01-modules](../01-modules/README.md) · [02-features/flows](../02-features/flows/README.md) · [02-features](../02-features/README.md) |

| 场景 | 读哪些（文档已链） |
|------|-------------------|
| 入职 / 跨模块协作 | **①** → **②** → **③** |
| **要加功能 / 给 AI 需求** | [增功能规范](./add-feature-sop.md) → **④** → 实现 |
| 跟 bug「卡在启动还是作业」 | **②** [main-flows §6](./main-flows.md) → 对应 [flows](../02-features/flows/README.md) |
| 新开功能落在哪一层、要几类 | **④** [分层方法](./layering-method.md) + [落类指南](./feature-implementation-guide.md) |
| 只想打开某个模块源码 | [模块地图](./module-map.md) → [01-modules](../01-modules/README.md) |

## 本文档职责（避免重复）

| 文档 | 一句话 | 与相邻文的分工 |
|------|--------|----------------|
| [**add-feature-sop.md**](./add-feature-sop.md) | **增功能执行规范**：需求模板、步骤、回写 | 原理见分层/落类；现网域见功能模块说明 |
| [project-architecture.md](./project-architecture.md) | AG6.0 **现状**分层、六大运行时入口、典型链路 | 抽象原则见分层方法；模块清单见模块地图 |
| [module-map.md](./module-map.md) | Gradle 模块依赖**速查** | 详细职责见 01-modules |
| [main-flows.md](./main-flows.md) | **时间线**：冷启动→Home→作业四段 + 排查 | 状态机细节见 flows；按域读代码见功能模块说明 |
| [main-feature-modules.md](./main-feature-modules.md) | **空间/领域**：各功能 L0～L5 落点、入口类、遗留 | 不写完整状态机；流程跟 main-flows / flows |
| [layering-method.md](./layering-method.md) | **可复用**分层原则与禁区 | 不绑死某一业务的临时结论 |
| [feature-implementation-guide.md](./feature-implementation-guide.md) | **可复用**「一功能几类」与检查清单 | 对照现网见功能模块说明；执行流程见增功能规范 |

> ~~`runtime-boot.md`~~ 已并入 [main-flows.md](./main-flows.md)，仅保留跳转页以免旧链接失效。

## 深挖出口

| 去向 | 链接 |
|------|------|
| 详细流程 | [02-features/flows](../02-features/flows/README.md) |
| 功能专文 | [WorkService](../02-features/work-service.md) · [三套特性清单](../02-features/capability-and-device-feature.md) |
| 模块文 | [01-modules](../01-modules/README.md) |
| 仓库根索引 | [../README.md](../README.md) |
