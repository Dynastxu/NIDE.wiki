# 本地化

分**四**层，互不干涉。**中文是宿主内建的兜底，其余语言都靠语言包覆盖。**

## 1. 宿主自己的文案

唯一事实来源是 `src/shared/i18n/locales/zh-CN.ts`。它的 key 集合就是 schema：

```ts
import { useT } from '@renderer/stores/i18n.store'
const t = useT()
t('host.diff.close')          // key 写错是**编译错误**
```

语言包是**纯数据插件**，用 `contributes.locales` 声明。取词是一条**逐 key 的瀑布**：

```
第三方包  ->  内置包  ->  中文基础表
```

每个 key **各自**沿链找第一个提供它的包 —— 不是「整份包互相覆盖」。所以一个只翻了
一半的第三方包是**可用**的：它翻过的那几条生效，没翻的那几条由内置包接住，内置包也
没有的才落回中文。举个具体的：

| | a | b | c |
|---|---|---|---|
| 第三方 A（`vendor.a`） | a1 | — | — |
| 第三方 B（`vendor.b`） | a2 | b2 | — |
| 内置 | a3 | b3 | c3 |
| **实际生效** | **a1** | **b2** | **c3** |

链的排序有三层，从外到内，三层都是确定的（不依赖磁盘扫描顺序）：

1. **tier**：第三方 -> 内置。用户主动装的包优先，否则装了不生效。
2. **locale 具体度**：请求 `en-GB` 时，`en-GB` 包 -> `en` 包（语言变体之间**不**互相
   兜底：请求 `en-GB` 时 `en-US` 包够不着）。
3. **pluginId 字典序**：同 tier、同具体度下的先后。

一个 key 被链上多个包提供时，靠前的胜出，其余记进启动日志的冲突清单（译文完全相同的
重复提供不算冲突）。日志还会按包汇报「我供给了多少条」，用来定位某条文案到底是谁给的
——见 `LocaleDiagnostics.providers`。

**切换语言需要重建窗口才会生效**（会丢掉未保存的编辑器内容，所以切换前有确认框）。
入口是**设置窗口的语言页**（标题栏的「设置」→「通用」→「语言」），页面上写明了它不吃
「取消」。侧边按钮条的右键菜单只剩「显示工具窗口名称」一项 —— 那是无确认的轻量交互面，
不适合放破坏性操作。

## 2. 插件的 manifest 文案（如视图标题）

用 `%key%` 占位符，词条放插件目录下：

```
plugins/builtin/demo/
  manifest.json              "title": "%demo.hello.title%"
  package.nls.json           插件自己声明的默认语言
  package.nls.en-US.json     某个语言的翻译
```

解析链：`精确 locale → 放宽的 locale（en-US 命中 en）→ 默认表 → 原样 %key%`。
最后一档刻意保留原样，让漏翻**显眼**而不是静默变空。只有整串被 `%` 包住才算占位符，
所以 `"100% done"` 这类标题是安全的。

## 3. 插件 UI 自己的文案

宿主只提供「现在是什么语言」和插值机制，**词条数据归插件**：

```tsx
import { usePluginTranslator } from '@renderer/plugins/host-context'

const MESSAGES = {
  'zh-CN': { clicked: '已点击 {count} 次' },
  en: { clicked: 'Clicked {count} times' }
}

const t = usePluginTranslator(MESSAGES)   // 表定义在模块作用域
t('clicked', { count })
```

## 4. Monaco 的界面文案

Monaco 的右键菜单、查找框走它**自己**的 NLS 机制，不在上面三层里：
宿主加载 `monaco-editor/nls/lang/<locale>.js`，且必须在 monaco 模块被求值**之前**设好
全局（见 `src/renderer/src/monaco-env.ts` 与 `main.tsx` 的启动顺序）。
Monaco 的英文是内建默认，**不存在 `en` 文件**。

因此**切换语言必须重建窗口**（会丢掉未保存的编辑器内容，所以切换前有确认框）。

## 安装第三方语言包

放到用户数据目录下的 `plugins/<任意目录名>/`：

| 平台 | 路径 | 本机状态 |
|---|---|---|
| Windows | `%APPDATA%\nide\plugins\` | **已核实**，磁盘上就是小写 `nide` |
| macOS | `~/Library/Application Support/nide/plugins/` | 未验证 |
| Linux | `~/.config/NIDE/plugins/` | 未验证 |

目录名来自 Electron 的 `app.getName()`。两个容易踩的点：

1. **`productName` 优先于 `name`。** `package.json` 与 `electron-builder.yml` 两边都声明了
   `productName: NIDE`，所以应用名是 `NIDE`。（这条来自 Electron 文档，未在本机实测。）
2. **Windows 与 macOS 的文件系统不区分大小写**，`nide` 和 `NIDE` 是**同一个目录**，
   磁盘上保留先创建的那个大小写 —— 本机就是小写 `nide`。所以这两条路径不会因为
   大小写而分裂。**Linux 区分大小写**，两者是不同目录 —— 这正是要在 `package.json`
   里也声明 `productName` 的原因：让 dev 与打包版都落在 `NIDE`。

结构同内置语言包（`manifest.json` + 词条 JSON）。同一个 locale 同时有内置包和第三方包时，
第三方包**逐 key** 优先 —— 它没翻的 key 自动由内置包接住，不会被整份作废。启动日志会列出
被压下去的具体 key，以及每个包实际供给了多少条文案。

## 漏翻怎么发现

- **构建期**：`npm test` 里的数据校验会穷举比对宿主基础表、各语言包、各插件 manifest 词条
  的 key 集合，少一条多一条都直接失败。
- **运行期**：启动时把「链上一个包都没翻」的 key、多余的 key、以及被压下去的冲突打到
  主进程控制台。逐 key 瀑布下「某个包漏翻」不再是错误 —— 后面的包会接住它。

相关：语言页的草稿例外见 [设置窗口](Settings-Window)，测试覆盖见 [测试](Testing)，
语言包文件位置见 [目录结构](Project-Layout)。主题（配色）走的是**同一套形状**，
见 [主题](Theme)。

---

[← 返回首页](Home)
