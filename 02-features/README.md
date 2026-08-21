# 功能文档索引

按业务能力拆分，一文一功能。模块边界见 [01-modules](../01-modules/README.md)。  
**端到端与横切流程**见 [flows/README](./flows/README.md)；鸟瞰见 [程序主流程总览](../00-overview/main-flows.md)。

## 业务流程（推荐阅读顺序）

### 主路径

| 顺序 | 文档 | 说明 |
|------|------|------|
| 0 | [../00-overview/main-flows.md](../00-overview/main-flows.md) | 全程序四段鸟瞰 |
| 1 | [flows/launch-flow.md](./flows/launch-flow.md) | 冷启动状态机 → Home |
| 2 | [flows/legacy-migration-flow.md](./flows/legacy-migration-flow.md) | AG501Pro 旧数据迁移 |
| 3 | [flows/factory-mode-flow.md](./flows/factory-mode-flow.md) | 工厂模式存储切换 |
| 4 | [flows/home-runtime-init-flow.md](./flows/home-runtime-init-flow.md) | Home 五阶段运行时 |
| 5 | [flows/work-main-flow.md](./flows/work-main-flow.md) | 选对象 / 采点 / 自动驾驶 |

### 横切子系统

| 文档 | 说明 |
|------|------|
| [flows/device-connect-flow.md](./flows/device-connect-flow.md) | 设备连接与消息中心 |
| [flows/diff-rtk-flow.md](./flows/diff-rtk-flow.md) | 差分 RTK |
| [flows/vehicle-param-flow.md](./flows/vehicle-param-flow.md) | 车辆农具参数 |
| [flows/db-track-switch-flow.md](./flows/db-track-switch-flow.md) | 三库与 Track 切换 |
| [flows/work-track-flow.md](./flows/work-track-flow.md) | 作业轨迹录制 |
| [flows/work-map-render-flow.md](./flows/work-map-render-flow.md) | 作业地图渲染 |
| [flows/isobus-tc-flow.md](./flows/isobus-tc-flow.md) | ISOBUS VT/TC |
| [flows/page-route-flow.md](./flows/page-route-flow.md) | 页面路由 |
| [flows/language-theme-flow.md](./flows/language-theme-flow.md) | 语言/主题（不重启） |
| [flows/capability-feature-flow.md](./flows/capability-feature-flow.md) | App 渠道能力与 HUB Feature 加载 |
| [flows/cloud-flow.md](./flows/cloud-flow.md) | 上云：司南 / 大田 / 罗网 / 下发 |

完整索引：[flows/README.md](./flows/README.md)

## 已完成（功能专文）

| 文档 | 说明 |
|------|------|
| [work-service.md](./work-service.md) | 作业服务总入口：选择态、采点、驾驶、持久化 |
| [capability-and-device-feature.md](./capability-and-device-feature.md) | AppCapability 与 HUB DeviceFeature 逐项使用、不支持处理 |

## 建议后续可再拆的专文

| 功能 | 说明 |
|------|------|
| 采点线型细节 | 各 SurveyService（总流程见 work-main-flow） |
| 自动驾驶线型细节 | 各 PilotService / 算法 |
| 云端下发细项 | 已有总流程 cloud-flow；可再按 issue 类型拆文 |
| 处方图 / 区段 | ISOBUS 处方与 section |
