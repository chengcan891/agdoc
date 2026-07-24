# core-map

## 基本信息

| 项 | 内容 |
|----|------|
| Gradle | `:core:core-map` |
| 路径 | `core/core-map` |
| 包名 | `com.siongnss.ag.core.map`（注意拼写 siongnss） |
| 职责 | 基于 OPFMaps 的通用矢量/叠加地图 UI（非作业 3D 地图） |

## 关键入口

| 类 | 作用 |
|----|------|
| `GraphicMapController` | 图形地图控制 |
| `CommonGraphicMapFragment` / `GraphicMapFragment` | 图形地图页 |
| `CommonMapFragment` / `MapBackgroundFragment` | 通用/底图 |
| `PointOverlayController` | 点覆盖物 |
| `ObjectOverlay` 及各类实现 | Polyline/Polygon/Circle/Bitmap |
| `CommonMapViewModel` | 地图 ViewModel |

## 依赖

- 无其他 core；依赖 opfmaps / osmdroid / common-* / libdata

## 与 core-work-map 区别

| 模块 | 场景 |
|------|------|
| core-map | 选点、通用矢量编辑、设置里地图选点等 |
| core-work-map | 作业主界面 AG 地图（线/轨迹/边界/农具） |

## 开发注意

- 作业驾驶主界面地图不要误用本模块 API。
