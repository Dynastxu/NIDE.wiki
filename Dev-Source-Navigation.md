# 开发期元素溯源

界面是分层的：主窗口里能看见的一条按钮条，可能是 `App` → `MainApp` → `WorkbenchLayout`
→ `ToolStripe` → `StripeButton` 一层层组合出来的。改一处样式或行为时，第一件事是知道
「屏幕上这个东西归哪个组件的哪一行管」——界面本身不会告诉你答案。

这一页记录仓库里唯一的官方答案：**Alt + 右键点击任意元素，弹出它的 React 组件栈，
选一行就跳到编辑器对应位置**。

只有 `npm run dev` 下可用。

## 交互

1. 在开发窗口里按住 **Alt**（macOS 上是 **Option**）移动鼠标，光标下的元素会出现描边；
2. **Alt + 右键**点击该元素，弹出组件栈菜单，每行是 `组件名 + 源码位置`；
3. 点击某一行，编辑器打开该文件并把光标落到那一行。

真实输出（在 `ToolStripe` 的按钮上 Alt + 右键）：

```
<span />          src/layout/ToolStripe.tsx:155:7
<StripeButton />  src/layout/ToolStripe.tsx:108:7
<ZoneGroup />     src/layout/ToolStripe.tsx:64:11
<ToolStripe />    src/layout/WorkbenchLayout.tsx:141:7
<WorkbenchLayout /> src/MainApp.tsx:34:7
<MainApp />       src/App.tsx:39:10
<App />           src/main.tsx:75:7
```

**左键点击不受影响**：插件只监听 `contextmenu`，且要求按住 Alt，所以应用本身的交互
一条都不会被它截走。

## 实现

由 `vite-plugin-react-click-to-component` 提供，dev server 编译期与运行时各一半：

| 位置 | 做什么 |
|---|---|
| 编译期（仅 `serve`） | 在渲染包里注入客户端脚本；并修补 React 的 `jsx-dev-runtime`，把源码位置重新挂回 fiber |
| 运行时 | 由元素取 React Fiber（`__reactFiber$*` 键，或 `__REACT_DEVTOOLS_GLOBAL_HOOK__` 注册表），沿 `_debugOwner` 上溯收集各层来源，渲染成菜单 |
| 跳转 | 选中某行后 `GET /__open-in-editor?file=<路径>:<行>`，交给 Vite dev server 内置的 launch-editor 中间件唤起编辑器 |

编译期那半不是可选项：React 19.3 起元素与 fiber 上不再有 `_debugSource`，不修补
jsx-dev-runtime 就拿不到源码位置，Alt 悬停仍会描边，但菜单出不来。

源码路径会剥掉 dev server 的 root 前缀，因此**显示与传递的都是相对项目根的路径**
（`src/layout/ToolStripe.tsx`），不是绝对路径。

## 接入点

- `electron.vite.config.ts` 的 `renderer.plugins`：`[tailwindcss(), react(), reactClickToComponent()]`
  —— 必须排在 `react()` 之后；
- `package.json` 的 `devDependencies`：`vite-plugin-react-click-to-component`。

它自己声明的范围是 `react@^18.3.1 || ^19.0.0`、`vite@^7 || ^8`。

## 只对 dev 生效

插件在 `vite build` 时两个钩子都直接返回空：客户端脚本只在 `config.command === 'serve'`
时注入，`transform` 的修补也只在 serve 下执行。因此生产产物里没有这段客户端代码，
也不会带任何源码路径。

> 这条结论来自插件的实现（`node_modules/vite-plugin-react-click-to-component/index.js`），
> 还没有在本仓库的产物里核对过：构建在受限沙箱下跑不起来（`spawn EPERM`）。要自查的话，
> 在构建产物里搜 `__open-in-editor` 或 `react-click-to-component`，应当没有命中。

## 使用注意

- **编辑器要能被探测到。** 跳转依赖 `launch-editor`，它优先读 `LAUNCH_EDITOR` 环境变量，
  否则靠进程名猜。点菜单项没反应时先设这个变量（例如 `LAUNCH_EDITOR=code`）再试。
- **这是 owner 链，不是 DOM 祖先链。** 它回答的是「谁渲染了谁」。第一行总是被点的那个
  DOM 元素，最后一行通常是入口文件的 `render()` 调用点（`src/main.tsx`），不是组件。
- **行号是编译该模块时的快照。** 热更新会重新计算；编辑器里有未保存的改动时可能有偏移。
- **不要拿它当稳定锚点。** 跨版本、跨测试要用的定位仍应使用语义化的 `data-testid` /
  角色与文案，这套机制只是给人看的开发期导航。
- **与拖拽的潜在冲突。** 运行时有一处兜底：若 `document.body.style.pointerEvents === 'none'`，
  它会改成 `auto` 并在 `body` 上打 `data-click-to-component-unlocked`。当前仓库没有任何地方
  设置 `pointer-events`（含分割条拖拽），所以这条分支不会触发；将来若为了拖拽去锁
  `body` 的指针事件，要记得它会被这个兜底解开。

## 相关

- 内联样式与 z-index 见 [窗口系统](Window-System)（菜单会读取目标元素祖先链上的最大
  `z-index`，避免被高 `z-index` 的面板盖住）。

---

[← 返回首页](Home)
