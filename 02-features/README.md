# 功能文档索引

按业务能力拆分，一文一功能。模块边界见 [01-modules](../01-modules/README.md)。

## 已完成

| 文档 | 说明 |
|------|------|
| [work-service.md](./work-service.md) | 作业服务总入口：选择态、采点、驾驶、持久化 |

## 建议后续补齐（待写）

| 功能 | 建议落点 |
|------|----------|
| 自动驾驶生命周期 | Pilot / WorkPilotLifecycleManager |
| 采点会话 | SurveySession / 各 SurveyService |
| 作业轨迹 | WorkTrackManager |
| 作业地图渲染 | WorkMapRenderService |
| 差分 RTK | DiffService |
| 设备连接与消息 | CommonDeviceService |
| ISOBUS TC 同步 | IsobusTcWorkController |
| 页面路由 | PageRoute |
| 三库与 Track 切换 | DBServiceManager |

需要哪一篇优先展开，直接点名即可。
