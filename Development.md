# 开发与命令

## 环境要求

- **Node**：仓库的工具链（install / typecheck / lint）只在 **Node 24.21.0** 上跑过。
- npm

注意应用**运行时不受系统 Node 影响** —— Electron 自带 Node 与 V8，系统 Node 只服务于
构建和测试工具（Vite / Vitest / ESLint / tsc）。所以换 Node 版本出问题，坏的是工具链，
不是应用本身。

下游依赖自己声明的范围是：`electron@44` 要求 `>= 22.12.0`，`vitest@5` 声明
`^22.12.0 || ^24.0.0 || >=26.0.0`（注意**不含 25.x**）。这些数字是**它们的**兼容性
声明，不是本项目的验证结论 —— 22.12+ / 24.x 大概率可用，26+ 完全没试过。

所以 `package.json` 里刻意**不写 `engines`**：与其写一个没实测过的范围，不如不写。
等真的在 CI 上跑通多个版本再补。

## 快速开始

```bash
npm install
npm run dev          # 开发（HMR）
npm run check        # 门禁：类型检查 + lint + 测试
npm run build:win    # 打包（另有 build:mac / build:linux）
```

## 命令

| 命令 | 作用 |
|---|---|
| `npm run dev` | 启动开发环境（HMR） |
| `npm run check` | `typecheck` + `lint` + `test`；`build` 与 CI 都走它 |
| `npm test` / `test:watch` | 跑测试 / 监听模式 |
| `npm run typecheck` | 分别检查 node 侧与 web 侧两个 TS 工程 |
| `npm run lint` / `format` | ESLint / Prettier |
| `npm run build` | 跑门禁后构建主进程 / 预加载 / 渲染三份 bundle，**不出安装包** |
| `npm run build:win` / `:mac` / `:linux` | 在 `build` 基础上用 electron-builder 出对应平台安装包 |
| `npm run build:unpack` | 只出解包目录（`--dir`），调试用 |

## 开发注意事项

- 新增插件后需要**重启 dev server**，它的 UI 入口才会被 `import.meta.glob` 重新收集
  （见 [插件系统](Plugin-System)）。
- 切换语言会重建窗口并丢掉未保存的编辑器内容，属于刻意设计
  （见 [本地化](Localization)）。
- 日志一律走 `loggerFor(scope)`，不直接 `console.log`；文案用英文，结构化字段放第二个
  参数。级别用 `NIDE_LOG_LEVEL=debug` 打开（见 [日志](Logging)）。
- 想定位屏幕上某个元素是哪个组件的哪一行渲染的，用 **Alt + 右键**点击它，弹出组件栈后
  选一行即可跳到编辑器（见 [开发期元素溯源](Dev-Source-Navigation)）。
- 测试跑不起来时（`spawn EPERM`）是沙箱不允许 esbuild 起子进程，不是代码问题。

---

[← 返回首页](Home)
