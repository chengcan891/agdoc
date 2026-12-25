# 功能文档索引

> **业务怎么跑**：流程详文在 [flows/](./flows/README.md)；模块边界在 [01-modules](../01-modules/README.md)。  
> 鸟瞰请先看 [主流程总览](../00-overview/main-flows.md)，按域找入口看 [主要功能模块](../00-overview/main-feature-modules.md)。

## 两类文档

| 类型 | 放哪 | 写什么 |
|------|------|--------|
| **流程** | `flows/*` | 入口 → 步骤 → 状态/分支 → 失败 → 文件索引（可附 Mermaid） |
| **专文** | 本目录根下 | 跨多流程的 API / 逐项清单（不宜塞进单一 flow） |

完整流程列表**只维护一份**：[flows/README.md](./flows/README.md)（主路径顺序 + 横切表）。

## 功能专文

| 文档 | 说明 | 配套流程 |
|------|------|----------|
| [work-service.md](./work-service.md) | WorkService API、状态、协作结构 | [work-main-flow](./flows/work-main-flow.md) |
| [capability-and-device-feature.md](./capability-and-device-feature.md) | 软件特性 / Hub 特性 / 设备报文特性 **怎么区分，以及每一项是干什么的** | [capability-feature-flow](./flows/capability-feature-flow.md)（**怎么加载**） |
| [common-device-message-service.md](./common-device-message-service.md) | 设备消息订阅 / sticky / 事件表 | [device-connect-flow](./flows/device-connect-flow.md)（**总线时序**） |

特性相关两文分工：flow = 三套开关的写入/拉取时序；专文 = 区分、使用表与不支持处理。不要合成一篇。  
设备消息两文分工：flow = 串口→解码→分发；专文 = `messageService` 怎么用。

## 建议后续可再拆

| 主题 | 说明 |
|------|------|
| 采点 / 驾驶线型 | 总流程已在 work-main-flow |
| 云端下发细项 | 总流程已在 cloud-flow |
| 远程协助 / 处方与区段 | 见 flows README「建议后续」 |

## 写作约定

1. 新增流程：更新 [flows/README](./flows/README.md) + [main-flows 横切表](../00-overview/main-flows.md)，**不要**在本文再抄一长表。
2. 「设计遗留 / 当前不可达」单独标注。
3. 与代码不一致时，以 `ag6.0` 为准并回写。
