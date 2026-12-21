# LetsCoding

**在 Mac 上按项目管理 Claude Code 会话，接着上次的进度写代码。**

LetsCoding 把本机的会话、项目指令和记忆放进同一个桌面窗口。你可以在不同仓库之间切换，通过 LiteLLM 为每个新会话选择模型，也可以把反复要做的检查设成定时任务。

[从源码启动](#从源码启动) · [开发与验证](#开发与验证) · [MIT 许可](LICENSE)

## 用一个项目试试

假设你刚接手一个仓库，想弄清楚一次请求从哪里进来、经过哪些模块、最后写到哪里。

| 在哪里操作 | 可以这样用 |
| --- | --- |
| **Code** | 选择仓库目录，新建会话，输入「从登录入口开始，列出请求经过的文件和函数，先不要改代码」。下次从同一目录的会话列表继续追问。 |
| **Design** | 粘贴上一步的流程说明，请它生成单页 HTML，边看预览边调整布局。 |
| **TaskWork** | 设置每周一只读检查最近一周的提交，按模块列出变化。报告保留在任务会话里，可以继续追问。 |
| **记忆库** | 查看项目已有的约定。整理建议先进入收件箱，由你决定哪些值得留下。 |

## 从源码启动

准备一台 **Apple Silicon Mac**、Node.js 24 和 npm。要使用模型，还需要一个可访问的 LiteLLM 网关及其 API Key。首次安装需要从 GitHub 下载 Electron 和 SQLite 原生模块。

```bash
git clone https://github.com/wangjibin555/Open-LetsCoding-V1.git
cd Open-LetsCoding-V1
npm ci --ignore-scripts
npm rebuild electron
npm run dev
```

1. 打开 **模型与连接**，填写网关的 **Base URL** 和 **API Key**，点击 **保存并测试**。
2. 看到「连接成功」和模型数量后，选择默认模型。
3. 点击 **新建会话**，选择工作目录、模型和权限模式，发送第一条消息。

> **数据边界**　应用会读取本机 `~/.claude` 下的会话与记忆。发给模型的消息和相关代码上下文会经过你配置的网关。处理私有项目时，请先确认网关及上游模型的使用范围。

## 开发与验证

桌面端基于 Electron、React 和 TypeScript。可从 [主进程](src/main)、[界面组件](src/renderer/src) 和 [网关接入](src/main/engine/gateway.ts) 开始阅读。

| 命令 | 用途 |
| --- | --- |
| `npm run typecheck` | 检查主进程和渲染进程的 TypeScript 类型 |
| `npm test` | 运行 Vitest 单元测试 |
| `npm run verify` | 运行仓库检查，查看通过、失败和跳过的项目 |
| `npm run dist:mac` | 构建未签名的 macOS arm64 应用和 ZIP 包 |

<details>
<summary>真实网关测试与原生模块说明</summary>

`npm run verify` 仅在同时设置 `LETSCODING_GATEWAY_HOST` 和 `LETSCODING_GATEWAY_KEY` 时运行真实网关测试。该测试会发送模型请求，可能产生费用。未配置时会显示跳过。公开仓库不包含维护者本地的检查清单，对应检查也会显示跳过。

Node.js 和 Electron 需要不同版本的 `better-sqlite3` 原生模块。[启动脚本](scripts/use-abi.mjs) 按运行环境和 ABI 缓存预编译文件，测试单独读取 Node.js 副本。若首次启动卡在下载阶段，请检查 GitHub Releases 的网络连接。

</details>

## 许可

项目源码采用 [MIT 许可证](LICENSE)。第三方依赖各自适用其许可条款。
