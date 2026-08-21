# file-share

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:cloud:file-share` |
| 路径 | `cloud/file-share` |
| 包名 | `com.sinognss.share` |
| 职责 | 云文件分享：上传/下载/分享链接、Bucket、缓存路径配置 |

## 关键入口

| 类 | 作用 |
|----|------|
| `FileSharaConfig` | 缓存目录、用户、applicationId、域名初始化 |
| `FileShareManager` / `FileShareService` | 分享流程 |
| `FileUploadService` / `FileDownloadService` | 上传下载 |
| `FileOperationManager` | 文件操作编排 |
| `BucketOperationService` | 桶操作 |
| `cloud/status/*` | 错误码与状态转换 |

## 依赖

- `cloud:sino-cloud`（HTTP）
- `common-utils-app` / `common-utils-android` / `common-log`

## 协作

- **被调**：`component-common` 文件/云交换 UI；`AppLaunchInitializer` 会 `FileSharaConfig.initConfig(cacheDir)`
- **不负责**：司南 TCP 保活、大田补贴、作业下发（那些在 `core-cloud`）

## 开发注意

- 使用前必须 `FileSharaConfig.initConfig`，否则缓存路径为空。
- 与作业主数据同步（田块/任务）不是本模块职责。
