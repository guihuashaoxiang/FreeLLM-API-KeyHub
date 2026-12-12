# AI Agent 客户端汇总名单

> 📅 最后更新：2026-12-12
> 📂 所属项目：FreeLLM-API-KeyHub
> 📝 定位：国内外主流 **AI Agent 客户端（AI 智能体客户端）** 与 **AI 编程/多模型客户端** 全量收集名单（不区分是否免费），供开发者与用户选型及搭配本仓库 API 额度使用。
> ⭐ **官方免费额度精选推荐**：带有官方免费额度、注册/签到福利与免费模型的客户端梯队排名，请见 👉 **[AI_Agent客户端免费推荐.md](AI_Agent客户端免费推荐.md)**。

---

> 💡 **BYOK 说明**：
> - **BYOK（Bring Your Own Key）** 指客户端是否原生支持自备 API Key 与自定义端点（Base URL），以直接接入本仓库整理的官方或第三方兼容接口。
> - 表中状态含义：`✅` 原生完整支持 / `⚠️` 部分支持或需特定配置 / `❌` 默认绑定官方账号或订阅体系。
> - **进阶接入提示**：表中标注仅反映官方原生支持情况；实际上，不少默认受限或绑定官方服务的客户端，亦可通过**自定义 Base URL、环境变量覆写、兼容协议（OpenAI / Anthropic）适配或本地网关中转代理**等进阶方式实现第三方模型接入（具体可用性及合规条款以各客户端实际版本为准）。

---

## 一、AI 编程智能体（AI Coding Agents）

### 1.1 独立 AI 原生 IDE（AI-Native IDE）

| 客户端名称 | 所属厂商 / 社区 | 访问地址 | 支持 BYOK | 形态与核心特点 |
| --- | --- | --- | --- | --- |
| **Cursor** | Anysphere | [https://www.cursor.com/](https://www.cursor.com/) | ⚠️ | AI 原生 IDE 标杆，支持多模型切换、Tab 预测补全、Composer / Agent 多文件自主重构与 Background Agents。 |
| **Windsurf** | Codeium | [https://windsurf.com/](https://windsurf.com/) | ⚠️ | 主打 Flow（心流）与 Cascade 主动式 Agent 架构，支持多文件联动编辑、终端命令执行与实时预览。 |
| **Antigravity** | Google | [https://antigravity.google/](https://antigravity.google/) | ❌ | Google 推出的 Agent-First 开发平台与 IDE，深度集成 Gemini 系列及多模型，支持并行多 Agent、内置浏览器测试与云端代理。 |
| **Trae** | 字节跳动 | [https://www.trae.ai/](https://www.trae.ai/) / [https://www.trae.com.cn/](https://www.trae.com.cn/) | ⚠️ | 字节跳动 AI 原生 IDE（分国际版 INT 与国内版），主打 Agent 模式与 **SOLO 模式**，支持从需求构思到代码部署全链路交付。 |
| **Qoder（原通义灵码升级）** | 阿里云 / Qoder | [https://qoder.com/](https://qoder.com/) | ⚠️ | 新一代 Agentic 编程平台（含独立 IDE、JetBrains 插件与 CLI），具备 Repo Wiki 代码库理解、Quest 任务看板及 `/plan` 规划能力；国内版整合通义灵码体系。 |
| **Kiro** | AWS (Amazon) | [https://kiro.dev/](https://kiro.dev/) | ❌ | AWS 推出的 **Spec-Driven（规范驱动）** AI 原生 IDE，强调先生成需求/设计规范（Specs）再执行编码，配合 Agent Hooks 自动触发测试与文档更新。 |
| **CodeBuddy IDE** | 腾讯云 | [https://copilot.tencent.com/](https://copilot.tencent.com/) | ⚠️ | 腾讯云全流程 AI 一体化开发工具家族（涵盖独立 IDE、IDE 插件与 CLI），主打全栈开发与国内云端协同。 |
| **华为云码道（CodeArts Agent）** | 华为云 | [https://www.huaweicloud.com/product/codearts.html](https://www.huaweicloud.com/product/codearts.html) | ⚠️ | 华为云 AI 原生开发工作台与代码智能体（含独立桌面端 IDE、VS Code/JetBrains 插件与 CLI），支持探索/规范双模式、AgentTeam 多智能体协作及鸿蒙开发智能体。 |
| **Zed** | Zed Industries | [https://zed.dev/](https://zed.dev/) | ✅ | 基于 Rust 编写的高性能开源编辑器，内置 Agentic Editing 面板，原生支持 MCP、BYOK 自定义 API 及本地模型。 |
| **Void** | 开源社区 | [https://voideditor.com/](https://voideditor.com/) | ✅ | 开源的 Cursor 替代品（基于 VS Code），强调隐私与完全开放的模型接入，支持任意 OpenAI/Anthropic 兼容 API 与本地模型。 |
| **PearAI** | PearAI（开源） | [https://trypear.ai/](https://trypear.ai/) | ✅ | 开源 AI 代码编辑器，聚合 Continue、Aider、Supermaven 等生态能力并提供统一交互界面。 |

### 1.2 终端 / 桌面编码智能体（CLI & Desktop Coding Agents）

| 客户端名称 | 所属厂商 / 社区 | 访问地址 | 支持 BYOK | 形态与核心特点 |
| --- | --- | --- | --- | --- |
| **ChatGPT（整合 Codex）** | OpenAI | [https://chatgpt.com/](https://chatgpt.com/) / [https://openai.com/codex/](https://openai.com/codex/) | ⚠️ | OpenAI 旗舰桌面客户端已将原独立 **Codex** 整合进统一界面（含 Chat / Work / Codex 三模式），同时保留 Codex CLI 与 IDE 插件；支持多 Agent 并行、Git Worktree 隔离与 Codex Cloud 云端任务。 |
| **Claude Code** | Anthropic | [https://claude.com/product/claude-code](https://claude.com/product/claude-code) | ⚠️ | 终端原生编码 Agent 标杆，支持深度代码库理解、多文件重构、Sub-agents、MCP 及 Git 工作流；现已同步内置于 Claude 桌面客户端的 **Code 标签页**（提供可视化 Diff 与终端分栏）。 |
| **OpenCode（含 Zen Free）** | Anomaly / 开源社区 | [https://opencode.ai/](https://opencode.ai/) | ✅ | 热门开源终端（TUI）与桌面端编码 Agent，不绑定单一模型厂商，完整支持 BYOK；其官方 **OpenCode Zen（Zen Free）** 网关提供多款免费模型池供零成本体验。 |
| **Gemini CLI** | Google | [https://github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) | ✅ | Google 开源的终端 AI 编程智能体，支持超大上下文窗口、内置搜索、MCP 扩展与自定义 API Key / Google 账号登录。 |
| **Qwen Code** | 阿里云（通义千问） | [https://github.com/QwenLM/qwen-code](https://github.com/QwenLM/qwen-code) | ✅ | 阿里开源（Apache 2.0）终端编程 Agent，深度适配 Qwen-Coder 系列并兼容 OpenAI 协议自定义模型。 |
| **Kimi Code CLI** | 月之暗面（Moonshot AI） | [https://platform.moonshot.cn/](https://platform.moonshot.cn/) | ✅ | 月之暗面面向 Kimi 模型生态推出的终端编码智能体，主打长上下文与多 Agent 并发任务。 |
| **Aider** | 开源社区 | [https://aider.chat/](https://aider.chat/) | ✅ | 成熟度极高的开源 Git 原生终端结对编程工具，基于 Tree-sitter 构建全仓代码地图，自动生成 Git Commit，完全模型中立（BYOK / 本地模型）。 |
| **Alysis Code** | Alysis AI（开源） | [https://alysisai.com/](https://alysisai.com/) | ✅ | 开源的终端与桌面端编程智能体，定位为可自由接入任意 OpenAI 兼容 API 与本地模型（Ollama）的 Claude Code 替代方案，内置沙箱与多步规划（Forge）。 |
| **MonkeyCode（百智 / MonkeyAI）** | 长亭科技 / 开源社区 | [https://monkeycode.cc/](https://monkeycode.cc/) | ✅ | 面向开发者与团队的 AI 编程智能体平台（含国际版 INT 与国内私有化/百智方案），支持多模型切换、自动化编码调错与运行项目。 |
| **Croli** | Croli | [https://croli.net/](https://croli.net/) | ✅ | 多智能体编码桌面工作区，将 Claude Code、Codex、OpenCode、DeepSeek 等多款编码 Harness 与模型聚合在单一窗口内共享项目上下文。 |
| **Marvis（Marvis Code）** | Marvis AI（开源） | [https://justaskmarvis.com/](https://justaskmarvis.com/) | ✅ | 本地优先的多 Agent 协同驾驶舱与跨项目知识图谱，用于统一编排和监控多个后台编码智能体的任务进度与产出日报。 |
| **Goose** | Block（开源） | [https://block.github.io/goose/](https://block.github.io/goose/) | ✅ | Block 开源（Apache 2.0）的 Rust 桌面/CLI 开发者智能体，原生深度整合 MCP 协议，可扩展操作数据库、浏览器与本地环境。 |
| **Amp** | Sourcegraph | [https://ampcode.com/](https://ampcode.com/) | ❌ | Sourcegraph 推出的编码智能体工作台与 CLI（`@ampcode/cli`），侧重复杂企业级代码库的跨文件变更与协作。 |
| **Factory Droid** | Factory | [https://www.factory.ai/](https://www.factory.ai/) | ❌ | 自主软件工程智能体（Droids），支持 CLI 与云端后台异步执行 Issue 修复、PR 审查与端到端工程任务。 |
| **OpenHands（原 OpenDevin）** | All Hands AI（开源） | [https://www.all-hands.dev/](https://www.all-hands.dev/) | ✅ | 知名开源自主软件开发 Agent 平台（支持 CLI、Web 与 Docker 沙箱），可接入任意主流大模型 API。 |
| **Warp** | Warp | [https://www.warp.dev/](https://www.warp.dev/) | ❌ | 现代化 AI 原生终端客户端，内置 Agent Mode 可在终端内自主规划、执行多步命令、排查报错与编辑代码。 |
| **Mistral Vibe** | Mistral AI | [https://mistral.ai/](https://mistral.ai/) | ⚠️ | Mistral 官方推出的终端编码智能体 CLI，深度适配 Devstral / Mistral 系列模型并提供 Free mode 体验。 |
| **七牛云 AgentAPI / coding-helper** | 七牛云 | [https://www.qiniu.com/](https://www.qiniu.com/) | ✅ | 七牛云 MaaS 推出的云端沙箱编码智能体托管环境（兼容托管 Claude Code、Codex、OpenCode 等）及开源一键客户端配置工具 `coding-helper`。 |

### 1.3 IDE 编程智能体插件（IDE Agent Extensions）

| 客户端名称 | 所属厂商 / 社区 | 访问地址 | 支持 BYOK | 形态与核心特点 |
| --- | --- | --- | --- | --- |
| **GitHub Copilot** | GitHub / Microsoft | [https://github.com/features/copilot](https://github.com/features/copilot) | ⚠️ | 全球覆盖最广的 AI 编程助手，支持 VS Code、JetBrains、Xcode、CLI 及 GitHub 网页端 Coding Agent，支持多模型选择（GPT、Claude、Gemini 等）。 |
| **Cline（原 Claude Dev）** | 开源社区 | [https://cline.bot/](https://cline.bot/) | ✅ | VS Code 最具代表性的开源自主编码 Agent 插件，采用 Plan / Act 双模式，支持读写文件、执行终端、操控浏览器与 MCP，完美兼容任意 API Key。 |
| **Roo Code** | 开源社区 | [https://roocode.com/](https://roocode.com/) | ✅ | 由 Cline 衍生演进的开源多角色编码 Agent 插件，支持自定义 Architect / Code / Debug 等多模式工作流与 BYOK。 |
| **Kilo Code** | Kilo（开源） | [https://kilocode.ai/](https://kilocode.ai/) | ✅ | 开源 AI 编码插件，融合多模式 Agent 与零加价 API 网关，同时支持自由切换自带 API Key 与本地模型。 |
| **Continue** | Continue（开源） | [https://www.continue.dev/](https://www.continue.dev/) | ✅ | 老牌开源 IDE AI 编程插件（支持 VS Code 与 JetBrains），支持自定义模型、Tab 补全、Agent 模式与团队规则配置。 |
| **Augment Code** | Augment | [https://www.augmentcode.com/](https://www.augmentcode.com/) | ❌ | 主打超大企业级代码库上下文引擎（Context Engine）的 AI 编程插件与 Agent（支持 VS Code / JetBrains / Vim）。 |
| **JetBrains Junie** | JetBrains | [https://www.jetbrains.com/junie/](https://www.jetbrains.com/junie/) | ❌ | JetBrains 官方推出的自主编程智能体，深度原生集成于 IntelliJ IDEA、PyCharm、WebStorm 等全家桶 IDE。 |
| **百度文心快码（Comate）** | 百度 | [https://comate.baidu.com/](https://comate.baidu.com/) | ❌ | 百度推出的智能编码助手与多模态 Agent（Comate Zulu），覆盖 VS Code、JetBrains 及独立 AI IDE 形态。 |
| **Amazon Q Developer** | AWS (Amazon) | [https://aws.amazon.com/q/developer/](https://aws.amazon.com/q/developer/) | ❌ | 亚马逊面向云原生开发的 AI 编程插件与 CLI，支持代码生成、安全扫描、Java 版本升级及 AWS 架构排障。 |
| **Tabnine** | Tabnine | [https://www.tabnine.com/](https://www.tabnine.com/) | ⚠️ | 专注企业隐私合规与私有化部署的老牌 AI 编程插件，支持多 IDE 与自定义模型端点。 |

### 1.4 云端自主工程与全栈应用构建平台（AI App Builders / Vibe Coding）

| 客户端名称 | 所属厂商 / 社区 | 访问地址 | 支持 BYOK | 形态与核心特点 |
| --- | --- | --- | --- | --- |
| **Devin** | Cognition | [https://devin.ai/](https://devin.ai/) | ❌ | 首个广受关注的云端自主 AI 软件工程师，内置完整云端 IDE、终端与浏览器，可独立接单处理 PR、迁移与修 Bug。 |
| **Bolt.new** | StackBlitz | [https://bolt.new/](https://bolt.new/) | ❌ | 基于浏览器 WebContainers 的全栈 AI 应用构建平台，一句话生成前后端代码、实时运行预览并一键部署。 |
| **Lovable** | Lovable | [https://lovable.dev/](https://lovable.dev/) | ❌ | 主打全栈 Web 应用自然语言构建的 Vibe Coding 平台，深度集成 Supabase 与 GitHub 双向同步。 |
| **v0** | Vercel | [https://v0.dev/](https://v0.dev/) | ❌ | Vercel 推出的 AI 前端与全栈应用生成工具，擅长 React / Next.js / Tailwind UI 组件生成与一键上线。 |
| **Replit Agent** | Replit | [https://replit.com/](https://replit.com/) | ❌ | 运行在云端 IDE 内的全栈开发智能体，自动配置环境、数据库、代码编写与托管部署。 |
| **CNB（云原生构建）** | 腾讯云 | [https://cnb.cool/](https://cnb.cool/) | ⚠️ | 腾讯云推出的 AI Native Git 代码托管与云原生构建平台，集成 CodeBuddy NPC 与 MCP 服务，支持云端开发环境一键拉起各类 AI Agent。 |
| **美团 NoCode / CatPaw** | 美团 | [https://nocode.cn/](https://nocode.cn/) | ❌ | 美团推出的对话式零代码全栈应用构建平台与 AI 编程工具，支持自然语言生成小程序、H5 与后台工具。 |

---

## 二、桌面 / 办公通用 AI 智能体客户端（Desktop & Personal AI Agents）

> 本分类涵盖 2026 年迅速爆发的**本地优先桌面智能体、办公数字员工、“龙虾（OpenClaw）”生态客户端**以及**跨应用自主执行 Agent**。

### 2.1 国内桌面 / 办公 AI Agent 客户端

| 客户端名称 | 所属厂商 / 社区 | 访问地址 | 支持 BYOK | 形态与核心特点 |
| --- | --- | --- | --- | --- |
| **WorkBuddy** | 腾讯云 | [https://www.workbuddy.cn/events/invite?inviteCode=3xyevg7fb](https://www.workbuddy.cn/events/invite?inviteCode=3xyevg7fb) | ⚠️ | 腾讯推出的全场景桌面端 AI 办公智能体（分国内版与国际版 INT），深度打通企业微信、腾讯文档与本地文件读写，内置多岗位专家技能模板。 |
| **千问办公（Qwen Work）** | 阿里巴巴 | [https://www.qianwen.com/](https://www.qianwen.com/) | ❌ | 阿里通义千问旗下的 AI 办公智能体工作台（含国际版 INT，整合 QoderWork/钉钉协同能力），主打协作空间、自动任务与企业级“数字员工”。 |
| **ima.copilot（ima）** | 腾讯 | [https://ima.qq.com/](https://ima.qq.com/) | ❌ | 腾讯推出的以个人/团队知识库为核心的 AI 工作台桌面客户端，接入混元与 DeepSeek 满血版，主打“搜-读-写”一体化与原文溯源。 |
| **商汤小浣熊（Raccoon Work）** | 商汤科技 | [https://raccoon.sensetime.com/](https://raccoon.sensetime.com/) | ❌ | 整合“办公小浣熊”与“代码小浣熊”的跨端 AI 生产力智能体（含桌面端与 IDE 插件），支持本地 20+ 格式文档读写、数据分析与代码生成。 |
| **LobsterAI（有道龙虾）** | 网易有道（开源） | [https://github.com/netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI) | ✅ | 网易有道开源的本地优先桌面端 AI Agent，支持操作本地文件、处理 Office、驱动浏览器、定时任务，并可通过微信/企微/飞书/钉钉远程遥控。 |
| **DClaw 龙虾** | DClaw 团队 | [https://apps.microsoft.com/](https://apps.microsoft.com/) | ✅ | 基于开源 OpenClaw 生态二次封装的一键式桌面数字员工客户端，主打零代码安装、可视化技能编排与国产 IM（微信/飞书）接入。 |
| **AiPy（爱派）** | 知道创宇（开源） | [https://www.aipyaipy.com/](https://www.aipyaipy.com/) | ✅ | 开源的“Python Use”超级桌面自动化智能体（GitHub: `knownsec/aipyapp`），通过生成并本地执行 Python 代码操控文件、网页、数据与系统任务。 |
| **Loomy** | 科大讯飞 | [https://loomy.xunfei.cn/](https://loomy.xunfei.cn/) | ❌ | 科大讯飞推出的桌面级 AI 智能体与“工作搭子”，主打本地办公文件处理、多步骤任务执行与日常工作流自动化。 |
| **Magicrew（超级麦吉）** | Magic（开源） | [https://magicrew.ai/](https://magicrew.ai/) / [https://letsmagic.cn/](https://letsmagic.cn/) | ✅ | 开源全能型多智能体协作平台（国际站 Magicrew INT / 国内站超级麦吉），面向一人公司（OPC）与团队编排营销、分析、研发等数字员工交付成果物。 |
| **Floatboat** | Floatboat AI | [https://floatboat.ai/](https://floatboat.ai/) | ✅ | 面向一人公司（OPC）与小团队的 Agent-Native 桌面工作台，整合本地文件、浏览器自动化、日历与可复用 Combo Skills，支持多模型调度。 |
| **OPC（一人公司智能体生态）** | OPC 社区 / 生态客户端 | — | ⚠️ | 围绕“One-Person Company（一人公司）”模式兴起的轻量桌面/云端多 Agent 工作台与工具集合（常与 Floatboat、Magicrew、七牛云 OPC 方案等联动）。 |
| **扣子空间（Coze Space）** | 字节跳动 | [https://space.coze.cn/](https://space.coze.cn/) | ❌ | 字节跳动推出的通用 AI 智能体工作空间（Web / 桌面端），支持 Agent Skills 技能商店、MCP 插件、长周期规划与多 Agent 协同产出报告/网页/PPT。 |
| **MiniMax Agent** | MiniMax（稀宇科技） | [https://agent.minimaxi.com/](https://agent.minimaxi.com/) | ❌ | MiniMax 全能通用工作 Agent（支持 Web、Mac/Win 桌面端与 CLI），具备本地文件读写、目录编码、浏览器操控与 **Agent Teams** 多智能体团队并行协作。 |
| **AutoGLM** | 智谱 AI | [https://autoglm.zhipuai.cn/](https://autoglm.zhipuai.cn/) | ❌ | 智谱推出的跨端 GUI 自主操作智能体（含浏览器插件、桌面/手机端与云设备托管），可在后台自主操控网页与 App 完成检索、下单与报告生成。 |

### 2.2 国际桌面 / 自主通用 AI Agent 客户端

| 客户端名称 | 所属厂商 / 社区 | 访问地址 | 支持 BYOK | 形态与核心特点 |
| --- | --- | --- | --- | --- |
| **Claude Desktop（含 Cowork）** | Anthropic | [https://claude.ai/download](https://claude.ai/download) | ❌ | Anthropic 官方桌面客户端，整合普通对话、**Claude Cowork**（本地文件夹自主整理与办公交付）、**Code**（内置 Claude Code）与原生 MCP 支持。 |
| **ChatGPT Desktop** | OpenAI | [https://openai.com/chatgpt/download/](https://openai.com/chatgpt/download/) | ❌ | OpenAI 官方桌面端，集成了 **Chat**、**Work**（办公文档与协作）与 **Codex**（多 Agent 编程）三大工作区，支持屏幕理解与快捷唤起。 |
| **OpenClaw（开源龙虾底座）** | OpenClaw 开源社区 | [https://openclaw.ai/](https://openclaw.ai/) | ✅ | 2026 年现象级开源自托管个人 AI 智能体守护进程（Daemon），支持 24/7 后台运行、定时任务、脚本执行及 Telegram/WhatsApp/Slack/飞书等全渠道操控，是“龙虾生态”的核心底座。 |
| **Manus** | Butterfly Effect | [https://manus.im/](https://manus.im/) | ❌ | 通用自主任务执行智能体代表，面向复杂长周期目标（全网深度调研、写代码验证、数据处理、生成可视化报告）实现云端沙箱闭环交付。 |
| **Microsoft 365 Copilot** | Microsoft | [https://copilot.microsoft.com/](https://copilot.microsoft.com/) | ❌ | 深度嵌入 Windows、Word、Excel、PowerPoint、Teams 与 Outlook 的企业级办公智能体体系。 |
| **Raycast AI** | Raycast | [https://www.raycast.com/](https://www.raycast.com/) | ⚠️ | macOS / Windows 高效启动器内置的 AI 助手与扩展生态，支持自定义 AI Commands、多模型切换与本地应用联动。 |
| **Perplexity Desktop / Comet** | Perplexity | [https://www.perplexity.ai/](https://www.perplexity.ai/) | ❌ | 主打实时联网检索与深度研究（Deep Research）的 AI 搜索桌面端及 Agentic 浏览器 Comet。 |

---

## 三、多模型通用 AI 客户端 / BYOK 工作站（Multi-Model LLM Clients）

> 此类客户端核心定位是**“自带 API Key（BYOK）+ 本地模型 + MCP + 知识库”**，最适合直接配合本仓库整理的国内外免费 API 与低价 Token 套餐使用。

| 客户端名称 | 所属厂商 / 社区 | 访问地址 | 支持 BYOK | 形态与核心特点 |
| --- | --- | --- | --- | --- |
| **Cherry Studio** | CherryHQ（开源） | [https://github.com/CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio) | ✅ | 国内最受欢迎的多模型桌面工作站之一，预置国内外 300+ 模型服务商模板，支持 MCP 工具调用、本地知识库（RAG）、多模型并行对比与 AI 绘图。 |
| **Chatbox** | Chatbox AI（开源） | [https://chatboxai.app/](https://chatboxai.app/) | ✅ | 老牌跨平台（Win/Mac/Linux/iOS/Android）轻量级 AI 桌面与移动端客户端，数据本地存储，开箱即用，非常适合管理多个 API Key。 |
| **LobeChat（LobeHub）** | LobeHub（开源） | [https://lobehub.com/](https://lobehub.com/) | ✅ | 现代 UI 设计的开源 AI 对话与 Agent 框架（支持 Web 自部署与桌面端），内置助手市场、MCP 插件生态、语音会话与本地知识库。 |
| **Open WebUI** | Open WebUI（开源） | [https://openwebui.com/](https://openwebui.com/) | ✅ | 功能极强的自托管开源 AI 平台，完美适配 Ollama 与任意 OpenAI 兼容 API，具备多用户权限、RAG 检索与社区 Functions/Tools 生态。 |
| **AnythingLLM** | Mintplex Labs（开源） | [https://anythingllm.com/](https://anythingllm.com/) | ✅ | 一体化本地桌面与私有化 RAG / Agent 工作站，内置文档解析、多工作区隔离与可视化 Agent 技能，支持云端 API 与本地模型。 |
| **Jan** | Jan（开源） | [https://jan.ai/](https://jan.ai/) | ✅ | 100% 离线优先的开源桌面 AI 客户端，既可一键下载运行本地开源权重模型，也支持接入 OpenAI/Anthropic 等远程 API 与 MCP。 |
| **LM Studio** | LM Studio | [https://lmstudio.ai/](https://lmstudio.ai/) | ⚠️ | 本地大模型下载、运行与调试神器，内置聊天界面并可一键启动本地 OpenAI 兼容 API 服务供其他 Agent 客户端调用。 |
| **LibreChat** | 开源社区 | [https://www.librechat.ai/](https://www.librechat.ai/) | ✅ | 面向个人与团队自托管的多模型聚合 Web 平台，支持多厂商 API 统一接入、Code Interpreter 与自定义 Agents。 |
| **DeepChat** | ThinkInAI（开源） | [https://github.com/ThinkInAIXYZ/deepchat](https://github.com/ThinkInAIXYZ/deepchat) | ✅ | 开源跨平台多模型桌面端，原生支持 MCP、联网搜索、本地模型与主流国内外大模型服务商一键配置。 |
| **5ire** | 开源社区 | [https://5ire.app/](https://5ire.app/) | ✅ | 开源跨平台桌面 AI 助手与 MCP 客户端，内置本地知识库与丰富的 MCP 工具市场。 |
| **Msty** | Msty | [https://msty.app/](https://msty.app/) | ✅ | 兼顾本地模型（无需命令行配置）与远程 API 的桌面客户端，支持分屏多模型对比、知识栈（Knowledge Stacks）与联网搜索。 |
| **TypingMind** | TypingMind | [https://www.typingmind.com/](https://www.typingmind.com/) | ✅ | 海外知名 BYOK 高级前端（Web / 桌面端），支持自定义 Agent、插件、团队共享配置与多模型快速切换。 |
| **NextChat（ChatGPT-Next-Web）** | 开源社区 | [https://github.com/ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat) | ✅ | 轻量级开源跨平台（Web / 桌面 / PWA）多模型对话客户端，部署极简，广受自建 API 用户欢迎。 |
| **RikkaHub / Kelivo** | 开源社区 | [https://github.com/rikkahub/rikka-hub](https://github.com/rikkahub/rikka-hub) | ✅ | 移动端（Android / 跨端）高颜值开源 BYOK 多模型客户端代表，支持自定义 API、MCP 与多服务商配置。 |

---

## 📌 维护说明

- 本名单持续收录国内外主流 **AI Agent 客户端、AI 编程工具与多模型客户端**，侧重定位梳理与官方入口索引，不构成对任何第三方闭源或商业客户端的担保。
- 欢迎通过 GitHub **Issue / PR** 补充遗漏的新兴 AI Agent 客户端、更正官网地址或反馈停服/更名动态！
