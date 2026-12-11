<p align="center">
  <img src="profile-header.png" alt="Tianyu Zhou · AI product engineering · Agents that build things, and the systems that check them." width="100%">
</p>

<p align="center"><a href="https://github.com/tianyurx">English</a> · <b>中文</b></p>

我做两类东西：**会自己干活的 AI 系统**，以及**证明它真的干好了的验证流程**。下面每个项目都写明了现在能看、能跑到什么程度。

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/tianyurx/goalkernel"><img src="goalkernel-cover.jpg" alt="GoalKernel" width="100%"></a>

**[GoalKernel](https://github.com/tianyurx/goalkernel)** · 开源 · Apache-2.0<br>
让 AI 改进造东西的 AI。你只定目标、预算和规则；智能体自己分工、选模型、设计下一代系统，每一代都要在没见过的封存任务上独立评测，更好才晋级。

**可跑：** `npm run demo` 零凭据离线演示，CI 每次提交都跑。开发集初步结果：合格游戏 0 → 7/8，平均质量 34 → 98（[数据与说明](https://github.com/tianyurx/goalkernel#results-so-far-preliminary)）。
</td>
<td width="50%" valign="top">
<a href="https://playrill.app/?utm_source=github&utm_medium=profile&utm_campaign=readme"><img src="playrill-cover.jpg" alt="Playrill" width="100%"></a>

**[Playrill](https://playrill.app/?utm_source=github&utm_medium=profile&utm_campaign=readme)** · 即点即玩的小游戏<br>
原创小游戏、测评和故事，刷一下就玩一局，浏览器里打开就能玩。GoalKernel 的第一个落地领域：用 AI 更快、更便宜地做出好玩的游戏。

**可玩：** [playrill.app](https://playrill.app/?utm_source=github&utm_medium=profile&utm_campaign=readme) 网页版直接打开；产品代码私有。
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/user-attachments/assets/c25a7297-7f43-49b3-a64b-29fb56cd83fa"><img src="opswitness-cover.jpg" alt="OpsWitness" width="100%"></a>

**OpsWitness** · AI 工作台 · Creator & maintainer<br>
从目标、审批到执行与证据；负责产品、系统架构、运行时集成和验证。

[▶ 30 秒 Demo](https://github.com/user-attachments/assets/c25a7297-7f43-49b3-a64b-29fb56cd83fa) · [测试版 Release](https://github.com/opswitness/opswitness/releases/tag/v0.1.0-alpha.1) · [源码与验证](https://github.com/opswitness/opswitness/tree/main/examples/showcase)

**可试：** macOS 14+ / Apple Silicon 的 alpha.1 封闭测试构建，未公证；开发界面与下载版能力分开说明。
</td>
<td width="50%" valign="top">
<a href="https://github.com/user-attachments/assets/76f77e46-9212-4272-99f8-a0d4b851fbde"><img src="xiaoman-cover.jpg" alt="小满" width="100%"></a>

**小满** · SwiftUI 个人助理 · Creator & developer<br>
对话交办、主动简报、用户确认；SwiftUI + Python / FastAPI。

[▶ 75 秒 Demo](https://github.com/user-attachments/assets/76f77e46-9212-4272-99f8-a0d4b851fbde) · [演示范围与说明](https://github.com/tianyurx/tianyurx/blob/main/DEMO-NOTES.md#xiaoman)

**可看：** 假数据模拟器截图导览；开发 MVP，源码私有，尚无公开安装包。真机与真实账户验收仍在推进。
</td>
</tr>
</table>

### 更多

| 项目 | 做什么 | 现在能做什么 |
|---|---|---|
| **[Telegram Intelligence](https://github.com/tianyurx/telegram-intel-pipeline)** | 多源采集、带来源的分析、分主题简报 | [30 秒运行](https://github.com/tianyurx/telegram-intel-pipeline#30-秒运行)：零凭据合成数据回放，11 项测试；[示例简报](https://github.com/tianyurx/telegram-intel-pipeline/blob/main/digest.md)。生产集成私有 |
| **[Supertrend：市场上涨还是择时？](https://github.com/tianyurx/supertrend-attribution)** | 量化研究工程：公开数据、风险对照、成本与样本外结果 | 10 项测试，可复现 |

<sub>两段 Demo 均为界面截图导览。使用 AI 辅助开发，并通过规格、代码审阅、测试和人工验证确认行为。</sub>
