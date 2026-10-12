# NIDE Wiki

**NIDE（Novel IDE）** —— AI 辅助的**小说工程化** IDE 编辑器。

技术选型：Electron（客户端框架）+ Monaco（编辑器）+ TypeScript。

> **项目处于初期。** 本 Wiki 里「目标」是方向，「现状」逐条列了仓库中**真实存在**的东西。
> 两者混着看会把规划当成已实现的功能。

## 页面索引

| 页面 | 内容 |
|---|---|
| [项目现状](Project-Status) | 目标方向、已落地 / 尚未实现的完整清单 |
| [窗口系统](Window-System) | 无边框窗口骨架、自绘标题栏、窗口种类与生命周期 |
| [项目与欢迎窗口](Projects) | 打开过的文件夹、启动开哪个窗口、欢迎窗口 |
| [项目文件与编辑器](Project-Files) | 左侧文件树、中间标签页、能打开哪些文件、沙箱边界 |
| [设置窗口](Settings-Window) | 设置树、草稿模型、插件启用 / 禁用 |
| [插件系统](Plugin-System) | manifest 契约、贡献点、宿主扫描与沙箱文件 API |
| [本地化](Localization) | 四层本地化机制、逐 key 瀑布、语言包安装 |
| [主题](Theme) | 内置深色 / 浅色两套、浅色是深色的逐条翻译 |
| [目录结构](Project-Layout) | 仓库各目录的职责 |
| [开发与命令](Development) | 环境要求、npm 脚本 |
| [开发期元素溯源](Dev-Source-Navigation) | Alt + 右键点击元素跳到对应源码 |
| [测试](Testing) | 测试覆盖范围与需要人工验证的部分 |

## 快速开始

```bash
npm install
npm run dev          # 开发（HMR）
npm run check        # 门禁：类型检查 + lint + 测试
npm run build:win    # 打包（另有 build:mac / build:linux）
```

环境要求见 [开发与命令](Development)。

## 相关链接

- 源码仓库：<https://github.com/Dynastxu/NIDE>
