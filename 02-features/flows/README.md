# 业务流程文档索引

> **唯一完整流程清单**（02-features/README 不再抄表）。  
> 一文一流：入口 → 步骤 → 分支 → 失败 → 文件。鸟瞰：[main-flows](../../00-overview/main-flows.md)；模块：[01-modules](../../01-modules/README.md)。

## 端到端主路径（建议阅读顺序）

| 顺序 | 文档 | 阶段 |
|------|------|------|
| 0 | [main-flows](../../00-overview/main-flows.md) | 全程序鸟瞰 |
| 0b | [main-feature-modules](../../00-overview/main-feature-modules.md) | 按域找入口（可选） |
| 1 | [launch-flow.md](./launch-flow.md) | ① 冷启动 |
| 2 | [legacy-migration-flow.md](./legacy-migration-flow.md) | ① 旁路：旧数据迁移 |
| 3 | [factory-mode-flow.md](./factory-mode-flow.md) | ① 工厂存储切换 |
| 4 | [home-runtime-init-flow.md](./home-runtime-init-flow.md) | ② 主界面运行时 |
| 5 | [work-main-flow.md](./work-main-flow.md) | ③④ 选对象 / 采点 / 驾驶 |

## 横切与子系统流程

| 文档 | 说明 |
|------|------|
| 文档 | 说明 |
|------|------|
| [device-connect-flow.md](./device-connect-flow.md) | MainService / 设备初始化 / 消息中心总线 |
| [../common-device-message-service.md](../common-device-message-service.md) | **CommonDeviceMessageService** 订阅/缓存/事件表 |
| [diff-rtk-flow.md](./diff-rtk-flow.md) | 差分源启停切换与写板卡 |
| [vehicle-param-flow.md](./vehicle-param-flow.md) | 车辆农具恢复、切换与 Hub 下发 |
| [db-track-switch-flow.md](./db-track-switch-flow.md) | Main/User/Track 三库与换田 |
| [work-track-flow.md](./work-track-flow.md) | 轨迹开停录、任务切换、驾驶联动 |
| [work-map-render-flow.md](./work-map-render-flow.md) | 地图静态刷新 + 实时位姿 |
| [isobus-tc-flow.md](./isobus-tc-flow.md) | VT/TC 启动与作业联动 |
| [page-route-flow.md](./page-route-flow.md) | 跨模块路由与 Home 子页 |
| [language-theme-flow.md](./language-theme-flow.md) | 语言/主题动态刷新（不重启 Activity） |
| [capability-feature-flow.md](./capability-feature-flow.md) | 渠道能力写入、HUB Feature 拉取、单北斗下发 |
| [cloud-flow.md](./cloud-flow.md) | 司南/大田/罗网启动、6s 周期、云端下发 |

## 相关功能文档（非流程专文）

| 文档 | 说明 |
|------|------|
| [../work-service.md](../work-service.md) | WorkService API、状态、协作结构 |
| [../capability-and-device-feature.md](../capability-and-device-feature.md) | 每项 AppCapability / DeviceFeature 谁在用 |
| [../common-device-message-service.md](../common-device-message-service.md) | 设备消息订阅 / sticky / 事件表 |
| [../../01-modules/cloud/README.md](../../01-modules/cloud/README.md) | cloud 协议层模块索引 |
| [../../01-modules/core/core-cloud.md](../../01-modules/core/core-cloud.md) | 上云编排模块 |

## 建议后续可再拆的专文

| 主题 | 说明 |
|------|------|
| 采点线型专文 | 各 `*SurveyService` 细节（总流程已在 work-main-flow） |
| 自动驾驶线型专文 | 各 `*PilotService` / 算法细节 |
| 云端下发细项 | 总流程已在 cloud-flow；可按 issue 类型再拆 |
| 远程协助 | `core-remote-control` |
| 处方图 / 区段控制 | ISOBUS 处方与 section |

## 写作约定

1. 写清：**入口类 → 关键步骤 → 状态/分支 → 失败处理 → 相关文件**。
2. 复杂流程附 Mermaid；节点写类名或方法名。
3. 与代码不一致时，以 `ag6.0` 实现为准并回写。
4. 「设计遗留 / 当前不可达」单独标注。
