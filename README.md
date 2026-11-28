# @mist-rill/dsh-remote-dshgo

> **dsh-remote 的 dsh-Go 适配分支** —— 在 flymysql 的 [dsh-remote](https://github.com/flymysql/dsh-remote)（MIT）基础上，额外提供了 **dsh-Go App 原生界面**：手机端 4 个面板（SSH 远程 / 主机 / 当前主机 / 远程目录）+ 输入框状态条，可在 App 里添加主机、测试连接、浏览远程目录。Web 半侧与上游完全一致，未作改动。改动声明见 [DSHGO.md](./DSHGO.md)。

## 安装

```bash
# 已发布到 npm（推荐）
dsh plugin --profile web add @mist-rill/dsh-remote-dshgo

# 或从 GitHub Release 直装
dsh plugin --profile web add https://github.com/mist-rill/dsh-remote-dshgo/releases/download/v1.5.0-dshgo.1/dsh-remote-1.5.0-dshgo.1.tgz
```

安装或升级后，重启 DSH 引擎并刷新页面 / 重启 App。

## dsh-Go App 里长什么样

| 面板 | 位置 | 作用 |
| --- | --- | --- |
| SSH 远程 | 新会话页签 / 功能面板 / 状态条 | 当前连接状态、连接 / 断开、测试连接 |
| 主机 | 功能面板 | 主机列表，添加 / 删除 / 设为当前 |
| 当前主机 | 功能面板 | 编辑端口、用户名、私钥路径、SSH 配置开关 |
| 远程目录 | 功能面板 | 连接后浏览远端文件树 |

> 注意：dsh-Go 协议禁止插件收集密码（"No password mode"），原生面板没有密码框。
> 密码请在 Web 端 dsh-remote 面板里保存（或用私钥 / `~/.ssh/config`）。

## Web 端功能（与上游一致）

在 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 中，把 SSH 主机变成日常开发工作区：管理多主机项目，浏览和编辑远程文件、递归搜索文件与内容、使用终端、查看 Git 差异、建立本地/反向端口隧道；让 Agent 在所属远程工作区中读写文件、执行命令、构建和测试。多个工作区可独立并行。

Web 端配置入口：**设置 → 远程工作区**，可直接保存主机凭据（密码在这里填）；写在 `~/.ssh/config` 里的 Host 也会自动出现在主机列表。

完整工具与配置参考见上游文档：[flymysql/dsh-remote](https://github.com/flymysql/dsh-remote#readme)。

## 与上游的差异（MIT 二改声明）

- 新增 `lib/native.js`、`lib/native-views.js`、`DSHGO.md`；
- `lib/main.js` 增加 `native` 配置项与原生层懒加载；
- `package.json` 增加顶层 `dshGo` 清单与 `engines.dsh`；
- 其余与上游 1.5.0 一致。上游版权与 LICENSE 完整保留，感谢 [@flymysql](https://github.com/flymysql)。

[MIT](./LICENSE) © flymysql（上游）· mist-rill（dsh-Go 适配）
