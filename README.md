# AG6.0 开发文档

> **独立 Git 仓库**（仅 Markdown），对应代码：`D:\WorkSpace\git\ag6.0`  
> 本地路径：`D:\WorkSpace\git\ag6.0-doc_cc`  
> 文档任务**禁止**改 `ag6.0` 源码；在本目录单独 `git`。

## 先选目标（推荐入口）

| 你想… | 打开 |
|-------|------|
| **新人建立整体印象** | [00-overview 阅读路径](./00-overview/README.md) |
| **要增加功能 / 把需求交给 AI** | [增功能规范](./00-overview/add-feature-sop.md) ← **执行 SOP + 需求模板** |
| **跟用户路径走一遍** | [程序主流程总览](./00-overview/main-flows.md) → [flows](./02-features/flows/README.md) |
| **按功能域找代码入口** | [主要功能模块说明](./00-overview/main-feature-modules.md) |
| **找某个 Gradle 模块** | [模块文档索引](./01-modules/README.md) / [模块地图](./00-overview/module-map.md) |
| **学分层 / 一功能几类** | [分层方法](./00-overview/layering-method.md) · [落类指南](./00-overview/feature-implementation-guide.md) |
| **查软件特性 / Hub 特性 / 报文特性** | [使用清单](./02-features/capability-and-device-feature.md) · [加载流程](./02-features/flows/capability-feature-flow.md) |
| **查作业门面 API** | [WorkService](./02-features/work-service.md) |

## 三层目录（不要混写）

```text
00-overview/     鸟瞰 + 方法 + 读代码导航（短文）
01-modules/      「代码落在哪」— 一文一模块
02-features/     「业务怎么跑」— 专文 + flows/ 详细流程
```

| 目录 | 写什么 | 不写什么 |
|------|--------|----------|
| **00** | 分层现状、依赖、四段主路径、功能域入口、可复用方法 | 完整状态机、逐 API |
| **01** | 模块职责、依赖边界、关键类 | 跨模块长流程 |
| **02** | 状态机、调用链、分支/遗留；专文写清单与 API | 重复抄 00 的鸟瞰 |

细节一律进 `02-features/flows/`；总览只留索引行。

## 子索引

- [00 总览](./00-overview/README.md)
- [01 模块](./01-modules/README.md)
- [02 功能](./02-features/README.md) · [flows](./02-features/flows/README.md)

## 维护约定（精简）

1. **一文一职责**：鸟瞰 / 模块 / 流程 / 方法 分开；重复内容改成链接，不复制大段。
2. **以代码为准**：冲突时改文档，不改代码仓（除非另有开发任务）。
3. **新增流程**：先在 [main-flows](./00-overview/main-flows.md) 横切表加一行 → 再写 `flows/*` → 更新 [flows/README](./02-features/flows/README.md)。
4. **方法文**（分层 / 落类 / **增功能规范**）写可套用原则与执行步骤；产品现状写在 architecture / feature-modules。
5. 类名尽量带完整包名，方便检索。
6. **加功能**：先按 [增功能规范](./00-overview/add-feature-sop.md)；需求用文内模板；实现后按规范回写 flows/模块文。

## Git

```bat
cd /d D:\WorkSpace\git\ag6.0-doc_cc
git status
git add .
git commit -m "docs: 更新说明"
```

可同步到金山文档：按本目录建文件夹后导入 Markdown。
