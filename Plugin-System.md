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

## UI 的构建期打包

插件 UI 由渲染进程在**构建期**用 `import.meta.glob` 打包 —— 渲染进程在 Chromium
沙箱里没有 fs，无法加载任意磁盘路径。新增插件后需要重启 dev server，它的 UI 入口
才会被重新收集进那张映射表。

## 宿主做什么

- 扫描内置 / 第三方插件目录；
- 注册视图贡献点与权限；
- 提供带**路径穿越防护**的沙箱文件 API；
- 主进程广播启用状态变化，主窗口据此重拉视图。

## 当前限制

- **插件后端沙箱**：宿主目前只读 manifest，不启动插件后端子进程
  （见 `src/main/plugin-host/loader.ts` 的说明）。
- **插件市场**：设置里的「插件市场」标签页只有一句占位文案。
- **卸载与启用状态持久化**：卸载按钮一律置灰；启用状态只在本次运行内有效。

其余待办见 [项目现状](Project-Status)。

相关：插件文案本地化见 [本地化](Localization)，插件页 UI 见 [设置窗口](Settings-Window)。

---

[← 返回首页](Home)
