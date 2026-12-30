<p align="center">
  <img src="profile-header.png" alt="Tianyu Zhou · AI product engineering · Agents that build things, and the systems that check them." width="100%">
</p>

<p align="center"><a href="https://github.com/tianyurx">English</a> · <b>中文</b></p>

我是 James（Tianyu）Zhou，主要为同时使用多个 AI Agent 的开发者做开源工具。我目前专注于 **Agent Canvas Me**（在 AI 对话里下单固定价格的任务）和 **Agent Canvas**（在一张桌面画布上跟进同一项任务的分支、对话和共享文件）。

### ⭐ Agent Canvas Me (playrill) · 在 AI 对话里下单固定价格任务

<a href="https://github.com/tianyurx/agent-canvas-me"><img src="me-cover-en.jpg" alt="Agent Canvas Me：买家下单，钱先冻结；创作者在 AI 对话里交付；买家确认交付后扣款（或交付 48 小时后自动扣款）" width="100%"></a>

**[Agent Canvas Me](https://github.com/tianyurx/agent-canvas-me)** · 开源客户端 · Apache-2.0<br>
买家让 Claude、ChatGPT、Codex 或 Gemini 找固定价格的服务并准备订单，下单时只冻结卡上的款项，确认交付后扣款，如果没有回应，则在交付 48 小时后自动扣款。创作者在 Codex 或 Claude Code 里经营自己的 AI 小店：接单、回复、报价、交付，每次发送都要本人确认。

买家 MCP：`https://canvas.playrill.app/me/mcp` · [MCP 注册表](https://registry.modelcontextprotocol.io/v0/servers?search=agent-canvas-me) · [创作者插件](https://github.com/tianyurx/agent-canvas-me/tree/main/plugins/agent-canvas-me) · [演示](https://github.com/tianyurx/agent-canvas-me#演示) · [Agent Canvas Me：在 AI 助手里下单固定价格任务](https://agentcanvas.me/?utm_source=github&utm_campaign=profile) · [Me 与 Fiverr MCP、Upwork MCP、RentAHuman 对比](https://agentcanvas.me/answers/compare/)

<table>
<tr>
<td width="50%" valign="top">
<a href="https://canvas.playrill.app/zh.html?utm_source=github&amp;utm_campaign=profile#demo"><img src="agent-canvas.png" alt="Agent Canvas 演示画面，发布任务跨越三个分支，评审正在等待导出结果" width="100%"></a>

**[Agent Canvas](https://github.com/tianyurx/agent-canvas)** · 开源 · Apache-2.0<br>
在 Mac 上跟进 Conductor 里的任务，让 Codex 接手 Claude Code 的工作。[35 个 Harness 启动配置](https://github.com/tianyurx/agent-canvas/blob/main/docs/HARNESSES.zh-CN.md)中有 31 个使用 ACP，包括 Gemini CLI、Copilot CLI 和 Qwen Code。也能用 Ollama 运行本地模型。

[免安装试一次交接](https://canvas.playrill.app/zh.html?utm_source=github&utm_campaign=profile#demo) · [截图导览](https://canvas.playrill.app/zh.html?utm_source=github&utm_campaign=profile#handoff) · [下载抢先体验版](https://canvas.playrill.app/zh.html?utm_source=github&utm_campaign=profile#downloads)<br>
macOS · Windows · Ubuntu<br>
[8 篇教程](https://github.com/tianyurx/agent-canvas/blob/main/docs/tutorials/README.zh-CN.md) · [社区讨论](https://github.com/tianyurx/agent-canvas/discussions/7) · [X 图解](https://x.com/opswitness/status/2132248517976744011) · [Discord](https://discord.gg/HWZ74q8RAe)
</td>
<td width="50%" valign="top">
<a href="https://playrill.app/?utm_source=github&utm_medium=profile&utm_campaign=readme"><img src="playrill-cover.jpg" alt="Playrill" width="100%"></a>

**[Playrill](https://playrill.app/?utm_source=github&utm_medium=profile&utm_campaign=readme)** · 即点即玩的小游戏<br>
原创小游戏、测评和互动故事。在浏览器里滑到喜欢的内容，点一下就能玩。我用这些作品检验 AI 能否缩短开发时间、降低成本，同时保留游戏的乐趣。

[在线体验](https://playrill.app/?utm_source=github&utm_medium=profile&utm_campaign=readme) · 无需安装 · 产品代码私有
</td>
</tr>
</table>

### 更多

| 项目 | 做什么 | 现在能做什么 |
|---|---|---|
| **[GoalKernel](https://github.com/tianyurx/goalkernel)** | 为 Playrill 开发游戏的智能体系统。按目标和预算分工、选模型，用未见过的任务检验每一代改进。 | Apache-2.0 开源。运行 `npm run demo` 可离线体验，无需密钥。[开发集初步结果及限制](https://github.com/tianyurx/goalkernel#results-so-far-preliminary) |
| **OpsWitness** | 我创建并维护的 AI 工作台，串联目标、审批、执行记录和验收证据。 | [观看演示](https://github.com/user-attachments/assets/c25a7297-7f43-49b3-a64b-29fb56cd83fa) · [源码与验证](https://github.com/opswitness/opswitness/tree/main/examples/showcase) · [封闭测试版](https://github.com/opswitness/opswitness/releases/tag/v0.1.0-alpha.1) 仅限 Apple 芯片 Mac（macOS 14+），未公证。 |
| **小满 Xiaoman** | 用 SwiftUI 和 FastAPI 开发的个人助理，支持对话交办、主动简报和设备操作确认。 | [75 秒演示](https://github.com/user-attachments/assets/76f77e46-9212-4272-99f8-a0d4b851fbde) · [演示说明](https://github.com/tianyurx/tianyurx/blob/main/DEMO-NOTES.md#xiaoman)。使用模拟器和演示数据，源码私有，尚未开放安装。 |
| **[Telegram Intelligence](https://github.com/tianyurx/telegram-intel-pipeline)** | 多源采集、带来源的分析、分主题简报 | [30 秒运行](https://github.com/tianyurx/telegram-intel-pipeline#30-秒运行)：零凭据合成数据回放，11 项测试；[示例简报](https://github.com/tianyurx/telegram-intel-pipeline/blob/main/digest.md)。生产集成私有 |
| **[Supertrend：市场上涨还是择时？](https://github.com/tianyurx/supertrend-attribution)** | 量化研究工程：公开数据、风险对照、成本与样本外结果 | 10 项测试，可复现 |
| **[Passdown](https://github.com/tianyurx/passdown)** | AI 之间的交班记录：一个 MCP 服务，把项目进度和决定存在你自己的私有 GitHub 仓库，换一个 AI 也能接着做。 | MIT 开源。[按说明接上](https://github.com/tianyurx/passdown#readme) Claude Code 和 Codex，需要 git 和 Python 3.9 以上。 |

<sub>OpsWitness 和小满的视频均为界面截图导览，配有中文解说。使用 AI 辅助开发，并通过规格、代码审阅、测试和人工验证确认行为。</sub>
