# 插件系统

插件是 `plugins/builtin/<目录名>/` 下的一个目录，至少含 `manifest.json`。
宿主**只读它的 manifest**，不启动插件后端 —— 因此插件的元信息必须是纯数据。

## manifest

```jsonc
{
  "id": "builtin.demo",
  "name": "Demo Plugin",
  "version": "0.1.0",
  "permissions": ["fs:read"],
  "contributes": {
    "views": [
      {
        "id": "demo.hello",
        "title": "%demo.hello.title%",   // 见「本地化」
        "icon": "file",                   // 内置图标名，或一整段 SVG 字符串
        "location": "rightTop",           // 7 个位置之一
        "entry": "src/ui/index.tsx"       // 相对插件目录
      }
    ],
    "locales": [
      { "locale": "en-US", "label": "English", "file": "locales/en-US.json" }
    ]
  }
}
```

`location` 可选值：`leftTop` `leftBottom` `rightTop` `rightBottom` `bottomLeft`
`bottomRight` `main`。（`sidebar` / `panel` 是旧契约，会被自动映射。）

`requiresRestart` 由插件自己在 manifest 里声明（宿主不猜），语义见
[设置窗口 · 草稿模型](Settings-Window#草稿模型)。

`locales` 是**纯数据贡献点**：不需要 UI 入口、不需要激活事件、不需要权限，宿主只从
插件目录里读一个 JSON。细节见[本地化](Localization)。

主题**不在贡献点里**：配色目前是宿主样式表里的具体色阶，插件要自带配色得先让色阶
可注入（见[主题](Theme) 的「当前限制」）。

## UI 的构建期打包

插件 UI 由渲染进程在**构建期**用 `import.meta.glob` 打包 —— 渲染进程在 Chromium
沙箱里没有 fs，无法加载任意磁盘路径。新增插件后需要重启 dev server，它的 UI 入口
才会被重新收集进那张映射表。

## 宿主做什么

- 扫描内置 / 第三方插件目录；
- 注册视图贡献点与权限；
- 提供带**路径穿越防护**的沙箱文件 API；
- 主进程广播启用状态变化，主窗口据此重拉视图。

## 内建视图：宿主功能也走这套视图表

宿主自己的界面（**文件树**、**版本控制**与**提交**这几个占位页）**不另开一条路**，
而是和插件视图注册进同一张表：一个区同一时刻只展示一个视图，如果内建视图另走一条，
就会出现「插件视图和内建视图同时占着左上角」这种没有答案的布局问题。

两处的差别只有来源：

| | 插件视图 | 内建视图 |
|---|---|---|
| 声明在哪 | `plugins/builtin/<dir>/manifest.json` | `src/main/plugin-host/host-views.ts` |
| 标题 | manifest 的 `%key%`，按当前语言解析 | 宿主词条表的 key |
| 组件怎么加载 | 渲染进程构建期 `import.meta.glob`（`PluginSlot`） | 静态 import（`HostSlot`） |
| `pluginId` | manifest 里的 id | `host`（见 `shared/plugin-api` 的常量） |

`host:get-plugin-views` 把内建视图接在插件视图**前面**，于是它们成为各自区的第一个
视图 —— 某个区的 `activeViewId` 还是 null 时默认展示的就是它。左上角因此默认是文件
树，而不是演示面板。

入口**不限于按钮条**：提交页的入口在标题栏菜单里（`MainMenu` 调布局 store 的
`showView('leftTop', 'host.commit')`），页面仍然是同一张表里的一个视图 ——
菜单因此不必自己实现一套页面装配，而且它与按钮条上那颗提交按钮是**同一个视图**，
选中态自然跟着走。这也是「内建功能一律登记成视图」这条约定的直接好处。

内建视图的组件表是**编译期**的：主进程的 `HOST_VIEWS` 与渲染进程的
`HOST_VIEW_COMPONENTS` 必须一一对应。少一条的表现是「按钮在、内容区空着」，所以
`HostSlot` 对认不出的 id 会直接显示一句说明。

## 当前限制

- **插件后端沙箱**：宿主目前只读 manifest，不启动插件后端子进程
  （见 `src/main/plugin-host/loader.ts` 的说明）。
- **插件市场**：设置里的「插件市场」标签页只有一句占位文案。
- **插件卸载**：卸载按钮一律置灰（内置插件是永久设计，用户插件是待办）。

启用 / 禁用状态**已经落盘**：宿主把它写进 userData 下的
`plugin-preferences.json`（纯规则在 `shared/plugin-api/preference.ts`，读写与路径解析在
`main/plugin-host/preference.ts`），启动时读回。落盘的只有插件 id，宿主不因为一次
勾选去动插件目录。

它当前**只驱动视图显隐**（渲染进程按它过滤视图列表）：纯数据插件（语言包）的词条是宿主
启动时读进注册表的，禁用它们不会把词条摘掉 —— 这条限制在「启用状态真正作用于主进程侧
贡献点」之前一直存在。

其余待办见 [项目现状](Project-Status)。

相关：插件文案本地化见 [本地化](Localization)，主题贡献见 [主题](Theme)，
插件页 UI 见 [设置窗口](Settings-Window)。

---

[← 返回首页](Home)
