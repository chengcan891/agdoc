# 语言 / 主题切换流程（不重启 Activity）

> 项目硬约束：**禁止 recreate Activity 切语言/主题**，必须通过 ViewBinding 动态刷新。  
> 对应代码：`AppComponentConfig`、`AppGlobalEvent.LanguageChangeEvent` / `ThemeChangeEvent`、各 `onLanguageChanged` / `onThemeChanged`。

## 1. 目标

说明语言与显示主题如何在运行时切换，并刷新已打开页面文案与样式。

## 2. 语言切换

```mermaid
flowchart TD
    U(["设置页选择语言"]) --> S["保存 LANGUAGE 到全局设置"]
    S --> A["AppComponentConfig.applyLanguage / applyLanguageToApplication"]
    A --> C["更新 Application Configuration Locale"]
    C --> E["AppGlobalEvent.LanguageChangeEvent.post"]
    E --> ACT["Activity.onLanguageChanged"]
    E --> FRAG["各 Fragment.onLanguageChanged"]
    ACT --> VB["ViewBinding 控件重新 setText<br/>从 strings 资源取新语言"]
    FRAG --> VB
```

| 规则 | 说明 |
|------|------|
| 禁止 | `Activity.recreate()` / 杀进程重启只为切语言 |
| 必须 | 页面覆写 `onLanguageChanged`，刷新本页可见文案 |
| 资源 | 用户可见字符串进 `values` / `values-en`，禁止硬编码 |

Launch 首次选语言：走 Launch 状态机保存后进入协议页；后续在设置页切换走本流程。

## 3. 主题切换

```mermaid
flowchart TD
    U(["设置显示模式 / 主题"]) --> S["保存 DISPLAY_MODE_ID"]
    S --> E["AppGlobalEvent.ThemeChangeEvent.post"]
    E --> H["HomeContainerActivity.applyThemeWithoutRecreate"]
    H --> R["递归通知子 Fragment.onThemeChanged"]
    R --> UI["更新主题相关颜色 / 地图天空盒等"]
```

`HomeContainerActivity.onThemeChanged()` 直接调用 `applyThemeWithoutRecreate()`；并观察 `ThemeChangeEvent` 做同样处理。

地图天空盒等也可在 Home 运行时 `WorkMapRenderService.setSkyboxStyle(displayMode)` 侧同步（见 Home 初始化 / 显示设置实现）。

## 4. 基类钩子

| 类 | 钩子 |
|----|------|
| `BaseViewBindingActivity` | `onLanguageChanged()`；可观察全局事件 |
| `BaseViewBindingFragment` | `onLanguageChanged()` / `onThemeChanged()`（按基类实际方法） |
| `FragmentStackContainerActivity` | 语言变更时转发给栈内 Fragment |

新页面若有用户可见文案，**必须**在钩子里刷新，否则会出现「设置已切语言、当前页仍是旧文案」。

## 5. 排查

| 现象 | 先查 |
|------|------|
| 设置已变页面不变 | 该页是否实现钩子；是否监听 Event |
| 部分控件仍旧语言 | 漏刷；或硬编码字符串 |
| 切语言闪退 / 白屏 | 是否错误调用了 recreate |
| 主题花屏 | `applyThemeWithoutRecreate` 覆盖范围；地图天空盒 |

## 6. 关键文件

| 路径 | 说明 |
|------|------|
| `common/base-component/.../AppComponentConfig.kt` | `applyLanguage*` |
| `common/base-component/.../BaseViewBindingActivity.kt` | 语言钩子 |
| `common/base-component/.../BaseViewBindingFragment.kt` | Fragment 钩子 |
| `core-global-data/.../AppGlobalEvent.kt` | Language / Theme 事件 |
| `component-setting/.../SettingLanguageViewModel.kt` | 语言设置 |
| `component-setting/.../SettingDisplayFragment.kt` | 主题设置 |
| `component-home/.../HomeContainerActivity.kt` | 主题无重建应用 |
