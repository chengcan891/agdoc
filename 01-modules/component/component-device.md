# component-device

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:component:component-device` |
| 路径 | `component/component-device` |
| 包名 | `com.sinognss.ag.component.device` |
| 职责 | 设备侧配置 UI：车辆/标定、农机具、RTK/GNSS |

## 关键入口

| 类型 | 类 |
|------|----|
| 路由 | `DevicePageLoader` |
| 车辆 | `DeviceVehicleHomeFragment` / Edit / Calibration / Advanced |
| 机具 | `DeviceFarmToolHomeFragment` / Edit / IsobusControl |
| RTK | `SettingRtkContainerFragment`、卫星信息、单点/PPP 等 |

## 主要子包

`vehicle`（calibration: attitude/heading/gap/ratio/offset）/ `farmtools` / `rtk`

## 核心能力

1. 车辆管理与多类标定  
2. 农机具参数与 ISOBUS 控制编辑  
3. RTK 工作模式（电台/网络等）  
4. 卫星天空图与监测  

## 协作

- 车辆/农具数据：`VehicleContextService`、User DB  
- 差分：`DiffService`（core-gnss）  
- 校准结束常调用 `WorkService.switchCalibrationMode` + `initPilotSessionSync`

## 开发注意

- 标定会改变 `WorkState.CALIBRATION`，注意与驾驶/采点互斥。
