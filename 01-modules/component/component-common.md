# component-common

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:component:component-common` |
| 路径 | `component/component-common` |
| 包名 | `com.sinognss.component.common` |
| 职责 | 跨业务通用 UI：Fragment 栈容器、导航栏、文件浏览、本地导入导出、云下载/分享 |

## 关键入口

| 类型 | 类 |
|------|----|
| Activity | `StatueBarFragmentStackContainerActivity`、`NavigationFragmentStackContainerActivity` |
| 路由 | `CommonPageLoader` |
| Fragment | 文件浏览器、导入/导出、云下载/导出、`HomeNavigationBarFragment` |

## 主要子包

`navigation` / `file` / `dataexchange` / `cloud` / `statue`

## 核心能力

1. 通用 Fragment 栈容器  
2. 首页导航栏  
3. 本地/云端文件交换  
4. 作业状态栏可复用子页  

## 开发注意

- 其他 component 的通用跳转/文件能力优先复用本模块，避免复制一套浏览器。
- 导入导出执行器常与 `core-app` 的 Executor 配合。
- 云文件分享底层走 `cloud:file-share`（依赖 `sino-cloud`）；TCP 业务上云见 [core-cloud](../core/core-cloud.md) / [cloud-flow](../../02-features/flows/cloud-flow.md)。
