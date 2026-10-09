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

对应文件：

| 文件 | 内容 |
|---|---|
| `test/i18n-logic.test.ts` | locale 归一化、候选链、Monaco locale 映射、语言包合并与优先级 |
| `test/locale-loader.test.ts` | manifest `%key%` 解析、加载器对不可信输入的处理 |
| `test/locale-data.test.ts` | 仓库内本地化数据的一致性（key 集合穷举比对） |
| `test/logger.test.ts` | 日志门面的级别过滤、dispatch、字段归一化 |
| `test/helpers/plugin-fixture.ts` | 测试用插件夹具 |

## 未覆盖

**未覆盖**：窗口重建、原生菜单、确认框、Monaco NLS 实际生效、IPC 往返、日志落盘与
轮转、自定义标题栏的一切（拖拽、三个窗口按钮、设置下拉）、以及设置窗口（设置树、
草稿模型、插件启用/禁用、右键菜单）—— 这些集成面需要手动 `npm run dev` 验证。

## 与门禁的关系

`npm run check` = `typecheck` + `lint` + `test`，`npm run build` 与 CI 都走它（见
[开发与命令](Development)）。

排查提示：测试跑不起来时（`spawn EPERM`）是沙箱不允许 esbuild 起子进程，不是代码问题。

---

[← 返回首页](Home)
