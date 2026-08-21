# component-home

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:component:component-home` |
| 路径 | `component/component-home` |
| 包名 | `com.sino.component.home` |
| 职责 | 应用主壳与作业主界面：导航、地图/工具栏、状态检查、引导、运行时初始化 |

## 关键入口

| 类型 | 类 |
|------|----|
| Activity | `HomeContainerActivity`（主壳） |
| 路由 | `HomePageLoader` |
| Fragment | `HomeWorkContainerFragment`、`HomeInfoContainerFragment`、`AppCheckFragment`、`HomeGuideFragment` |
| ViewModel | `HomeWorkContainerViewModel`、`HomeRunTimeInitViewModel` |

## 主要子包

`container` / `work`（statuebar、toolBar、overlay、uturn…）/ `check` / `guide` / `language` / `handpanel`

## 核心能力

1. 首页容器与作业/信息子页切换  
2. 作业地图主界面与驾驶控制入口  
3. 状态栏、工具栏、图层叠加  
4. U-Turn / AB 偏移等辅助  
5. App 自检（GNSS / 驱动 / ISOBUS / 系统）  
6. 引导、语言、用户协议  
7. 相机 / 远程协助 / 模拟模式相关 UI  

## 相关流程文档

- [主界面运行时初始化](../../02-features/flows/home-runtime-init-flow.md)
- [启动流程](../../02-features/flows/launch-flow.md)（进入 Home 之前）
- [作业主流程](../../02-features/flows/work-main-flow.md)

## 开发注意

- 多数业务页经路由打开；主壳是少数 Manifest Activity 之一。
- 驾驶相关状态读 `WorkService`，不要绕过状态机。
