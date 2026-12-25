<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
  <img src="assets/hero-light.png" alt="湖のほとりの天文台。画像の文字：AIシステムを作る。そして、本当に機能するかを確かめる。">
</picture>

# はじめまして、Azaです

[English](README.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · **日本語** · [Português](README.pt-BR.md) · [Deutsch](README.de.md)

AIシステムを作り、本当に機能するかどうかを確かめています。

## まずはこちらから：採点が甘すぎた審査役

[**llm-judge-calibration**](https://github.com/AzahidGarcia/llm-judge-calibration)

求人を採点するAIの審査役（LLMジャッジ）を作りました。ところが、正直に付ければ48点の求人に、93点を付けたのです。採点基準が、部分的に一致するたびに加点する方式だったからです。そこで発想を逆にして、100点から始め、足りない点があるたびに減点する方式に変えました。

| | 変更前 | 変更後 |
|---|---|---|
| 偽陽性率 | 73%（11件中8件） | 9%（11件中1件） |
| 適合率 | 53% | 89% |
| 再現率 | 100% | 89% |

限界もあります。求人は20件、ラベル付けをしたのは1人（私）だけで、合否の基準点も同じ20件を使って決めました。表は保存済みの出力から再現でき、APIキーは要りません。詳しい経緯は[ケーススタディ](https://portfolio-azahid-garcia.vercel.app/research/job-agent-calibration)にまとめています。

## 公開しているシステム

自由に使い、変更し、インストールできる3つのシステムです。最初の2つは、実際のお客様との仕事から生まれました。3つ目は、倉庫向けソフトウェアに何年か携わってきた経験がもとになっています。READMEは6言語で用意しています。画面とマニュアルは現在スペイン語で、翻訳を進めているところです。

### [Tienda Abierta](https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/README.ja.md)

<a href="https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/README.ja.md"><img src="assets/tienda.png" alt="Tienda Abierta：サンプルデータを表示したショップと注文管理画面"></a>

スペイン語で「開かれたお店」という意味です。WhatsAppやSNSで販売している小さなお店のための、ネットショップと管理画面です。5つの業種向けの設定と汎用の設定があり、オンライン決済は任意で使えます。MITライセンス。

### [Consultorio Abierto](https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/README.ja.md)

<a href="https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/README.ja.md"><img src="assets/consultorio.png" alt="Consultorio Abierto：サンプルデータを表示した週間カレンダーと承認待ちの申請"></a>

スペイン語で「開かれた相談室」という意味です。セラピー、栄養相談、個別指導などの事業所向けに、予約、カルテ、支払い、承認を管理します。権限の異なる4種類のアカウントと、2段階認証を備えています。MITライセンス。

### [Almacén Abierto](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/README.ja.md)

<a href="https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/README.ja.md"><img src="assets/almacen.png" alt="Almacén Abierto：倉庫と在庫画面。シミュレーションのアシスタントが、人の承認を受ける前に在庫の移動を提案している"></a>

スペイン語で「開かれた倉庫」という意味です。入庫、保管、棚卸、ピッキング、出荷を、パソコンからでもスマートフォンからでも行える倉庫管理システムです。間違いは別の在庫移動を記録して直すので、履歴はそのまま残ります。物流ソフトウェアのコンサルティング会社で、3年余り（2022年から2025年）倉庫向けソフトウェアの導入に携わった経験から生まれました。Apache 2.0ライセンス。

**テスト済みのこと**：3つとも、Chromium、Firefox、WebKit（Safariのエンジン）と、スマートフォン、タブレット、パソコンの画面にわたるE2Eテストがあります。ただし、すべてのテストをすべての組み合わせで実行しているわけではありません。**まだのこと**：オンライン決済は模擬の通知でしか動かしておらず、倉庫の機器（スキャナー、プリンター、はかり、ロボット）もシミュレーターでしか動かしていません。

## 私の進め方の違い

今は、誰でもAIでアプリを作れます。私は動いたところで終わりにしません。最初の定義から最後のテストまで、全工程に目を配ります。

1. **定義する**：「絶対に起きてはならないこと」から始めます。重要な判断は、理由とともに書き残しています：[ショップ](https://github.com/AzahidGarcia/tienda-abierta-v1/blob/main/docs/DECISIONES.md)、[相談室](https://github.com/AzahidGarcia/consultorio-abierto-v1/blob/main/docs/DECISIONES.md)、[倉庫](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/DECISIONES.md)。
2. **作る**：コードの大半と、テストやマニュアルの下書きはAIが書きます。何を世に出すかは私が決めます。
3. **検証する**：急いでいる現場の作業者、エンジニア、デザイナー、そして壊そうとする人、それぞれの目で結果を見ます。そのあと、別のレビューで私の間違いを証明しにかかります。
4. **失敗も含めて見せる**：倉庫システムの最初の負荷テストでは、シミュレーション上の作業者50人で6,718回の競合が起きました。修正後はゼロです。[どちらの結果も公開しています](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/procesos/escalas.md)。[計画との照合結果](https://github.com/AzahidGarcia/almacen-abierto-v1/blob/main/docs/cumplimiento.md)も公開しています。368項目のうち、303項目は完了、40項目は一部のみ対応、22項目はシミュレーターでのみテスト済み、3項目は未対応です。

## 名前がスペイン語である理由

Tienda、Consultorio、Almacén Abiertoは、名前も含めてスペイン語で生まれました。意図してのことです。ウェブサイトの約半数は英語で、スペイン語は6%ほどです（[W3Techs](https://w3techs.com/technologies/cross/content_language/ranking)、2026年12月）。スペイン語を話す開発者や研究者は、評価されるべきです。スペイン語で作り、教えることが、これから始める人たちへの私なりの応援です。教育プロジェクトの名前はStrivarkといいます。動画で使ったコードは[こちら](https://github.com/Strivark-IA-Content/ejemplos)にあります。

## まずは仕事の話から

AIを使ってものづくりをしていて、AIが絶対にしてはならないことを大切に考えるチームを探しています。メキシコからのリモート勤務のほか、転居も可能です。

AIは変わり続ける道具で、すべてを理解している人はいません。私も例外ではありません。採用のあり方はまだ追いつく途中で、多くの選考が、双方にとって長く、人間味のないものになっています。終わりの見えない面接を重ねるより、直接お話ししたいです。どれか1つを開いて、壊してみてください。そして、なぜそう作ったのかを私に聞いてください。

思い当たるポジションがあれば、[LinkedIn](https://linkedin.com/in/azahidgarcia)でご連絡ください。

## 使っているツールと連絡先

Python · TypeScript/Next.js · PostgreSQL/Supabase · Claude API · Pydantic AI · MCP

メキシコシティ都市圏在住、転居可 · [ポートフォリオ](https://portfolio-azahid-garcia.vercel.app) · [LinkedIn](https://linkedin.com/in/azahidgarcia)
