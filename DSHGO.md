# @mist-rill/dsh-remote-dshgo — dshGo 原生半侧

这个包在原版 [dsh-remote](https://github.com/flymysql/dsh-remote) 1.5.0 基础上，**额外**加了一层供
DSH Go（dsh-Go 安卓 App）使用的原生界面：4 个面板、1 条状态条，以及 21 个 `rw_*` 工具的原生工具卡。
原来的 Web 半侧（设置页、IDE 布局、Agent 工具）一行未动：不装 dsh-go 桥接的主机上，这段代码根本不注册。

上游协议：MIT。改动与新增文件见文末「改动声明」。

## 你会得到什么

装好之后，在 **DSH Go 的手机本机引擎**上打开任意会话，多出四个面板和一条输入框上方的状态条：

| 面板 | 作用 |
| --- | --- |
| **SSH 远程**（`remote`） | 当前主机通不通、延迟多少、远程目录是什么；连接 / 测试 / 刷新三个按钮 |
| **主机**（`machines`） | 已保存主机列表 + 新增主机表单 |
| **当前主机**（`machine`） | 选中主机的详情、设为当前、删除、编辑表单 |
| **远程目录**（`browse`） | 走 SFTP 浏览远端目录，把当前目录绑定成工作区镜像 |

状态条（`remote-status`）常驻输入框上方，显示「主机名 · 在线/离线」。

会话里每调用一次 `rw_*` 工具，工具行会展开成一张原生卡片——见下面「工具卡」。

## 安装

```bash
# 手机本机引擎里（App → 引擎 → 终端）
dsh plugin --profile web add @mist-rill/dsh-remote-dshgo
```

装完不用重启引擎就能看到面板（改的是 `package.json` 的 `dshGo` 清单，桥接按 mtime 自动重读）。
**但如果这次一并更新了 `lib/`，必须重启引擎**（App「引擎」页 → 重启），否则跑的还是旧代码。

网页版照旧：

```bash
dsh plugin --profile web add @mist-rill/dsh-remote-dshgo
```

同一个包两边都能用——`dshGo` 清单和 `ctx.dshGo` 只对 App 生效，浏览器里完全看不到。

## 为什么没有密码输入框

不是漏了，是**协议不允许**：

- dsh-Go 的视图组件里**没有密码框**，schema 明写 "No password mode"，也不接受
  `password` / `obscureText` / 密码键盘类型；
- 官方文档要求插件「请勿让用户在插件里输入系统凭据」。

所以面板只**显示**凭据状态（`passwordSet` → 「已存凭据」），不收集。密码/私钥口令在
**网页版 设置 → 远程工作区**里存一次，之后手机端的连接、测试、列目录都会自动复用——宿主侧的
`resolveProbeCredentials`（`lib/registry.js:145`）本来就把「表单空值」合并成「已存密钥」，
这也是网页版编辑主机时不重复输密码的同一套逻辑。

私钥路径、端口、用户名、分组这些**非机密**字段可以在手机上直接改。

## 四个面板能做什么

- **连接**：`ctx.dshRemote.connect({ machineId })`，走的是网页版同一个连接池。
- **测试**：`probeMachine`，优先探测选中主机（用已存凭据），没有选中就探测表单里填的
  host/port/user。成功会回写 `lastConnectedAt` / `latencyMs`。
- **设为当前 / 删除**：`setCurrent` / `removeMachine`。
- **远程目录**：`listDir` 列目录、点目录进入、上一级、`pickRemoteWorkspace` 绑定为工作区镜像。
- **自动刷新**：宿主侧的机器增删、连接状态变化通过 `hostApi.subscribe` 推过来，面板不用轮询。

慢操作（连接、测试、SFTP 列目录）都走协议的**延后结果**（`pending` + `result`），因为
handler 必须在 3 秒内返回；这类操作按钮上会显示「连接中 / 测试中 / 读取中」。

## 兼容性

面板视图会**按 App 能力降级**：

- App 支持 `form` + `textField` → 完整表单（`v: 2` 视图树）；
- 老版本 App 没这两个组件 → 降级成 `v: 1` 视图，表单位置换成一句提示
  「请在网页版设置里增删主机」，列表和切换照常可用。

没有条件渲染这回事（协议里没有 `visible`），所以「有时才出现」的内容一律做成
列表（空数组 → 「暂无数据」）或绑定字符串（取不到 → 「—」）。

## 关掉它

```yaml
# dsh 配置里
dsh-remote:
  native: false
```

或者在有 `ctx.dshGo` 的宿主上根本不会触发——`installNative` 自己用
`ctx.inject(['dshGo'])` 判断，没有桥接时回调根本不跑，失败只 warn，不影响插件启动。

## 工具卡

21 个 `rw_*` 工具都带一张原生卡片，写在工具结果的 `meta["dsh-go/view"]` 里。App 打开旧对话
时也照画，所以卡片只用最稳的 v1 组件（`stack` `row` `text` `metric` `table` `keyValue`
`callout` `list` `steps` `actions`），不用 `codeBlock` / `badge` / `code` 这些 v2 组件——
工具卡没有 `caps`，也没有 v2，用了会被判 fatal、整张卡被丢掉。

| 工具 | 卡片形状 |
| --- | --- |
| `rw_exec` | 退出码 + 耗时 + 主机 + cwd 的 metric 行，输出取尾部 |
| `rw_list_dir` | 目录表（名字 / 大小 / 修改时间） |
| `rw_read_file` | 路径 + 字节数 + 行数 + 正文片段 |
| `rw_search` | 命中数 + 文件分组列表 |
| `rw_machines` | 主机列表，空表给一句引导 |
| `rw_connect` / `rw_pick_workspace` | 连接结果 + 下一步提示 |
| `rw_sync` / `rw_push` | 同步方向、文件数、耗时 |
| `rw_write_file` / `rw_edit` / `rw_append` | 增删行数 + diff 摘要 |
| 其余 | 通用 ok / keyValue |

**降级是硬约束**：DSH 的 pipeline 在 `presentationMeta` 抛错时会让**整个工具调用失败**
（`@deepseek-ai/dsh-tools/lib/pipeline.js:721` 的 `projectionError`）。所以每张卡都经
`toolCard()` 包一层，builder 抛错 / 返回 null / 超过 8 KiB 一律降级成 `{}`，App 画通用工具行，
功能不受影响。`scripts/check-wiring.mjs` 用真实 `defineTool` 验过这四条降级路径。

## 改动声明

本包是 [flymysql/dsh-remote](https://github.com/flymysql/dsh-remote)（MIT，Copyright © flymysql）的
修改版本，按 MIT 要求保留原 `LICENSE` 与版权声明，改动如下：

**新增文件**

- `lib/native.js`（`installNative(ctx, hostApi, options)`）—— 原生半侧：状态、模型、动作、面板注册。
- `lib/native-views.js`（`definePanelViews()`）—— 四个面板的纯数据视图树，含降级逻辑。
- `lib/tool-card.js`（`toolCard` / `VIEW_KEY` / `CARD_MAX_BYTES` / `toLosslessJson`）——
  工具卡的包装层：零依赖，等价于 `@dsh-go/plugin-kit` 的 `toolCard`，但不引入运行时依赖。
- `lib/native-cards.js`（`execCard` / `listDirCard` / …）—— 21 个 `rw_*` 工具的卡片 builder。
- `DSHGO.md`（本文件）。

**修改文件**

- `package.json`
  - 新增顶层 `dshGo` 清单（4 个面板 + 1 个状态条）；
  - 新增顶层 `engines`（`node` + `dsh`，与 `dsh.engines.dsh` 一致，让安装器能校验版本）；
  - `version` 改为 `1.5.0-dshgo.1` 以区分本分支；
  - `files` 增加 `DSHGO.md`。
- `lib/main.js`
  - `Config` 增加 `native: z.boolean().default(true)`；
  - 顶部 `import { installNative } from './native.js'`，`apply()` 末尾、TUI 层之后同步调用。
    **不是懒加载**：面板必须在 `apply()` 返回前注册完，否则 App 首次
    `GET /dsh-go/v1/contributions` 看到四个面板 `ready: false`，会一直灰着。
    TUI 层（`lib/tui/index.js`）仍是懒加载——那是唯一的子目录，部分部署时会缺；
    `native.js` 只依赖同为 `lib/*.js` 的 `native-views.js`，没有这个理由；
  - `ctx.systemPrompt.section()` 改成先 `ctx.get('systemPrompt')` 探测再调：最小测试宿主
    （`check --load`）只提供 `tools/sessions/commands` + `dshGo`，缺了这个服务时跳过提示词层，
    工具照常注册；
  - 21 个工具的 `output` 全部挂 `presentationMeta`。
- `lib/file-changes.js` —— `changeOutput` 增加 `presentationMeta`，与既有的 `change` 键共存。

没有改动任何 SSH、SFTP、连接池、客户端 Web 代码；`cordis.patch.yml`、`lib/boot.js`、
`lib/index.js` 的导出清单也未变。
