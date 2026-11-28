# dsh-remote — dshGo 原生半侧（本分支新增）

这个包在原版 [dsh-remote](https://github.com/flymysql/dsh-remote) 1.5.0 基础上，**额外**加了一层供
DSH Go（dsh-Go 安卓 App）使用的原生界面。原来的 Web 半侧（设置页、IDE 布局、Agent 工具）一行未动：
不装 dsh-go 桥接的主机上，这段代码根本不注册。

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

## 安装

```bash
# 手机本机引擎里（App → 引擎 → 终端）
dsh plugin --profile web add /root/.dsh/dsh-go/plugins/dsh-remote
```

装完不用重启引擎就能看到面板（改的是 `package.json` 的 `dshGo` 清单，桥接按 mtime 自动重读）。
**但如果这次一并更新了 `lib/`，必须重启引擎**（App「引擎」页 → 重启），否则跑的还是旧代码。

网页版照旧：

```bash
dsh plugin --profile web add dsh-remote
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

或者在有 `ctx.dshGo` 的宿主上根本不会触发——它就是懒加载的一段，失败只 warn，不影响插件启动。

## 改动声明

本包是 [flymysql/dsh-remote](https://github.com/flymysql/dsh-remote)（MIT，Copyright © flymysql）的
修改版本，按 MIT 要求保留原 `LICENSE` 与版权声明，改动如下：

**新增文件**

- `lib/native.js`（`installNative(ctx, hostApi, options)`）—— 原生半侧：状态、模型、动作、面板注册。
- `lib/native-views.js`（`definePanelViews()`）—— 四个面板的纯数据视图树，含降级逻辑。
- `DSHGO.md`（本文件）。

**修改文件**

- `package.json`
  - 新增顶层 `dshGo` 清单（4 个面板 + 1 个状态条）；
  - 新增顶层 `engines`（`node` + `dsh`，与 `dsh.engines.dsh` 一致，让安装器能校验版本）；
  - `version` 改为 `1.5.0-dshgo.1` 以区分本分支；
  - `files` 增加 `DSHGO.md`。
- `lib/main.js`
  - `Config` 增加 `native: z.boolean().default(true)`；
  - `apply()` 末尾、TUI 层之后，增加与 TUI 同构的懒加载块：`config.native !== false && hostApi`
    时 `import('./native.js')` 并调 `installNative`，异常只 warn。

没有改动任何 SSH、SFTP、连接池、Agent 工具、客户端 Web 代码；`cordis.patch.yml`、`lib/boot.js`、
`lib/index.js` 的导出清单也未变。
