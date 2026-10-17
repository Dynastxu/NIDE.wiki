# 测试

```bash
npm test
```

## 覆盖范围

覆盖的是**不依赖 electron 的纯逻辑**：

- locale 归一化与候选链
- Monaco locale 映射
- 语言包合并与优先级
- manifest `%key%` 解析
- 加载器对不可信输入的处理（路径穿越、坏 JSON、非字符串值）
- 仓库内本地化数据的一致性
- 日志门面：级别过滤、消息形状、字段归一化（含循环引用与深度截断）
- 项目列表的纯逻辑：路径规范化、坏 store 的降级、去重与上限、移除后的 `lastOpened`
- 项目**文件树**的纯逻辑：支持哪些文本格式、忽略哪些目录（含 `.nide`）、路径是否落在项目内、
  条目排序、**新建与重命名共用的名字校验**，以及「名字按原样落盘」的代价（没有扩展名的
  文件确实打不开 —— 这条写成用例，是为了拦住「顺手补个 .md」）
- **重命名与删除的写盘**：绝不覆盖（文件 / 目录 / 符号链接占着名字时都拒绝）、不跟着
  符号链接走（递归删链接会走到根外面）、跑不出允许的根、只改大小写时不留中间名、
  **根自己不能删**、目标本来就不在了算成功（起真的临时目录，用真的文件与链接去撞它）
- **保存的写盘**：覆盖式写入写的就是那一个文件（多字节内容与 CRLF 原样落盘）、
  保存后目录里不留临时件、根外写不了、不跟着符号链接写（链接指向的根外文件一个字没动）、
  目标已经不在了**不**重建、宿主读不懂的格式不写、超出上限的正文不写、
  正文不是字符串时拒绝；以及宿主的临时件不进文件树（按前缀判，`.gitignore` 照常列出）
- **项目配置**的纯逻辑：四个分区与默认值、相对路径校验（`..` / 绝对路径 / 盘符 / 空段落）、
  角色图鉴名只能一段、补丁「一个分区不合格就一项都不改」、`config.yml` 的解析与序列化
  （含引号转义、坏写法判坏），以及合并之前那一版两份文件的读取（扁平配置 + `gallery.yml`）
- 插件启用状态偏好的纯逻辑：坏文件降级、脏 id 与重复项的收敛、无变化时不产生新对象

对应文件：

| 文件 | 内容 |
|---|---|
| `test/shared/i18n/locale-data.test.ts` | 仓库内本地化数据的一致性（key 集合穷举比对） |
| `test/main/i18n/i18n-logic.test.ts` | locale 归一化、候选链、Monaco locale 映射、语言包合并与优先级 |
| `test/main/plugin-host/locale-loader.test.ts` | manifest `%key%` 解析、加载器对不可信输入的处理 |
| `test/main/logger/logger-format.test.ts` | 日志落盘那一行的形状（electron-log 的消息约定） |
| `test/shared/logger/logger.test.ts` | 日志门面的级别过滤、dispatch、字段归一化 |
| `test/shared/project/project-store.test.ts` | 项目列表的纯逻辑（`src/shared/project/index.ts`） |
| `test/shared/project/project-files.test.ts` | 文件树的纯逻辑（`src/shared/project/files.ts`）：格式判定、忽略表、路径包含、排序、名字校验 |
| `test/shared/project/project-tree.test.ts` | 文件树的**行表构建与可见性判定**（`src/shared/project/tree.ts`）：子项有没有进行表、只看某一支、缩进辅助线 |
| `test/shared/project/project-config.test.ts` | 项目配置的纯逻辑（`src/shared/project/config.ts`）：配置形状、路径校验、补丁应用、`config.yml` 的读写、旧格式的读取 |
| `test/shared/project/project-switch.test.ts` | 「这次打开会不会丢掉一个已经打开的项目」（`isProjectSwitch`）：从欢迎窗口打开不问、重复打开同一个不问 |
| `test/shared/confirm/confirm-contract.test.ts` | 二次确认契约的两个纯函数：`{ confirm: false }` 的判定（坏载荷一律按「要问」）与回答的形状校验 |
| `test/main/services/project-files-rename.test.ts` | 重命名的写盘（`src/main/services/project-files.service.ts`）：不覆盖、不跟链接、根边界、只改大小写 |
| `test/main/services/project-files-delete.test.ts` | 删除的写盘（同一模块）：根不能删、不跟链接（含目录链接）、根外删不掉、本来就不在算成功 |
| `test/main/services/project-files-write.test.ts` | 保存的写盘（同一模块）：覆盖式写入、临时件 + 原子替换不留痕、目标没了不重建、不跟链接、不写读不懂的格式、超出上限拒绝、临时件不进树 |
| `test/main/services/project-config-gallery.test.ts` | 角色图鉴的落盘（`src/main/services/project-config.service.ts`）：新建项目的默认图鉴、改注册表写进 `config.yml`、旧格式两份文件的合并与旧文件清理 |
| `test/shared/plugin-api/plugin-preference.test.ts` | 插件启用状态偏好的纯逻辑（`src/shared/plugin-api/preference.ts`） |
| `test/fixtures/plugin-fixture.ts` | 测试用插件夹具 |

## 未覆盖

**未覆盖**：窗口重建、原生菜单、确认框**本身**（它在主进程与渲染进程之间的一问一答：
只有两侧的纯函数被测到，见上一节）、Monaco NLS 实际生效、IPC 往返、日志落盘与轮转、
自定义标题栏的一切（拖拽、三个窗口按钮、设置下拉）、设置窗口（设置树、草稿模型、
插件启用/禁用、右键菜单），以及三处**落盘与目录检查**：项目的
（`src/main/services/project-store.ts`）、项目文件的读取与新建
（`src/main/services/project-files.service.ts`，**写盘在这一层** —— 其中重命名、删除与
保存有测试，读取与新建还没有）、项目配置的（`src/main/services/project-config.service.ts`：
初始化、静默重建、更新配置）与插件启用状态的（`src/main/plugin-host/preference.ts`）——
它们依赖 electron 与 fs（重命名、删除与保存那三份只依赖 fs）。

**文件树与标签页本身也没有自动化测试**：树的展开 / 过滤 / 缩进辅助线 / 空目录不画箭头 /
右键菜单与名字对话框、标签页切换、Monaco model 的生命周期、保存的四条入口与关标签页时
那一问（连同它的关闭队列）全在渲染进程里，需要手动 `npm run dev` 验证（清单见
[项目文件与编辑器](Project-Files)）。删除确认框也在那份清单里 —— 它现在由主进程问出来，
界面只负责显示与转达。

## 与门禁的关系

`npm run check` = `typecheck` + `lint` + `test`，`npm run build` 与 CI 都走它（见
[开发与命令](Development)）。

排查提示：测试跑不起来时（`spawn EPERM`）是沙箱不允许 esbuild 起子进程，不是代码问题。
这种情况下可以用 `tsc` 把被测的纯逻辑单独编译成 CommonJS、再用 `node` 直接跑一遍断言 ——
它跑的是**真实模块**，只是绕开了 vitest 的配置打包那一步。`src/shared/project/` 下的
模块没有任何 electron / DOM 依赖，是专门为此留出的可测层。

---

[← 返回首页](Home)
