# 目录结构

```
src/
  main/                      主进程
    index.ts                 启动顺序编排（顺序有约束，见文件注释）
    window.ts                建窗 / 重建窗口 —— 所有窗口唯一的出口（见「窗口系统」）
    logger/                  日志实现：electron-log 配置、文件出口、崩溃钩子
    i18n/                    宿主本地化
      index.ts               启动语言解析、词条载荷、漏翻体检
      language-packs.ts      语言包注册表（合并与优先级）
      manifest-nls.ts        插件 manifest 文案的 %key% 解析
      preference.ts          语言偏好持久化（userData）
    plugin-host/             插件宿主：扫描 manifest、注册贡献点
    ipc/host.ipc.ts          IPC 通道、原生菜单、插件清单
    ipc/window.ipc.ts        窗口控制（最小化/最大化/关闭/开窗）
    services/                主进程服务
  preload/                   contextBridge 桥接层（同步暴露启动 locale、日志级别与窗口种类）
  renderer/src/              渲染进程（React）
    logger/                  日志出口、console 接管、window 错误监听
    MainApp.tsx              主窗口装配（工作台 + 窗口骨架）
    window/                  自绘窗口骨架：标题栏、窗口按钮、设置下拉
    settings/                设置窗口：左树 + 页面注册表 + 各设置页
    plugins/                 插件 UI 的加载与宿主上下文注入
    stores/                  zustand store
    layout/ editor/          工作台骨架与 Monaco 封装
  shared/                    主进程与渲染进程共用的纯逻辑
    logger/                  日志门面：级别、消息形状、字段归一化
    i18n/                    宿主词条表、t()、语言包类型
    plugin-api/              插件契约（manifest schema、视图描述、插件清单、context）
    window/                  窗口契约（种类、IPC 通道、状态结构）
plugins/builtin/<name>/      内置插件
test/                        Vitest 测试
```

## 各区域职责

| 路径 | 说明 | 相关页面 |
|---|---|---|
| `src/main/window.ts` | 所有窗口唯一的出口，建窗 / 重建窗口 | [窗口系统](Window-System) |
| `src/main/logger/` | electron-log 配置、文件出口与轮转、崩溃兜底 | [日志](Logging) |
| `src/shared/logger/` | 日志门面：级别、消息形状、字段归一化 | [日志](Logging) |
| `src/main/plugin-host/` | 插件宿主：扫描 manifest、注册贡献点 | [插件系统](Plugin-System) |
| `src/main/i18n/` | 语言解析、语言包合并、manifest 文案解析 | [本地化](Localization) |
| `src/main/services/` | 主进程服务，目前只有 `file.service.ts` | [项目现状](Project-Status) |
| `src/renderer/src/window/` | 自绘标题栏、窗口按钮、设置下拉 | [窗口系统](Window-System) |
| `src/renderer/src/settings/` | 设置树、页面注册表、各设置页 | [设置窗口](Settings-Window) |
| `src/shared/plugin-api/` | 插件契约：manifest schema、视图描述、context | [插件系统](Plugin-System) |
| `src/shared/window/` | 窗口种类、IPC 通道、状态结构 | [窗口系统](Window-System) |
| `plugins/builtin/<name>/` | 内置插件（`ai-agent` 目前是空目录） | [插件系统](Plugin-System) |
| `test/` | Vitest 测试 | [测试](Testing) |

---

[← 返回首页](Home)
