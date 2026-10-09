# 日志

宿主自己的一套日志系统。不是「在代码里写 `console.log`」—— 那套做法在打包版上等于没有
日志：终端一关、用户双击启动，输出就什么都不剩。

## 三层结构

```
业务代码  ->  @shared/logger（门面：级别判断 + 消息形状）
                    |
                    +-- 主进程  -> src/main/logger  -> electron-log -> 文件 + 终端
                    +-- 预加载  -> IPC（host:log）  -> 主进程的同一份文件
                    +-- 渲染进程-> IPC（host:log）  -> 主进程的同一份文件
```

**门面与实现分开**是刻意的：日志实现是会被换掉的东西（electron-log / pino / 自研都
发生过），而几万行业务代码里的 `logger.warn(...)` 不该跟着换。`src/shared/logger` 只做
两件事 —— 判断级别、把消息整理成固定形状 —— 往哪儿写由注入的 sink 决定。

## 用法

主进程：

```ts
import { loggerFor } from '../logger'

const logger = loggerFor('plugin-host')
logger.warn('View has an invalid location, falling back', { viewId, location, fallback })
```

渲染进程：

```ts
import { loggerFor } from '@renderer/logger'

const logger = loggerFor('settings')
logger.error('Failed to save the preference', { error: err })
```

两条约定：

1. **文案用英文**。终端、CI、日志文件的消费者都可能不是中文环境（见 AGENTS.md）。
   要给用户看的中文提示走词条表（`t()`），不要从日志里捞。
2. **结构化字段放第二个参数**，不要拼进字符串。`{ viewId, count }` 可以检索、可以
   统计，`"... for view x, count 3"` 只能靠眼睛看。
3. **debug 留给「排查时才需要」的东西**。它是默认关闭的，写进去的每一条都要经得起
   「把阈值调到 debug 时不会被刷屏」这一问 —— 逐键、逐帧、逐条目的日志归 debug。

四个级别：`error` / `warn` / `info` / `debug`。

## 级别与开关

| 级别 | 用途 |
|---|---|
| `error` | 功能已经坏了：文件读不出来、语言包拒绝加载、进程消失 |
| `warn` | 还能跑，但输入不合法：location 不认识、占位符解析不出来 |
| `info` | 生命周期与状态变化：插件启用、locale 定下来、启动完成 |
| `debug` | 排查时才需要：逐键的编辑器变化、逐条消息的供给关系 |

```bash
NIDE_LOG_LEVEL=debug npm run dev     # 打开 debug
NIDE_LOG_LEVEL=error npm run dev     # 只看错误
```

级别由**主进程解析一次**，再通过建窗参数（`--nide-log-level=`）喂给渲染进程，两端
结论永远一致 —— 各解析一遍环境变量迟早会出现「文件里有 debug、控制台里没有」。

## 日志文件

| 项 | 值 |
|---|---|
| 路径 | `%APPDATA%/NIDE/logs/main.log`（Windows）、`~/Library/Logs/NIDE/main.log`（macOS）、`~/.config/NIDE/logs/main.log`（Linux） |
| 位置来源 | `app.getPath('userData')/logs/` |
| 轮转 | 超过 2 MB 时改名为 `main.old.log`，当前文件重写 |
| 写入 | 同步写入。崩溃前最后几条日志恰恰最值钱，异步缓冲会把它们丢掉 |

**三个进程写同一份文件**，靠行首标记区分：

```
[2026-01-02 03:04:05.123] [info]  [main] [plugin-host] Plugin host initialization completed
[2026-01-02 03:04:05.456] [warn]  [renderer] [renderer] Some messages are not translated ...
```

行格式：`[时间] [级别] [main|renderer] [scope] 文本 {"字段":"值"}`。放同一个文件是为了让
「渲染进程报错时主进程在做什么」不用对齐两条时间轴。

**一条日志一行**是硬约束：字段由我们自己序列化成一行 JSON，堆栈里的换行会被压成
` | `。交给 electron-log 渲染对象时它用的是 `util.inspect` 的多行格式，一条记录会被
劈成好几行 —— 后面那些行既没有时间戳也没有级别，按行解析与 grep 全断在那里。
（这一条有回归测试盯着，见 [测试](Testing)。）

终端（stderr/stdout）只显示**主进程**的日志：渲染进程的日志经 IPC 汇总后会走主进程的
全部出口，不滤掉的话它就等于把 DevTools 里的内容再刷一遍。文件里两者都在。

## 兜底与边界

已经接上的兜底：

| 场景 | 处理 |
|---|---|
| 主进程未捕获异常 / 未处理 rejection | `log.errorHandler.startCatching({ showDialog: false })`：落盘，但不弹窗打断用户 |
| 渲染进程崩溃 / 子进程消失 | `render-process-gone`、`child-process-gone` 记下 reason 与 exitCode |
| 渲染进程未捕获错误 / 未处理 rejection | `window` 上的 `error` / `unhandledrejection` 监听（**不**调 `preventDefault`，DevTools 的红色堆栈比什么都值钱） |
| 渲染进程的 `console.*` | 启动时接管，转发进同一份文件，同时保留原始输出 |
| 跨 IPC 的字段 | `normalizeFields` 把 Error/Map/Set/Date/循环引用归一化成可结构化克隆的形状 —— 否则日志转发本身会变成崩溃点 |

刻意**不做**的事：

- **不回灌渲染进程**。主进程日志不再显示在 DevTools 里（`log.transports.ipc.level = false`）：
  这条通道的方向是反的，终端和文件已经够了。
- **不记录载荷内容**。`host:event-emit` 只记频道名与参数个数，`host:editor-change` 只记
  文件路径与字符数 —— 载荷里可能是用户的文档正文。
- **不给渲染进程通道名**。`hostAPI.log` 只暴露四个级别方法，不暴露 IPC 通道：拿到通道名
  就能往任意 channel 发任意载荷。

## 相关文件

| 路径 | 职责 |
|---|---|
| `src/shared/logger/index.ts` | 门面：级别、消息形状、字段归一化与单行序列化 |
| `src/main/logger/index.ts` | electron-log 配置、文件与终端出口、崩溃钩子 |
| `src/main/logger/format.ts` | 门面消息 -> electron-log 消息（前缀、进程标记、字段） |
| `src/preload/index.ts` | 日志出口（`hostAPI.log`）与 `window.__electronLog` |
| `src/renderer/src/logger/index.ts` | 渲染进程出口、`console` 接管、window 错误监听 |

---

[← 返回首页](Home)
