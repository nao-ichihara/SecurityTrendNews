# セキュリティトレンド Top 10 ニュース
**配信日：2026年12月29日（火）**

> ⚠️ この記事はClaude AIとxAI Grok API（話題性分析）を組み合わせて収集・編集したものです。情報の正確性については各ソースをご確認ください。

---

## 🔥 今日のトレンドワード Top 5

| # | トレンドワード | 解説 |
|---|--------------|------|
| 1 | **Halo2Shell** | IT運用管理ツールHaloPSAを未ログインで乗っ取れる攻撃コード。公開の翌日に悪用が確認された。 |
| 2 | **予防停止** | 年末年始の不正アクセスを警戒し、企業や自治体が攻撃を受ける前にサービスを止める動きが広がっている。 |
| 3 | **アジアの銀行** | インド、カンボジア、シンガポール、マレーシアで、不正アクセスや不正送金を受けたサービス制限が相次いだ。 |
| 4 | **Umber Finch** | Claudeのデスクトップ版に組み込まれていた端末調査モジュール。批判を受けて削除された。 |
| 5 | **AI法草案（81条）** | 中国が全人代常務委員会で初審議を始めた包括的なAI法案。安全義務と法的責任を定める。 |

---

## 🔴 Cyber Security

### 1. IT運用管理「HaloPSA」に未認証の乗っ取り攻撃　公開の翌日に悪用を確認
**2026年12月27日〜28日**
研究者が27日、未ログインでサーバーの最高権限（SYSTEM）まで奪える攻撃コード「Halo2Shell」を公開した。Halo社はクラウド版を一時停止して修正し、28日には未修正の自社運用サーバーで悪用が確認された。MSP（IT運用代行会社）が使う製品のため、顧客企業に被害が広がるおそれがある。自社運用の場合はすぐにオフラインにし、2.250.115（ベータ版は2.264.9）以降へ更新して侵害の痕跡を調べたい。公開時点でCVE番号は未採番。

🔗 [Public "Halo2Shell" Exploit Gives Unauthenticated Attackers SYSTEM Access（Huntress）](https://www.huntress.com/blog/halo2shell-halopsa)
🔗 [HaloPSA urges self-hosted users to go offline amid zero-day attacks（BleepingComputer）](https://www.bleepingcomputer.com/news/security/halopsa-urges-self-hosted-users-to-go-offline-amid-zero-day-attacks/)

---

### 2. アジアの銀行で不正送金やサービス停止が相次ぐ　カンボジアは送金に上限
**2026年12月24日〜28日**
インドのBank of Indiaは、ログイン情報の侵害の疑いで個人向けの一部デジタルサービスを止めた。Maybankでは138人の計22万7,000シンガポールドルが不正に送金され、シンガポールとマレーシアでウェブバンキングを停止。カンボジア中央銀行は25日から2週間、一部の銀行間送金とデジタル決済に500ドルの上限を設けた。各事案が同じ攻撃者によるものとは確認されていない。海外送金のある企業は、相手銀行の制限と年末の支払予定を確認したい。

🔗 [Christmas Cyberattacks Hit Crypto Projects and Asian Banks（Cointelegraph）](https://cointelegraph.com/news/no-merry-christmas-for-crypto-as-holiday-hacks-hit-record-high)

---

### 3. ECサイト基盤「ショップサーブ」停止が続く　Eストアーが情報流出の可能性を公表
**2026年12月24日停止・28日公表**
BASE子会社のEストアーは、不正アクセスを受けて「ショップサーブ」など6サービスを停止している。28日には顧客情報が流出した可能性があると発表した。項目と件数は未公表で、再開時期も未定。既存の商品・受注データは別サービスへ移行できない。6月1日以降の未発送注文がある店舗は、2027年1月15日18時までに受注データをダウンロードする必要がある。

🔗 [「ショップサーブ」など6サービスの停止が続くEストアー（ネットショップ担当者フォーラム）](https://netshop.impress.co.jp/n/2026/12/29/17271)

---

### 4. 【続報】PaperCutの修正版、公開予定の午前8時を過ぎる　適用を急いで
**2026年12月29日**
悪用中のゼロデイに対する印刷管理ソフトPaperCut NG/MFの修正版26.0.8と25.0.15は、日本時間29日午前8時の公開予定だった。本稿作成時点で、公開を確認できる情報は見つかっていない。管理画面の更新確認やベンダーの案内を確かめ、公開されていればすぐ適用したい。適用まではインターネットから遮断し、侵害の痕跡を調べる。バージョン24以前には修正が提供されないため、26系への移行が必要になる。

🔗 [Frequently asked questions about PaperCut NG/MF zero-day vulnerabilities（Tenable）](https://www.tenable.com/blog/frequently-asked-questions-about-papercut-ngmf-zero-day-vulnerabilities)

---

## 🟠 AI Risk

### 5. 元研究者らが宣誓供述「安全基準が緩められた」　米4州のAI企業提訴で
**2026年12月28日**
ロードアイランドなど4州の司法長官がAI企業を訴えた裁判で、OpenAIやAnthropicなどに現在勤める、または今年離れた研究者7人の供述が注目されている。安全審査の回避や方針の緩和があったとの主張で、Reutersは内容を独自に検証できていない。OpenAIは一部の主張を否定し、Anthropicは拙速なリリースや安全上の不備との指摘に反論している。Metaはコメントを控えた。州側は、独立した安全確認の仕組みができるまで高度なモデルの開発と公開を差し止めるよう求めている。

🔗 [Ex-AI researchers detail safety lapses in attorneys general court filing（Reuters / Missouri Lawyers Media）](https://molawyersmedia.com/2026/12/28/ex-openai-anthropic-researchers-declarations-filed-in-state-ags-ai-suit/)

---

## 🟡 Data & Privacy

### 6. Claudeデスクトップ版に非公表の端末調査機能　Anthropicが批判を受け削除
**2026年12月25日〜28日**
開発者の解析で、WindowsとmacOS向けのClaudeアプリに、端末の識別子やセキュリティ対策の状況などを調べる暗号化モジュールが見つかった。試験では136項目の報告が作られたが、実際にAnthropicが受け取った範囲は確認されていない。同社の技術者は、不正な再販や大量アカウントを見つけるために一部の利用者で試したもので、会話は読んでいないと説明。機能は止められ、最新版から削除された。利用組織は、アプリを最新版（20.3155.2以降）に更新し、端末から外部に送る情報の扱いを確認したい。

🔗 [Anthropic removes Claude app system scanner after privacy backlash（BleepingComputer）](https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/)
🔗 [Anthropic pulls hidden scanner from Claude Desktop（Investing.com）](https://www.investing.com/news/stock-market-news/anthropic-pulls-hidden-scanner-from-claude-desktop-after-critics-call-it-spyware-5105064)

---

### 7. 英Vodafone、顧客2万5,000人未満の情報に不正アクセス　銀行口座番号も
**2026年12月22日検知・27日公表**
Vodafoneの英国の顧客で、連絡先、銀行口座番号とソートコード、カード情報の一部、最近の端末購入情報などが不正に閲覧された。PIN、パスワード、ネットバンキングのログイン情報は含まれないという。通信サービスに影響はない。対象の利用者は、口座の引き落としと、Vodafoneや銀行を装う連絡に注意したい。

🔗 [Vodafone data breach exposes banking details of some UK customers（BleepingComputer）](https://www.bleepingcomputer.com/news/security/vodafone-data-breach-exposes-banking-details-of-some-uk-customers/)

---

## 🟢 Security Governance

### 8. 【続報】中国のAI法草案は6章81条　重要なAIに特別規定、法的責任も
**2026年12月28日**
全人代常務委員会が初審議を始めた草案は、分類と等級に応じた規制、「重要なAI」への特別規定、ライフサイクル全体の安全リスク対策、安全義務を怠った場合の法的責任を柱とする。条文は公表されておらず、「重要なAI」の定義、罰則の水準、域外適用の有無は分からない。初審議の段階で、成立はしていない。中国でAIを提供・利用する企業は、意見募集の開始を待って影響を確認したい。

🔗 [Draft AI Law Submitted for First Review（PANews / 新華社）](https://panews.io/articles/01a2ba6a-d90c-7320-89d1-133fe54c0814)
🔗 [China Unveils First Comprehensive AI Law Draft（VLSI Korea）](https://www.vlsi.kr/en/china-ai-law-draft-81-articles-flash-en/)

---

### 9. 年末年始の「予防停止」が広がる　ソフトバンク、電力各社、自治体など
**2026年12月27日〜28日**
長期休暇中は対応が遅れやすいため、不正アクセスに備えてサービスを一時停止する企業や自治体が相次いでいる。ソフトバンクは一部の法人向けサイトを12月29日〜1月3日、東京電力パワーグリッドは6つのウェブ受付を12月28日〜1月5日に止める。ほかの電力会社、クオカード、自治体の議会中継や会議録検索なども対象。止めない組織も、休暇中の緊急連絡先と、サービスを遮断する判断者を今日中に決めておきたい。

🔗 [年末年始に“予防的サービス停止”相次ぐ（TBS NEWS DIG配信）](https://news.cube-soft.jp/article/4127420)
🔗 [年末年始サービス予防停止相次ぐ（中日新聞 / 共同通信）](https://www.chunichi.co.jp/article/1358961)

---

## 🟣 Crypto Currency

### 10. Bitget Walletを装う偽のAIツール4種、PyPIに登録　秘密鍵を狙う
**2026年12月25日登録・28日Bitget声明**
Pythonの配布サイトPyPIに、Bitget WalletのAIエージェント向けツールを装う4パッケージが約14分で相次いで登録された。秘密鍵や復元フレーズを抜き取り、送金先を攻撃者の口座にすり替える仕組み。Bitgetは、PyPIでは一切公開しておらず、公式アプリやシステムに影響はないと説明した。導入した場合は削除し、新しい鍵を作って資産を移したい。

🔗 [Bitget Wallet denies breach, flags fake AI tools（Crypto Briefing）](https://cryptobriefing.com/bitget-wallet-denies-breach-fake-ai-tools/)

---

## 📊 今日のカテゴリ別注目度

| カテゴリ | 注目度 | 主なキーワード |
|----------|--------|----------------|
| Cyber Security | 🔴🔴🔴🔴 | Halo2Shell、アジアの銀行、ショップサーブ、PaperCut |
| AI Risk | 🟠 | 宣誓供述、州司法長官の訴訟 |
| Data & Privacy | 🟡🟡 | Umber Finch、Vodafone |
| Security Governance | 🟢🟢 | 中国AI法草案、予防停止 |
| Crypto Currency | 🟣 | Bitget Wallet、偽パッケージ |

---

*次回配信予定：2026年12月30日（水） | 収集ソース：Huntress、BleepingComputer、Cointelegraph、ネットショップ担当者フォーラム、Tenable、Missouri Lawyers Media、Investing.com、PANews、VLSI Korea、TBS NEWS DIG、中日新聞、Crypto Briefing、xAI Grok API*
