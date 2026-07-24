# db-track

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:db:db-track` |
| 路径 | `db/db-track` |
| 包名 | `com.sinognss.sf.trackdb` |
| 职责 | Track 库 Room 实现：轨迹线/点/图形与面积进度（可按田块分库） |

## 关键入口

`AppTrackDatabase`（实现 `ITrackDatabase`）

## 库文件

- 默认：`{root}/Track_Default/track.db`
- 田块：`{root}/Track_{fieldId}/track.db`

## 核心数据域

TrackLine / TrackPoint / TrackGraphic / TrackAreaProgress

## 开发注意

- 存在 `fallbackToDestructiveMigration` 风险点，升级策略需谨慎。
- 田块切换由 `DBServiceManager.setTrackDb` 驱动；`WorkSelectionCoordinator` 会联动。
