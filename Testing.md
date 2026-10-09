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
- 项目**文件树**的纯逻辑：支持哪些文本格式、忽略哪些目录、路径是否落在项目内、条目排序、
  **新建时的名字校验与扩展名补全**
- 插件启用状态偏好的纯逻辑：坏文件降级、脏 id 与重复项的收敛、无变化时不产生新对象

对应文件：

| 文件 | 内容 |
|---|---|
| `test/i18n-logic.test.ts` | locale 归一化、候选链、Monaco locale 映射、语言包合并与优先级 |
| `test/locale-loader.test.ts` | manifest `%key%` 解析、加载器对不可信输入的处理 |
| `test/locale-data.test.ts` | 仓库内本地化数据的一致性（key 集合穷举比对） |
| `test/logger.test.ts` | 日志门面的级别过滤、dispatch、字段归一化 |
| `test/project-store.test.ts` | 项目列表的纯逻辑（`src/shared/project/`） |
| `test/project-files.test.ts` | 文件树的纯逻辑（`src/shared/project/files.ts`）：格式判定、忽略表、路径包含、排序、名字校验 |
| `test/project-tree.test.ts` | 文件树的**行表构建与可见性判定**（`src/shared/project/tree.ts`）：子项有没有进行表、只看某一支、缩进辅助线 |
| `test/plugin-preference.test.ts` | 插件启用状态偏好的纯逻辑（`src/shared/plugin-api/preference.ts`） |
| `test/helpers/plugin-fixture.ts` | 测试用插件夹具 |

## 未覆盖

**未覆盖**：窗口重建、原生菜单、确认框、Monaco NLS 实际生效、IPC 往返、日志落盘与
轮转、自定义标题栏的一切（拖拽、三个窗口按钮、设置下拉）、设置窗口（设置树、
草稿模型、插件启用/禁用、右键菜单），以及三处**落盘与目录检查**：项目的
（`src/main/services/project-store.ts`）、项目文件的读写与新建
（`src/main/services/project-files.service.ts`，**写盘在这一层**）与插件启用状态的
（`src/main/plugin-host/preference.ts`）—— 它们依赖 electron 与 fs。

**文件树与标签页本身也没有自动化测试**：树的展开 / 过滤 / 缩进辅助线 / 右键新建、
标签页切换、Monaco model 的生命周期全在渲染进程里，需要手动 `npm run dev` 验证
（清单见 [项目文件与编辑器](Project-Files)）。

## 与门禁的关系

`npm run check` = `typecheck` + `lint` + `test`，`npm run build` 与 CI 都走它（见
[开发与命令](Development)）。

排查提示：测试跑不起来时（`spawn EPERM`）是沙箱不允许 esbuild 起子进程，不是代码问题。
这种情况下可以用 `tsc` 把被测的纯逻辑单独编译成 CommonJS、再用 `node` 直接跑一遍断言 ——
它跑的是**真实模块**，只是绕开了 vitest 的配置打包那一步。`src/shared/project/` 下的
模块没有任何 electron / DOM 依赖，是专门为此留出的可测层。

---

[← 返回首页](Home)
