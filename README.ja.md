<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
  <img src="assets/hero-light.png" alt="湖のほとりの天文台。画像の文字：AIシステムを作る。そして、本当に機能するかを確かめる。">
</picture>

# はじめまして、Azaです

[English](README.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · **日本語** · [Português](README.pt-BR.md) · [Deutsch](README.de.md)

メキシコのアプライドAIエンジニアです。AIを使ってシステムを一から最後まで作り、そのシステムが絶対にしてはいけないことをテストしています。

| 30秒でわかる私 | |
|---|---|
| **作ったもの** | オープンソースのシステム3つ：倉庫、相談室、ショップ |
| **テストしたこと** | **在庫：** 最後の1点に100件の注文、確定は1件、99件は止めました。**プライバシー：** 50店舗が1つの荷受け場を共有、27,700行を確認し、他店舗のデータは0件。**速度：** 1つの倉庫で作業者50人、毎秒16タスクから317タスクへ。ユーザーはシミュレーション、結果は公開しています |
| **これまで** | 3年余り（2022年から2025年）、中南米とヨーロッパで倉庫向けソフトウェアの導入に携わりました |
| **予算** | M1のMac 1台、Claude Proプラン1つ、あとは無料プラン |
| **探しているもの** | AIでものづくりをするチーム。メキシコからのリモート勤務、または転居も可能です |

## 今すぐ開ける3つのシステム

無料で使え、変更も、インストールもできます。最初の2つは、実際のお客様との仕事から生まれました。3つ目は、倉庫向けソフトウェアに携わった年月から生まれました。画面、マニュアル、READMEは、すでに6言語すべてに対応しています。アプリは初期設定ではスペイン語で開き、言語を切り替えられます。マニュアル内のスクリーンショットは、まだスペイン語のままです。

### [Almacén Abierto](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/README.ja.md)

<a href="https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/README.ja.md"><img src="assets/almacen.png" alt="Almacén Abierto：倉庫と在庫画面。シミュレーションのアシスタントが、人の承認を受ける前に在庫の移動を提案している"></a>

**トラックからお客様まで、倉庫を管理します。** 入庫、保管、棚卸、ピッキング、出荷を、パソコンからでもスマートフォンからでも行えます。絶対に起きてはいけないこと：記録を消すこと。間違いは別の在庫移動を記録して直すので、履歴はそのまま残ります。Apache 2.0ライセンス。

`TypeScript` `Hono` `React` `PostgreSQL` `Docker` `Claude API`

### [Consultorio Abierto](https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/README.ja.md)

<a href="https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/README.ja.md"><img src="assets/consultorio.png" alt="Consultorio Abierto：サンプルデータを表示した週間カレンダーと承認待ちの申請"></a>

**予約、カルテ、支払い、承認**を、セラピー、栄養相談、個別指導などの事業所向けに管理します。絶対に起きてはいけないこと：担当の専門家が、別の専門家の患者を見られること。アプリとデータベースの両方で確認しています。MITライセンス。

`TypeScript` `Next.js` `Supabase` `Row-level security` `Python` `FastAPI`

### [Tienda Abierta](https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/README.ja.md)

<a href="https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/README.ja.md"><img src="assets/tienda.png" alt="Tienda Abierta：サンプルデータを表示したショップと注文管理画面"></a>

**ネットショップとその管理画面**です。WhatsAppやSNSで販売している小さなお店向けです。絶対に起きてはいけないこと：在庫のない商品を売ること。MITライセンス。

`TypeScript` `Next.js` `Supabase` `PostgreSQL functions` `Playwright`

**まだテストしていないこと：** オンライン決済は模擬の通知でしか動かしておらず、倉庫の機器（スキャナー、プリンター、はかり、ロボット）もシミュレーターでしか動かしていません。

## 私の進め方

1. **定義する。** 絶対に起きてはいけないことから始め、重要な判断はその理由とともに書き残します：[倉庫](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/ja/DECISIONES.md)、[相談室](https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/docs/ja/DECISIONES.md)、[ショップ](https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/docs/ja/DECISIONES.md)。
2. **作る。** コードの大部分はAIが書き、テストとマニュアルの下書きもAIが作ります。何を出すかは私が決めます。
3. **監査する。** 急いでいる現場の担当者、エンジニア、デザイナー、そして壊そうとする人、それぞれの目で結果を見ます。そのあと、別のレビューが私の間違いを証明しようとします。
4. **誰かに壊される前に、わざと壊す。** 速度テストでは、シミュレーション上の作業者50人を同時に倉庫システムに送り込みました。すでに誰かが取ったタスクを別の人が取ろうとしたことが、6,718回ありました。システムはそのすべてを拒否したので、どのタスクも担当者は1人のままでしたが、拒否のせいで全員の作業が遅くなりました。仕事の割り振り方を変えて同じテストをもう一度実行すると、重複した取り合いはゼロになりました。負荷テストはそのためにあります。[2回の結果はどちらも公開しています](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/ja/procesos/escalas.md)。[まだ足りていないこと](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/ja/cumplimiento.md)も公開しています。

予算が少ないことも、方法の一部です。使える量が限られていると、頼む前にタスクをきちんと定義し、もう一度頼む前に答えを確かめることが身につきます。

## ツール

AIがあれば、ツールを使いこなせるようになってから使い始める必要はありません。必要なのは、正しく頼めるだけの知識と、答えが間違っているときに気づけるだけの知識です。これまで使ってきたツールと、その場面は次のとおりです。

| 公開しているコードで | |
|---|---|
| AI | Claude API、LLMの評価、複数のプロバイダーで動くアシスタント、権限とガードレール、コーディングエージェント向けのガイド（AGENTS.md、llms.txt） |
| バックエンドとデータ | Python、FastAPI、Pydantic、Node.js、Hono、PostgreSQL、SQL、Supabase、Row-level security、REST API、Webhook |
| フロントエンド | TypeScript、React、Next.js、Vite、Tailwind CSS、Radix UI、Framer Motion |
| 品質とデリバリー | Playwright、Vitest、Docker、GitHub Actions、Git |

| 仕事、クライアントのプロジェクト、自分のワークフローで | |
|---|---|
| AI | Claude Code、MCP、Pydantic AI、OpenAI SDK、Gemini、Copilot、Ollama、pgvectorを使ったRAG、マルチエージェントのオーケストレーション、構造化出力、ElevenLabs |
| 倉庫と業務システム | Blue Yonder WMS（技術・機能の両認定）、MOCA、Integrator、RF画面、ZPLラベル、EDI、XML、Jira |
| クラウドとシステム | Azure（仮想マシン、App Service、SQL）、AWS、Google Cloud、IBM Cloud、Vercel、Linux、Windows、macOS、VPN、SSH、TCP/IP、DNS |
| データと自動化 | Oracle、MongoDB、pandas、Power BI、Power Apps、Power Automate、n8n、Postman、Datadog |
| デザインとモーション | Blender、GSAP、SVG |
| 言語 | スペイン語（母語）、英語（C1、ケンブリッジ英検） |

## 名前がスペイン語である理由

意図して、スペイン語で生まれました。ウェブサイトの約半数は英語で、スペイン語は6%ほどです（[W3Techs](https://w3techs.com/technologies/cross/content_language/ranking)、2026年12月）。スペイン語で作り、教えることが、私の言語でこれから始める人たちを支える私なりの方法です。教育プロジェクトの名前はStrivarkで、動画で使ったコードは[こちら](https://github.com/Strivark-IA-Content/ejemplos)にあります。

## まずは仕事の話から

AIを完全に理解している人はいません。私も例外ではありませんし、採用のあり方もまだ追いつく途中です。終わりの見えない選考を重ねるより、直接お話ししたいです。どれか1つのシステムを開いて、壊してみてください。そして、なぜそう作ったのかを私に聞いてください。

[LinkedIn](https://linkedin.com/in/azahidgarcia) · [ポートフォリオ](https://portfolio-azahid-garcia.vercel.app) · メキシコシティ都市圏
