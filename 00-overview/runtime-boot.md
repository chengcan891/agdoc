# 运行时启动链路

## 1. 目标

说明 App 启动后，核心服务大致如何就绪，方便排查「为什么作业/设备/差分还没初始化」。

## 2. 关键入口（概念顺序）

实际触发点在 `app` / `component-home` 的运行时初始化 ViewModel 等处，逻辑上可归纳为：

```text
1. Application / 系统目录初始化
   AppContext.initSystemDir() / initFactory()
   AppContext.initAppFlavorService(agType, padType)

2. 数据库
   DBServiceManager.init(app, rootPath)
   → 打开 Main / User / 默认 Track

3. 设备连接
   CoreDeviceManagerService / CommonDeviceService 初始化连接、消息中心、板卡

4. 运行时业务服务
   AppContext.initRuntimeService()
   ├── AppUnitService.init()
   ├── RegisterService.init()
   ├── VehicleContextService.initService()
   ├── MaterialContextService.initService()
   ├── WorkService.init()          // 恢复 WorkInfo + 选中实体
   └── NetWorkStateChecker.start()

5. 首页 / 作业 UI
   HomeContainerActivity
   → HomeWorkContainerFragment
   → 地图、状态栏、驾驶控制等绑定 WorkService / 设备消息
```

## 3. WorkService 启动恢复

`WorkService.init()`：

1. `persisted.load()` 读取 `AppGlobalSettingKey.WORK_INFO`
2. `initWorkInfoEntity()` 按 ID 从 DB 恢复农场/田块/任务/作业线/边界
3. 绑定 Track 库（按田块）
4. 通知轨迹会话、发送 `WorkInfoChangedEvent`

详见 [WorkService](../02-features/work-service.md)。

## 4. 前后台与任务时长

| 时机 | 调用 | 作用 |
|------|------|------|
| 进入前台 | `WorkService.onAppEnteredForeground()` | 开启当前任务应用时长 |
| 进入后台 | `WorkService.onAppEnteredBackground()` | 关闭时长记录（NonCancellable） |

## 5. 排查清单

| 现象 | 先查 |
|------|------|
| 重启后选中对象丢失 | `WorkInfo` 持久化 / `initWorkInfoEntity` |
| 有线但开不了车 | `WorkState` 是否 IDLE；`initPilotSession` 日志；田块/作业线是否为空 |
| 差分无数据 | `DiffService` 模式；电台/NTRIP 客户端；板卡写入 |
| 轨迹不显示/串库 | `DBServiceManager.setTrackDb` 是否与当前田块一致 |
| 路由打不开页 | 对应 `*PageLoader` 是否被 AutoService 注册 |

## 6. 相关类

- `com.sinognss.ag.core.app.AppContext`
- `com.sinognss.ag.core.work.service.WorkService`
- `com.siongnss.ag.db.manager.DBServiceManager`
- `com.sinognss.ag.device.common.CommonDeviceService`
- `com.sino.component.home.container.HomeContainerActivity`
