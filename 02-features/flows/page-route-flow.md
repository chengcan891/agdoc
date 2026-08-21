# 页面路由与 Home 子页流程

> 对应代码：`core/page-route` 的 `PageRoute` / `RouteModuleConfig` / `IPageLoader`  
> Home 容器：`HomeContainerActivity`  
> 模块文档：[page-route.md](../../01-modules/core/page-route.md)

## 1. 目标

说明跨模块页面如何打开，以及 Home 底栏子页如何切换与缓存。

## 2. 角色

| 类 | 职责 |
|----|------|
| `PageRoute` | 统一导航 API |
| `RouteModuleConfig` | 路径常量与模块划分 |
| `IPageLoader` + `@AutoService` | 各 component 注册页面工厂 |
| `HomePageLoader` / `WorkPageLoader` / … | 具体 destination |
| `HomeContainerActivity` | Home 子容器 hide/show + 动画 |
| `FragmentStackContainerActivity` | 非 Home 的 Fragment 栈容器 |

## 3. 跨模块导航

```mermaid
flowchart TD
    A(["PageRoute.navigation(context, path, extras)"]) --> B["loadRouteDestination"]
    B --> C["按 path 映射 ModuleTag<br/>Home/Work/Setting/Device/ISOBUS/Common"]
    C --> D["ServiceLoader.load(IPageLoader)<br/>找匹配 Loader"]
    D -->|找不到| E["throw findRouteFail"]
    D -->|找到| F["loader.loadPage → RouteDestination"]
    F --> G{"Destination 类型"}
    G -->|Activity| H["startActivity / ActivityResultLauncher"]
    G -->|Fragment| I{"supportNavigation?"}
    I -->|是| J["FragmentStackContainerActivity<br/>或 NAVIGATION_PAGE_CONTAINER"]
    I -->|否| K["其它嵌入策略"]
    G -->|Dialog| L["按约定展示 DialogFragment"]
```

新增跨模块页必须：

1. 在 `RouteModuleConfig` 增加 Path  
2. 在对应 `*PageLoader` 返回 Destination  
3. Loader 被 AutoService 正确注册

## 4. Home 子页切换

```mermaid
flowchart TD
    T(["底栏 / 业务触发"]) --> E["PageRoute.sendHomeNativeEvent(path, startView)<br/>或 homeNavigationEvent"]
    E --> F{"finishToHome 默认 true?"}
    F -->|是| G["关闭其它 Activity 回到 Home"]
    F -->|否| H
    G --> H["HomeContainerActivity 观察事件"]
    H --> I["updateSubContainerPageType"]
    I --> J{"pageCache 已有 Fragment?"}
    J -->|否| K["loadFragment 创建并缓存"]
    J -->|是| L["复用缓存"]
    K --> M["hide 旧页 + show 新页"]
    L --> M
    M --> N["HomeNavigationLayoutHost.bindNavigationBar"]
    N --> O["FragmentContainerRevealAnimator"]
```

| 点 | 说明 |
|----|------|
| `pageCache` | 同 path 复用 Fragment，避免重复创建 |
| `setHomeActivity` | Launch 进 Home 后绑定，供全局回 Home |
| 未实现 Path | 如部分 `HOME_PARAM` / `HOME_FARMTOOL` 在 Loader 返回 null，打开会失败 |

## 5. Setting 子栈

Setting 等模块可通过 `PageRoute.setSubPageController()` + `popPage()` 管理页内栈，与 Home 底栏切换是两套机制，不要混用。

## 6. 常用入口示例

| 场景 | 调用 |
|------|------|
| Launch → Home | `PageRoute.navigation(..., HomePath.HOME_MAIN)` |
| 打开作业某页 | `navigation(..., WorkPath.xxx)` |
| 底栏切作业/信息 | `sendHomeNativeEvent` / `homeNavigationEvent` |
| 文件浏览 / 导入导出 | `navigationFileExplore` / `navigationFileImport` / `navigationFileExport` |

## 7. 失败与排查

| 现象 | 先查 |
|------|------|
| findRouteFail | Path 是否在 Config；Loader 是否 AutoService；模块是否打进 APK |
| Home 子页空白 | `loadFragment` 返回 null；缓存异常；容器 id |
| 打不开又回不了 Home | `setHomeActivity` 是否已设置；`finishToHome` |
| 动画异常 | `FragmentContainerRevealAnimator`；startView 是否为空 |

## 8. 关键文件

| 路径 | 说明 |
|------|------|
| `core/page-route/.../PageRoute.kt` | API |
| `core/page-route/.../RouteModuleConfig.kt` | Path |
| `core/page-route/.../IPageLoader.kt` | SPI |
| `component-home/.../HomePageLoader.kt` | Home 路由 |
| `component-home/.../HomeContainerActivity.kt` | 子页切换 |
| 各 `component-*/.../*PageLoader.kt` | 业务页注册 |
