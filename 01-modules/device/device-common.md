# device-common

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:device:device-common` |
| 路径 | `device/device-common` |
| 包名 | `com.sinognss.ag.device.common` |
| 职责 | 设备层门面：连接、Hub 控制、GNSS 板卡封装、消息中心、Profile/外置电台编排 |

## 关键入口

| 类 | 作用 |
|----|------|
| `CommonDeviceService` | 总门面 |
| `DeviceConnector` | 连接初始化 |
| `DeviceGnssManager` | 按 AGType 选择板卡 Wrapper |
| `DeviceProfile` | 拉取并缓存 Hub 特性（见 [三套特性清单](../../02-features/capability-and-device-feature.md)） |
| `HubCapabilityManager` | 按 Hub 版本切换命令服务，并查询设备报文特性 |
| `DeviceHubCmdServiceImpl` / `Impl6002` / `Impl6010` | Hub 指令；6002 起支持 6071 报文特性查询 |
| `DeviceMessageCenter` | 设备消息解码分发 |
| `CommonDeviceMessageService` | sticky 缓存 + 业务 Listener（用法见 [专文](../../02-features/common-device-message-service.md)） |
| `ExternalRadioDeviceManager` | 外置电台管理 |

## 依赖（device 相关）

board、borad-ag502、profile(api)、radio-external、radio-data，以及 communication / message-decoder / libboarddata 等。

## 在设备栈中的位置

上层业务应优先依赖本模块，而不是直接依赖具体板卡实现。

## 开发注意

- 硬件 ID 映射等场景遵循项目 SparseArray 等约束。
- Hub 指令结果要看封装返回值，不要假设必然成功。
