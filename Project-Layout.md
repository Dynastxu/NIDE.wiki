# 目录结构

```
src/
  main/                      主进程
    index.ts                 启动顺序编排（顺序有约束，见文件注释）
    window.ts                建窗 / 重建窗口 —— 所有窗口唯一的出口（见「窗口系统」）
    confirm.ts               行为级二次确认：动作规格表 + 与渲染进程的一问一答
    lifecycle.ts             关窗与退出这两条「关门」路径的确认（挂在 close / before-quit 上）
    logger/                  日志实现：electron-log 配置、文件出口、崩溃钩子
    i18n/                    宿主本地化
      index.ts               启动语言解析、词条载荷、漏翻体检
      language-packs.ts      语言包注册表（合并与优先级）
      manifest-nls.ts        插件 manifest 文案的 %key% 解析
      preference.ts          语言偏好持久化（userData）
    plugin-host/             插件宿主：扫描 manifest、注册贡献点
      preference.ts          插件启用状态持久化（userData）
    ipc/host.ipc.ts          IPC 通道、原生菜单、插件清单与内建视图
    ipc/window.ipc.ts        窗口控制（最小化/最大化/关闭/开窗）
    ipc/project.ipc.ts       项目通道：列表、打开、目录对话框、项目文件读盘
    services/                主进程服务
      file.service.ts        插件沙箱用的文件读写
      project-store.ts       「打开过的文件夹」持久化（userData）
      project-files.service.ts  项目文件树读盘（逐层读目录、读文本文件、新建 / 重命名 / 删除 / 保存）
      project-config.service.ts 项目配置（.nide）：初始化、静默重建、配置更新
  preload/                   contextBridge 桥接层（同步暴露启动 locale、日志级别、窗口种类与项目路径；
                             其余是各业务通道的薄封装，含行为级确认的回答端口）
  renderer/src/              渲染进程（React）
    logger/                  日志出口、console 接管、window 错误监听
    MainApp.tsx              主窗口装配（工作台 + 窗口骨架）
    window/                  自绘窗口骨架：标题栏、窗口按钮、设置下拉、标题规则
                              （标题栏左侧的菜单与项目下拉：MainMenu / ProjectSelector）
    welcome/                 欢迎窗口：左导航 + 项目列表 + 左下角设置按钮
    settings/                设置窗口：左树 + 页面注册表 + 各设置页
    plugins/                 插件 UI 的加载与宿主上下文注入；插件浏览界面（PluginsBrowser）
                             宿主内建视图的组件表也在这一层（HostSlot）
    ui/                      与功能无关的小组件：菜单行 / 下拉面板、右键菜单、确认框（含行为级
                             确认的落点 ConfirmHost）、内置图标外壳
    stores/                  zustand store
    layout/ editor/ explorer/  工作台骨架、Monaco 与标签页（含保存与「未保存」那一问）、
                             文件树（含新建 / 重命名的名字对话框）
    git/                     版本控制与提交两个占位页（内建视图，见 host-view/）
    host-view/               内建视图的占位页外壳
  shared/                    主进程与渲染进程共用的纯逻辑
    logger/                  日志门面：级别、消息形状、字段归一化
    i18n/                    宿主词条表、t()、语言包类型
    confirm/                 行为级二次确认的契约：通道名、请求 / 回答形状、`{ confirm: false }` 的判定
    plugin-api/              插件契约（manifest schema、视图描述、插件清单、context、启用状态偏好）
    project/                 项目契约：记录形状、列表增删、坏文件降级；文件树规则（files.ts）；
                             项目配置（config.ts：.nide/config.yml 的形状与文本读写）
    window/                  窗口契约（种类、标题规则、IPC 通道、状态结构）
plugins/builtin/<name>/      内置插件
test/                        Vitest 测试（按模块分组：main/ shared/ fixtures/）
```

## 各区域职责

| 路径 | 说明 | 相关页面 |
|---|---|---|
| `src/main/window.ts` | 所有窗口唯一的出口，建窗 / 重建窗口 / 启动开哪个窗口（关窗确认也挂在这一处） | [窗口系统](Window-System) |
| `src/main/confirm.ts` | 行为级二次确认：动作规格表（`CONFIRM_SPECS`）与一问一答的通道 | [窗口系统](Window-System) |
| `src/main/lifecycle.ts` | 关窗与退出两条「关门」路径的确认（`close` 事件与 `before-quit`） | [窗口系统](Window-System) |
| `src/main/logger/` | electron-log 配置、文件出口与轮转、崩溃兜底 | [日志](Logging) |
| `src/shared/logger/` | 日志门面：级别、消息形状、字段归一化 | [日志](Logging) |
| `src/main/plugin-host/` | 插件宿主：扫描 manifest、注册贡献点；`preference.ts` 持久化启用状态；`host-views.ts` 登记**内建**视图 | [插件系统](Plugin-System) |
| `src/main/i18n/` | 语言解析、语言包合并、manifest 文案解析 | [本地化](Localization) |
| `src/main/services/` | 主进程服务：`file.service.ts`（插件沙箱读写）、`project-store.ts`（打开过的文件夹）、`project-files.service.ts`（项目文件读盘、新建 / 重命名 / 删除 / 保存）、`project-config.service.ts`（`.nide` 的初始化与读写） | [项目与欢迎窗口](Projects) |
| `src/main/ipc/project.ipc.ts` | 项目通道：列表 / 打开 / 目录对话框，以及项目文件与项目配置的读写通道（范围校验与**删除、换项目的二次确认**都在这里） | [项目文件与编辑器](Project-Files) |
| `src/shared/project/` | 项目契约与纯逻辑（列表增删、坏文件降级）、文件树规则（`files.ts`）与项目配置（`config.ts`） | [项目文件与编辑器](Project-Files) |
| `src/renderer/src/window/` | 自绘标题栏、窗口按钮、设置下拉、标题规则；`MainMenu`（菜单栏）与 `ProjectSelector`（项目下拉） | [窗口系统](Window-System) |
| `src/renderer/src/welcome/` | 欢迎窗口：左导航、项目列表、左下角设置按钮 | [项目与欢迎窗口](Projects) |
| `src/renderer/src/settings/` | 设置树、页面注册表、各设置页 | [设置窗口](Settings-Window) |
| `src/renderer/src/plugins/` | 插件 UI 加载与宿主上下文注入；`PluginsBrowser`（设置与欢迎窗口共用的插件界面）；`HostSlot`（内建视图的组件表） | [插件系统](Plugin-System) |
| `src/renderer/src/explorer/` | 文件树界面（宿主内建视图）：行表渲染、右键菜单（新建 / 重命名 / 删除）、名字对话框 | [项目文件与编辑器](Project-Files) |
| `src/renderer/src/git/` | 版本控制与提交两个占位页（宿主内建视图，目前各只有一行文案） | [项目文件与编辑器](Project-Files) |
| `src/renderer/src/host-view/` | 内建视图的占位页外壳（整个视图只有一行文案，两个占位视图共用） | [项目文件与编辑器](Project-Files) |
| `src/renderer/src/editor/` | 中间主编辑区：标签页条、Monaco 与 model 生命周期、保存（读 model 的正文写回磁盘）、关掉一个改过的标签页时那一问、Diff 浮层 | [项目文件与编辑器](Project-Files) |
| `src/renderer/src/ui/` | 与具体功能无关的小组件（菜单行 / 下拉面板、右键菜单、确认框、行为级确认的落点 `ConfirmHost`、内置图标外壳） | [窗口系统](Window-System) |
| `src/shared/confirm/` | 行为级二次确认的契约（通道名、请求 / 回答形状、显式跳过那一侧的判定） | [窗口系统](Window-System) |
| `src/shared/plugin-api/` | 插件契约：manifest schema、视图描述、context、启用状态偏好 | [插件系统](Plugin-System) |
| `src/shared/window/` | 窗口种类、标题规则、IPC 通道、状态结构 | [窗口系统](Window-System) |
| `plugins/builtin/<name>/` | 内置插件（`ai-agent` 目前是空目录） | [插件系统](Plugin-System) |
| `test/` | Vitest 测试，按被测模块分组（`test/shared/…`、`test/main/…`）：纯逻辑与能脱离 electron 的落盘行为 | [测试](Testing) |

---

[← 返回首页](Home)
