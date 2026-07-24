# component-work

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:component:component-work` |
| 路径 | `component/component-work` |
| 包名 | `com.sinognss.ag.component.work` |
| 职责 | 农田作业数据管理 UI：地块/边界/导线条/任务/标记/处方图/物料/客户农场 |

## 关键入口

| 类型 | 类 |
|------|----|
| 路由 | `WorkPageLoader` |
| 容器 | `FieldHomeContainerFragment` |
| 典型页 | 边界/作业线库与创建、各 Survey 页、任务库、标记、处方图、物料、客户农场 |

## 主要子包

`field` / `boundary` / `block` / `workline` / `task` / `marker` / `prescription` / `material` / `farm` / `customerfarm` / `summary`

## 核心能力

1. 农田首页多 Tab 与地图联动  
2. 边界 / 导线条创建与库管理（多线型测绘）  
3. 任务 / 标记 / 处方图管理  
4. 地块、客户农场、物料管理  
5. 作业摘要统计  

## 协作

- 采点/应用线：调用 `core-work`（`WorkService`、Survey/Pilot）
- 地图：`core-map`（通用）与 `core-work-map`（作业）
- 数据：`db-manager`

## 开发注意

- 测线完成后应用作业线应走 `WorkService.updateSelection`，保证持久化与地图一致。
