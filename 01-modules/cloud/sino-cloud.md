# sino-cloud

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:cloud:sino-cloud` |
| 路径 | `cloud/sino-cloud` |
| 包名 | `com.sinognss.cloud` |
| 职责 | 司南 **HTTP** 云能力：设备、用户、文件、固件相关、SOS、地址配置等 |

## 关键入口

| 包/类 | 作用 |
|-------|------|
| `api/*` | HTTP 请求/响应、URL、错误码 |
| `device/*` | 设备侧 HTTP 服务 |
| `file/*` | 云文件管理 |
| `user/*` | 登录、验证码、账号类型 |
| `forward/*` | 网络设备转发 |
| `track/*` | 轨迹实体（HTTP 侧） |
| `Config` / `CloudAddressManager` | 环境与地址 |

## 依赖

Android 库：OkHttp、fastjson2、`common-utils-app`、`common-log`。

## 协作

- **被调**：`cloud:file-share`；部分 app/setting/固件下载路径也可能直接用
- **与 libcloud 分工**：libcloud = TCP 业务长连接；sino-cloud = HTTP REST/文件类接口

## 开发注意

- 不要在本模块编排作业选择态；业务编排放 `core-cloud`。
- 文件分享上层优先走 `file-share`，避免 UI 直接散落调 `FileManager`。
