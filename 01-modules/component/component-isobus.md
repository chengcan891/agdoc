# component-isobus

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:component:component-isobus` |
| 路径 | `component/component-isobus` |
| 包名 | `com.sinognss.component.isobus` |
| 职责 | ISOBUS 业务 UI：VT/TC、GEO/SC、信息与设置、统计、首页 ISOBUS 容器 |

## 关键入口

| 类型 | 类 |
|------|----|
| 路由 | `IsobusPageLoader` |
| Fragment | `IsobusVtFragment`、`IsobusTcFragment`、`IsobusGeoControlFragment`、`IsobusScControlFragment`、Setting/Statistic/Info、`HomeIsoBusInfoContainerFragment` |

## 主要子包

`vt` / `tc` / `info` / `setting` / `statistic` / `home` / `container`

## 核心能力

1. VT 虚拟终端  
2. TC 任务控制器  
3. GEO / SC 控制页  
4. 设置、统计、连接信息  
5. 首页 ISOBUS 信息容器  

## 协作

- 数据与导出：`core-isobus-data`
- 任务应用联动：`WorkService` + `IsobusTcWorkController`
- 原生 ISOBUS 库按 PAD_FACTORY（CP/LD）条件依赖

## 开发注意

- UI 与数据层分离；改 TC 同步逻辑优先查 `core-isobus-data`。
