<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
  <img src="assets/hero-light.png" alt="湖边的一座天文台。图中文字：我构建 AI 系统，然后检验它们是否真的管用。">
</picture>

# 你好，我是 Aza

[English](README.md) · [Español](README.es.md) · **简体中文** · [日本語](README.ja.md) · [Português](README.pt-BR.md) · [Deutsch](README.de.md)

我是来自墨西哥的应用 AI 工程师。我用 AI 构建完整的系统，并测试它们绝对不能做的事。

| 30 秒了解我 | |
|---|---|
| **做了什么** | 三个开源系统：一个仓库、一个诊室和一家网店 |
| **测了什么** | **库存：** 最后一件商品同时来了 100 个订单，1 个确认，99 个被拦下。**隐私：** 50 家店共用一个月台，检查了 27,700 行数据，没有一行来自别家。**速度：** 一个仓库里 50 名工人，从每秒 16 个任务提升到 317 个。用户是模拟的，结果是公开的 |
| **之前** | 三年多一点（2022 到 2025 年），在拉丁美洲和欧洲实施仓库软件 |
| **预算** | 一台 M1 Mac、一个 Claude Pro 套餐，再加上各种免费额度 |
| **在找** | 一个用 AI 做产品的团队。可以在墨西哥远程工作，也愿意搬迁 |

## 三个现在就能打开的系统

都可以免费使用、修改和安装。前两个源自我为真实客户做的项目，第三个来自我做仓库软件的那几年。界面、手册和 README 现在都有这六种语言。应用默认以西班牙语打开，可以用语言选择器切换；手册里的截图目前还是西班牙语。

### [Almacén Abierto](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/README.zh-CN.md)

<a href="https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/README.zh-CN.md"><img src="assets/almacen.png" alt="Almacén Abierto：一座仓库，以及库存页面；模拟的助手先提出一次移库建议，等人来审批"></a>

**仓库管理，从卡车到客户。** 收货、存储、盘点、拣货和发运，用电脑或手机都能操作。绝对不能发生的事：删除一条记录。出了错，就用另一笔库存流水来更正，所以历史记录始终都在。Apache 2.0 许可证。

`TypeScript` `Hono` `React` `PostgreSQL` `Docker` `Claude API`

### [Consultorio Abierto](https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/README.zh-CN.md)

<a href="https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/README.zh-CN.md"><img src="assets/consultorio.png" alt="Consultorio Abierto：周历和待审批的申请，显示的是示例数据"></a>

**预约、档案、收款和审批**，适用于心理治疗、营养咨询、课外辅导这类机构。绝对不能发生的事：一位专业人员看到另一位专业人员的患者。应用和数据库都会检查这一点。MIT 许可证。

`TypeScript` `Next.js` `Supabase` `Row-level security` `Python` `FastAPI`

### [Tienda Abierta](https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/README.zh-CN.md)

<a href="https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/README.zh-CN.md"><img src="assets/tienda.png" alt="Tienda Abierta：网店和订单面板，显示的是示例数据"></a>

**一家网店和它的管理面板**，给在 WhatsApp 或社交网络上卖货的小商家用。绝对不能发生的事：卖出没有库存的东西。MIT 许可证。

`TypeScript` `Next.js` `Supabase` `PostgreSQL functions` `Playwright`

**还没测过的：** 在线支付只用模拟通知跑过，仓库硬件（扫码枪、打印机、电子秤、机器人）也只用模拟器跑过。

## 我的工作方式

1. **定义。** 我从绝对不能发生的事开始，并把关键决策和理由都写下来：[仓库](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/zh-CN/DECISIONES.md)、[诊室](https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/docs/zh-CN/DECISIONES.md)、[网店](https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/docs/zh-CN/DECISIONES.md)。
2. **构建。** 大部分代码由 AI 来写，测试和手册的初稿也由它来起草。发布什么由我决定。
3. **审查。** 我分别站在赶时间的操作员、工程师、设计师和想把它弄坏的人的角度看结果。然后，再由一次独立的审查来试着证明我错了。
4. **抢在别人之前，故意把它弄坏。** 做速度测试时，我让 50 名模拟工人同时进入仓库系统。有 6,718 次，有人去拿一个已经被别人拿走的任务。系统拒绝了每一次，所以每个任务始终只有一个负责人，但这些拒绝拖慢了所有人。我改了它分配工作的方式，再跑同一个测试：重复争抢为零。负载测试就是为了这个。[两次运行的结果都是公开的](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/zh-CN/procesos/escalas.md)，[还缺什么](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/zh-CN/cumplimiento.md)也是公开的。

预算少也是方法的一部分。用量有限时，你会学会在提问前把任务定义清楚，在再问一次之前先检查答案。

## 工具

有了 AI，我不需要先精通一个工具才开始用它。我需要知道的，是足以提出正确要求、并在答案出错时能察觉的那部分。下面是我用过的工具，以及在哪里用过。

| 在公开代码中 | |
|---|---|
| AI | Claude API、LLM 评估、可对接多家服务商的助手、权限与防护机制（guardrails）、面向编程智能体的指南（AGENTS.md、llms.txt） |
| 后端与数据 | Python、FastAPI、Pydantic、Node.js、Hono、PostgreSQL、SQL、Supabase、行级安全（row-level security）、REST API、Webhook |
| 前端 | TypeScript、React、Next.js、Vite、Tailwind CSS、Radix UI、Framer Motion |
| 质量与交付 | Playwright、Vitest、Docker、GitHub Actions、Git |

| 在工作中、客户项目中，以及我自己的工作流里 | |
|---|---|
| AI | Claude Code、MCP、Pydantic AI、OpenAI SDK、Gemini、Copilot、Ollama、基于 pgvector 的 RAG、多智能体编排、结构化输出、ElevenLabs |
| 仓库与企业系统 | Blue Yonder WMS（技术与功能双认证）、MOCA、Integrator、RF 屏幕、ZPL 标签、EDI、XML、Jira |
| 云与系统 | Azure（虚拟机、App Service、SQL）、AWS、Google Cloud、IBM Cloud、Vercel、Linux、Windows、macOS、VPN、SSH、TCP/IP、DNS |
| 数据与自动化 | Oracle、MongoDB、pandas、Power BI、Power Apps、Power Automate、n8n、Postman、Datadog |
| 设计与动效 | Blender、GSAP、SVG |
| 语言 | 西班牙语（母语）、英语（C1，剑桥） |

## 为什么用西班牙语命名

它们从一开始就是用西班牙语做的，这是我有意为之。大约一半的网站是英语的，西班牙语网站只占 6% 左右（[W3Techs](https://w3techs.com/technologies/cross/content_language/ranking)，2026 年 12 月）。用西班牙语做项目、教东西，是我支持那些用我的语言起步的人的方式。这个教学项目叫 Strivark，它视频里的代码在[这里](https://github.com/Strivark-IA-Content/ejemplos)。

## 先从作品聊起

没有人把 AI 完全弄明白，我也一样，招聘方式也还在努力跟上。比起没完没了的面试轮次，我更愿意直接聊一聊：打开其中一个系统，试着把它弄坏，然后来问我为什么要这样做。

[LinkedIn](https://linkedin.com/in/azahidgarcia) · [作品集](https://portfolio-azahid-garcia.vercel.app) · 墨西哥城都会区
