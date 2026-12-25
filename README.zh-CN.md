<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
  <img src="assets/hero-light.png" alt="湖边的一座天文台。图中文字：我构建 AI 系统，然后检验它们是否真的管用。">
</picture>

# 你好，我是 Aza

[English](README.md) · [Español](README.es.md) · **简体中文** · [日本語](README.ja.md) · [Português](README.pt-BR.md) · [Deutsch](README.de.md)

我构建 AI 系统，并检验它们是否真的管用。

## 从这里看起：一个打分太宽松的评委

[**llm-judge-calibration**](https://github.com/AzahidGarcia/llm-judge-calibration)

我做了一个 AI 评委，用来给招聘职位打分。有个职位它给了 93 分，而实事求是地打，只该得 48 分。原来的评分标准是每有一处部分匹配就加分，于是我把它反过来：从 100 分起，每有一处差距就扣分。

| | 调整前 | 调整后 |
|---|---|---|
| 假阳性率 | 73%（11 个中有 8 个） | 9%（11 个中有 1 个） |
| 精确率 | 53% | 89% |
| 召回率 | 100% | 89% |

局限：只有 20 个职位，标注者只有一个人（我），分数线也是在这 20 个职位上选定的。用保存好的输出就能复现这张表，不需要 API 密钥。完整经过见[案例研究](https://portfolio-azahid-garcia.vercel.app/research/job-agent-calibration)。

## 开放的系统

三个系统，都可以免费使用、修改和安装。前两个源自我为真实客户做的项目，第三个来自我做仓库软件的那几年。它们的 README 有六种语言。界面和手册目前是西班牙语，翻译正在进行中。

### [Tienda Abierta](https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/README.zh-CN.md)

<a href="https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/README.zh-CN.md"><img src="assets/tienda.png" alt="Tienda Abierta：网店和订单面板，显示的是示例数据"></a>

名字的意思是“开放商店”。这是一套网店加管理面板，给在 WhatsApp 或社交网络上卖货的小商家用。预设了五种生意类型，外加一种通用类型，在线支付可选。MIT 许可证。

### [Consultorio Abierto](https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/README.zh-CN.md)

<a href="https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/README.zh-CN.md"><img src="assets/consultorio.png" alt="Consultorio Abierto：周历和待审批的申请，显示的是示例数据"></a>

名字的意思是“开放诊室”。为心理治疗、营养咨询、课外辅导这类机构管理预约、档案、收款和审批。四种账号，权限各不相同，并支持两步验证。MIT 许可证。

### [Almacén Abierto](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/README.zh-CN.md)

<a href="https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/README.zh-CN.md"><img src="assets/almacen.png" alt="Almacén Abierto：一座仓库，以及库存页面；模拟的助手先提出一次移库建议，等人来审批"></a>

名字的意思是“开放仓库”。这是一套仓库系统：收货、存储、盘点、拣货和发运，用电脑或手机都能操作。出了错，就用另一笔库存流水来更正，所以历史记录始终都在。它来自我在一家物流软件咨询公司实施仓库软件的三年多一点的经历（2022 到 2025 年）。Apache 2.0 许可证。

**测过的**：三个系统都有端到端测试，覆盖 Chromium、Firefox 和 WebKit（Safari 的引擎），也覆盖手机、平板和电脑屏幕。并不是每项测试都会在每种组合下运行。**没测过的**：在线支付只用模拟通知跑过，仓库硬件（扫码枪、打印机、电子秤、机器人）也只用模拟器跑过。

## 我的做法有什么不同

如今谁都能用 AI 做出一个应用。但我不会做到“能用”就停下：从最初的定义到最后一项测试，整个过程我都会负责到底。

1. **定义**：我先想清楚哪些事绝对不能发生。关键决策连同理由都写了下来：[商店](https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/docs/DECISIONES.md)、[诊室](https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/docs/DECISIONES.md)、[仓库](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/DECISIONES.md)。
2. **构建**：大部分代码由 AI 编写，测试和手册的初稿也由它起草。最终发布什么，由我决定。
3. **审查**：我会换不同的身份来看结果：赶时间的操作员、工程师、设计师，还有想把它弄坏的人。然后再做一轮独立审查，专门想办法证明我错了。
4. **公开结果，失败也不例外**：仓库系统第一次负载测试用了 50 个模拟工人，发生了 6,718 次冲突。修复之后：零次。[两次运行的结果都是公开的](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/procesos/escalas.md)。[对照计划的检查](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/cumplimiento.md)也是公开的：368 项中，303 项已完成，40 项部分完成，22 项只用模拟器测过，还缺 3 项。

## 为什么用西班牙语命名

Tienda、Consultorio 和 Almacén Abierto 从一开始就是用西班牙语做的，名字也是，这是我有意为之。大约一半的网站是英语的，西班牙语网站只占 6% 左右（[W3Techs](https://w3techs.com/technologies/cross/content_language/ranking)，2026 年 12 月）。说西班牙语的开发者和研究者值得获得认可，而用西班牙语做项目、教东西，就是我支持刚起步的人的方式。这个教学项目叫 Strivark，视频里的代码在[这里](https://github.com/Strivark-IA-Content/ejemplos)。

## 先从作品聊起

我在找一个用 AI 做产品、也在乎 AI 绝对不该做什么的团队。可以在墨西哥远程工作，也愿意搬迁。

AI 是一种不断变化的工具，没有人把它完全弄明白，我也一样。招聘方式还在努力跟上，很多流程变得又长又没有人情味，对双方都是如此。比起没完没了的面试，我更愿意直接聊一聊：打开其中一个系统，试着把它弄坏，然后来问我为什么要这样做。

如果你手上有合适的职位，请在 [LinkedIn](https://linkedin.com/in/azahidgarcia) 上给我留言。

## 工具与联系方式

Python · TypeScript/Next.js · PostgreSQL/Supabase · Claude API · Pydantic AI · MCP

墨西哥城都会区，愿意搬迁 · [作品集](https://portfolio-azahid-garcia.vercel.app) · [LinkedIn](https://linkedin.com/in/azahidgarcia)
