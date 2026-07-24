# db-manager

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:db:db-manager` |
| 路径 | `db/db-manager` |
| 包名 | `com.siongnss.ag.db.manager` |
| 职责 | 三库生命周期门面：初始化/获取/关闭 Main·User·Track，并按田块切换 Track |

## 关键入口

唯一核心类：`DBServiceManager`（单例）

## API 要点

| 方法 | 作用 |
|------|------|
| `init(app, rootPath)` | 打开三库 |
| `getMainDB()` / `getUserDB()` / `getTrackDB()` | 取接口 |
| `setTrackDb(fieldId)` | 按田块切换轨迹库 |
| `setDefaultTrackDb()` | 回退默认轨迹库 |
| `closeMainDB()` / `release()` | 关闭 |

## 分层关系

```text
业务 → DBServiceManager
         ├── Main  → db-main
         ├── User  → db-user
         └── Track → db-track（可按田块分目录）
契约：db-base（IMain/ITrack/IUser）
```

## 开发注意

- Track 切换后需重新 `getTrackDB()`。
- `WorkService` 选中田块变化时会触发 Track 绑定。
- 换存储根目录前必须 `release()`。
