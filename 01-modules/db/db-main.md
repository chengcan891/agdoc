# db-main

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:db:db-main` |
| 路径 | `db/db-main` |
| 包名 | `com.sinognss.sf.database` |
| 职责 | Main 库 Room 实现：农场/田块/作业线/任务/边界/处方图等业务主数据 |

## 关键入口

`ApplicationDatabase`（实现 `IMainDataBase`）、`MainDBMigration`、`GlobalConfigApi`

## 库文件

`{root}/Main/main.db`（版本以代码为准，扫描时约 612）

## 核心数据域

Farm / Customer / FieldBlock / WorkLine（多线型）/ Task / TaskTime / BorderLine / Mark / PrescriptionMap / Config 等

## 开发注意

- Schema 变更必须写 Migration，避免生产环境 destructive。
- 经 `DBServiceManager.getMainDB()` 访问。
