# component-setting

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:component:component-setting` |
| 路径 | `component/component-setting` |
| 包名 | `com.sinognss.component.setting` |
| 职责 | 系统设置与升级中心：显示/导航/安全/注册/NMEA、本地与在线升级、数据传输 |

## 关键入口

| 类型 | 类 |
|------|----|
| 路由 | `SettingPageLoader` |
| 容器 | `SettingSystemContainerFragment` |
| 升级 | `UpdateLocalFileScanFragment`、`UpdateOnlineFragment`、`UpdateAppOnlineFragment` |
| 其他 | `SystemDataTransFragment`、`MapPickerFragment`、各 Setting*Fragment |

## 主要子包

`system`（display/global/navigation/alarm/camera/handpanel/nmea/register…）/ `update` / `datatrans`

## 核心能力

1. 系统设置多 Tab  
2. NMEA 输出、注册、关于/帮助  
3. 本地/在线升级  
4. 系统数据传输  
5. 地图选点（opfmaps）  

## 开发注意

- 设置项持久化优先走 `core-global-data` Key。
- 升级流程与 `core-app` UpdateManager / `core-device` 固件升级区分清楚（App vs 固件）。
