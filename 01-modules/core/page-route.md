# page-route

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:core:page-route` |
| 路径 | `core/page-route` |
| 包名 | `com.sino.page.route` |
| 职责 | 跨组件页面路由与导航（Fragment / Dialog / Activity） |

## 关键入口

| 类 | 作用 |
|----|------|
| `PageRoute` | 路由单例，按路径打开目标页 |
| `RouteModuleConfig` | 各业务模块路由路径配置 |
| `RouteDestination` | 路由目标类型 |
| `SubPageController` | 子页面 Fragment 栈控制 |
| `IPageLoader` / `IHomePageLoader` / `ICommonPageRouter` | SPI 页面加载接口 |

## 依赖

- project：`:common:base-component`
- 被几乎所有 `component-*`、`core-app`、`core-global-data`、`app` 使用

## 协作方式

各 `component` 实现 `IPageLoader`，经 AutoService 注册；`PageRoute` 按模块 tag 找到 Loader 再创建页面。  
**不要**在 core 业务模块里直接依赖具体 Fragment 类。

## 开发注意

- 新增跨包页面：在 `RouteModuleConfig` 增加路径，并在对应模块 `*PageLoader` 注册。
- UI 跳转统一走 `PageRoute`，避免散落 Intent。
