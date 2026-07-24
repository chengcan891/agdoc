# AG6.0 开发文档

> **独立 Git 仓库**，与 `ag6.0` 工程代码仓库分离管理。  
> 本地路径：`D:\WorkSpace\git\ag6.0-doc_cc`  
> 对应代码工程：`D:\WorkSpace\git\ag6.0`  
> 可同步到金山文档，或按需导入 Markdown。

## 仓库说明

| 项 | 说明 |
|----|------|
| 本仓库 | 仅文档，独立 `git init` / commit / 历史 |
| ag6.0 工程 | 不包含本目录；`.gitignore` 仍忽略工程内若残留的 `/doc_cc/` |
| 版本管理 | 在本目录下执行 git 命令，勿与 ag6.0 混用 |

常用命令：

```bat
cd /d D:\WorkSpace\git\ag6.0-doc_cc
git status
git add .
git commit -m "docs: 更新说明"
```

## 文档怎么读

| 优先级 | 目录 | 适合谁 |
|--------|------|--------|
| 先看 | [00-overview](./00-overview/) | 新人、跨模块协作 |
| 查模块 | [01-modules](./01-modules/) | 找「代码落在哪个模块」 |
| 查功能 | [02-features](./02-features/) | 查具体业务能力 |

## 目录索引

### 00 总览

- [项目架构总览](./00-overview/project-architecture.md)
- [模块地图](./00-overview/module-map.md)
- [运行时启动链路](./00-overview/runtime-boot.md)

### 01 模块文档

见 [01-modules/README](./01-modules/README.md)

- **core**：page-route / global-data / app / work / work-map / device / gnss / map / isobus-data / camera / remote-control
- **component**：home / work / device / setting / common / isobus
- **device**：common / board / borad-ag502 / profile / radio-data / radio-external
- **db**：manager / base / main / track / user

### 02 功能文档

- [功能索引](./02-features/README.md)
- [WorkService（作业服务）](./02-features/work-service.md)

## 维护约定

1. **总览**：分层与依赖，不写过细实现。
2. **模块**：一模块一文，写职责、入口、依赖边界。
3. **功能**：一功能一文，写状态机、关键类、调用链、文件索引。
4. 类名尽量带完整包名，方便检索。
5. 与代码不一致时，以 `ag6.0` 代码为准，并回写本文档。

## 同步到金山文档

1. 打开团队文档空间。
2. 按本目录结构建文件夹。
3. 复制 Markdown 粘贴，或使用「导入 Markdown」。
