# db-base

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:db:db-base` |
| 路径 | `db/db-base` |
| 包名 | `com.sinognss.ag.db.base` |
| 职责 | DB 抽象层：三库接口、Entity、DAO 接口、路径与业务常量 |

## 关键入口

| 类 | 作用 |
|----|------|
| `IMainDataBase` | Main 库契约 |
| `ITrackDatabase` | Track 库契约 |
| `IUserDatabase` | User 库契约 |
| `DBConstant` | 目录与库名常量 |
| `entity.*` / `dao.*` / `constant.*` | 实体、DAO、业务常量 |

## 依赖

common-utils-java、libdata；可按 flavor 引入 ISOBUS 相关库。  
**无其他 db 实现依赖。**

## 开发注意

- 上层业务应依赖本模块契约，而不是直接依赖 Room 实现类。
- 新增表/字段：先改 base 契约，再改对应实现模块 + Migration。
