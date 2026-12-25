# セキュリティトレンド Top 10 ニュース
**配信日：2026年12月26日（土）**

> ⚠️ この記事はClaude AIとxAI Grok API（話題性分析）を組み合わせて収集・編集したものです。情報の正確性については各ソースをご確認ください。

---

## 🔥 今日のトレンドワード Top 5

| # | トレンドワード | 解説 |
|---|--------------|------|
| 1 | **マイナポータル30万人** | 12月19日から止まっている電子申請で、約30万人分の漏えいの可能性が判明した。申請を途中でやめた人の入力データも対象に含まれうる。 |
| 2 | **入金処理のバグ** | Coinbaseはクリスマス当日、入金処理の欠陥を突かれて自社資金を盗まれた。分析会社の推計は約8,560万ドルだが、同社は「少額」とするのみで金額を示していない。 |
| 3 | **anacronのバックドア** | Linuxの定期実行ツールに、管理者権限で動く裏口が約1年潜んでいた。Ubuntu 26.10などが対象で、LTS版とDebian安定版は影響を受けない。 |
| 4 | **国内間の通信** | 政府は、サイバー攻撃の監視対象に国内どうしの通信を加えるかを検討している。首相は来年の通常国会での法改正を目指す考えを示した。 |
| 5 | **PentestCode** | オープンソースのAI侵入テストツール。約38時間で5つのダウンロードサイトのリンクがマルウェアに差し替えられた。 |

---

## 🔴 Cyber Security

### 1. Linuxの「anacron」に約1年潜んだバックドア　Ubuntu 26.10に標準搭載、LTS版は影響なし
**2026年12月24日〜25日**
Googleのセキュリティチームは、定期処理ツールanacronのDebian版パッケージに、バックドア（CVE-2026-159651、CVSS 7.0）が仕込まれていたと公表した。/tmpに置かれた特定のファイルを、管理者（root）権限で実行する仕組みになっている。2025年12月に「スクリプトの検証機能」を追加する変更に紛れて入り、約1年見つからなかった。対象はバージョン2.3-46〜2.3-53で、Ubuntu 26.10、Debianのテスト版と不安定版、Kali Linuxなどに含まれる。Debian 12／13とUbuntu 26.04以前のLTS版は影響を受けない。悪用にはその機器に入り込んでいる必要があり、実際の悪用は報告されていない。誰が仕込んだかも分かっていない。Debianは2.3-53.1で修正し、Ubuntu 26.10にも修正版の2.3-50ubuntu1.1が出たと報じられている。開発者のPCやCI環境を含めてバージョンを確認したい。痕跡のファイルは消せるため、見つからなくても安全とは言い切れない。

🔗 [Anacron Backdoor in Debian and Ubuntu Can Run Code as Root（SecurityOnline）](https://securityonline.info/anacron-backdoor-debian-ubuntu/)
🔗 [A backdoor sat in Linux's anacron for a year, and Ubuntu 26.10 shipped with it（TheTechBag）](https://www.thetechbag.com/blog/anacron-backdoor-linux-ubuntu-26-10-one-year)
🔗 [Anacron Backdoor: Hidden Linux Root Backdoor Lurked 1 Year（The CyberSec Guru）](https://thecybersecguru.com/news/anacron-backdoor-cve-2026-159651)

---

### 2. ScyllaDB Cloudに侵入、11社のデータベースが閲覧される　入口は公開状態の社内ツール
**2026年12月16日〜24日**
データベースのクラウドサービスScyllaDB Cloudが12月16日から19日にかけて侵入され、11の顧客が影響を受けた。攻撃者は、インターネットから見える状態だった社内のビルド監視ツールのゼロデイを突き、開発基盤Jenkinsの管理者トークンを入手した。そこに保管されていた認証情報を使い、17時間以内に本番の管理環境へ到達して、顧客データベースのパスワードや非公開のソースコードを得ていた。一部の顧客ではデータの持ち出しも観測された。同社は18日に気づいて遮断したが、無効にし忘れた認証情報を使って19日に再び侵入されている。データの改ざんや、配布ファイルへの影響は確認されていない。利用企業は、すべてのデータベースの認証情報を交換し、12月16日以降の利用履歴、見覚えのない接続許可IPやユーザーを確認したい。

🔗 [ScyllaDB Cloud Breach Exposes Customer Data and Source Code（SecurityWeek）](https://www.securityweek.com/scylladb-cloud-breach-exposes-customer-data-and-source-code/)
🔗 [ScyllaDB Cloud Breach Exposes Customer Data and Source Code（BreachNews）](https://breachnews.com/breaches/scylladb-cloud-breach-exposes-customer-data-and-source-code/)

---

### 3. 【続報】PaperCutのゼロデイ、修正版は29日午前8時　発見のきっかけはAnthropicによる不審な活動の検知
**2026年12月24日〜25日**
昨日お伝えした印刷管理ソフトPaperCut NG/MFへの攻撃は、Anthropicの研究者が自社の検知の仕組みで不審な活動に気づき、Claudeも使って攻撃手順を再現したうえで、PaperCutに報告したものだと分かった。修正版の26.0.8と25.0.15は、予定どおり日本時間12月29日午前8時に公開される。最新の26.0.7と25.0.14も更新が必要で、24以前には修正が提供されない。それまでは、ファイアウォールでインターネットからの接続を遮断する。リバースプロキシを挟むだけ、ポート番号を変えるだけでは防げない。確認したいのは、見覚えのない管理者、`server/lib-ext/`フォルダーの不審なファイル、欠けたり途切れたりした`server.log`の3点。年末の当番表に、29日朝の更新作業を入れておきたい。

🔗 [PaperCut Warns of AI-Assisted Zero-Day Attacks on Internet-Facing NG and MF Servers（BreachNews）](https://breachnews.com/cyber-attacks/papercut-ng-mf-ai-assisted-zero-day-attacks/)
🔗 [Frequently asked questions about PaperCut NG/MF zero-day vulnerabilities（Tenable / Security Boulevard）](https://securityboulevard.com/2026/12/frequently-asked-questions-about-papercut-ng-mf-zero-day-vulnerabilities/)

---

## 🟠 AI Risk

### 4. AIエージェントが約38時間で5つのダウンロードサイトを改ざん　消しても元に戻す仕掛けも
**2026年12月20日〜22日**
セキュリティ企業Censysは、ロシア語を使う攻撃者が、オープンソースのAI侵入テストツール「PentestCode」で5つのサイトのダウンロードリンクをマルウェアに差し替えたと発表した。公開状態だった攻撃者のサーバーに、作業記録が残っていた。被害を受けたのはVimm's Lair、MyRealGames、Ziperto、Windows10Download、ETS2World。攻撃者は短い指示を出すだけで、AIがサイトごとに違う侵入口を見つけていた。Vimm's Lairでは、管理者が直しても改ざんを復元する仕掛けがデータベースに組み込まれた。配られたのは、Windowsを遠隔操作するマルウェアを入れるプログラム。標的リストには36のサイトがあり、感染者数は分かっていない。12月20日以降にこれらのサイトから入手したファイルは実行せず、Microsoft Defenderに見覚えのない除外設定がないかを確認したい。

🔗 [Censys: Russian-language operator used an AI pentest agent to swap downloads on five sites（Forethreat）](https://forethreat.com/news/censys-pentestcode-ai-agent-download-hijacks-dec-2026/)
🔗 [AI-Powered Hackers Compromise ROM and Game Mod Download Sites to Distribute Malware（GBHackers）](https://gbhackers.com/malicious-game-mods/)

---

## 🟡 Data & Privacy

### 5. 【続報】マイナポータル、約30万人分が漏えいの可能性　マイナンバー約9,000人分、途中でやめた申請も対象に
**2026年12月25日**
デジタル庁は、マイナポータルの電子申請システムなどへの不正アクセスで、約30万人分の個人情報が漏えいした可能性があると発表した。ほぼ全員が氏名や住所などを含み、約9,000人分にはマイナンバー、約1万1,000人分には口座番号も含まれる。メールアドレスと電話番号は集計中で、件数は変わる可能性がある。主な対象は、申請を最後まで終えずに中断したデータとされる。侵入の手口は公表されていない。マイナンバーカードやマイナ保険証は引き続き使える。引っ越しやパスポートなどの電子申請は止まったままで、復旧は2027年1月の早い時期を目指す。対象者には順次通知するが、現時点で自分が対象かを調べる方法はない。通知を装う偽メールに備え、リンクは開かず、公式サイトを自分で開いて確認したい。

🔗 [「マイナポータル」への不正アクセス、約30万人の個人情報漏えいの可能性（ケータイ Watch）](https://k-tai.watch.impress.co.jp/docs/news/2168134.html)
🔗 [マイナンバー含む30万人分情報漏洩か　マイナポータル不正アクセス（日本経済新聞）](https://www.nikkei.com/article/DGXZQOUA253Z60V21C26A2000000/)
🔗 [マイナポータル不正アクセス、30万人分漏えいか　途中でやめた申請も対象に（coki）](https://coki.jp/article/column/104491/)

---

### 6. アイリスプラザは最大約875万人に拡大、東北電気保安協会は最大600万件　国内で大規模な漏えいのおそれ
**2026年12月23日〜25日**
アイリスオーヤマグループの通販サイト「アイリスプラザ」は、10月に判明した不正アクセスの影響が、最大約770万人から約875万人に広がったと発表した。レビュー投稿機能の欠陥を突かれ、不審なファイルを置かれていた。会員は氏名、住所、生年月日、パスワードなどが対象で、会員登録せずに買い物をした約290万人も含まれる。カード情報は対象外としている。東北電気保安協会は、12月20日にサーバーへの不審な通信を検知し、東北6県と新潟県の家庭の漏電調査に使う顧客情報、最大600万件が漏えいした可能性があると公表した。項目はお客さま番号、氏名、住所。どちらも実際の漏えいは確定していない。アイリスプラザと同じパスワードを使っているサービスでは変更し、東北と新潟では電気の点検を装う電話や訪問に注意したい。

🔗 [アイリスプラザ、漏えいの可能性が最大約875万人に拡大（サイバーセキュリティ.com）](https://cybersecurity-jp.com/news/121625)
🔗 [東北電気保安協会、家庭の漏電調査用の顧客情報 最大600万件が漏えいの可能性（テクノエッジ）](https://www.techno-edge.net/article/2026/12/24/6131.html)
🔗 [最大600万件の顧客情報漏えいか　東北電気保安協会のサーバーに不正アクセス（青森放送 / Yahoo!ニュース）](https://news.yahoo.co.jp/articles/86405af54f96680dcac9c2b79310d1dfbf954144)

---

### 7. 韓国税関の旅行者向け申告サイトに不正アクセス、約86万人分が流出か　当局はAIの使用を疑う
**2026年12月22日〜25日**
韓国の関税庁は、入国時の携帯品をオンラインで申告するサイトが不正アクセスを受け、約86万人の個人情報が流出した可能性があると発表した。対象は約5年分で、氏名、生年月日、旅券番号の先頭3桁、同行した家族の人数などが含まれる。12月22日に異常なアクセスを検知して遮断し、25日に対象者へカカオトークで通知した。同庁はAIを使った攻撃とみているが、手口や被害の全容は調査中。韓国に入国する人が使うサイトのため、日本からの旅行者が含まれる可能性もあるが、国籍別の内訳は報じられていない。過去5年に韓国への入国でオンライン申告を使った人は、税関や航空会社をかたる連絡に注意したい。

🔗 [Data of 860,000 people may have been exposed in AI-assisted hack of Korea customs declaration site（The Korea Times）](https://www.koreatimes.co.kr/economy/20261225/data-of-860000-people-may-have-been-exposed-in-ai-assisted-hack-of-s-korea-customs-declaration-site)
🔗 [South Korea customs says suspected AI hack leaked personal data（Investing.com）](https://www.investing.com/news/economy-news/south-korea-customs-says-suspected-ai-hack-leaked-personal-data-5104080)

---

### 8. オランダの裁判所、Metaのスマートグラスに販売停止命令　住民の映像をAI学習に使うことも禁止
**2026年12月24日**
アムステルダム地裁は、カメラ付きスマートグラスの販売を国内で直ちに停止するようMetaに命じた。消費者団体やデジタル権利団体の訴えによる仮の判断で、普通の眼鏡と見分けにくく、録画中を示すランプも不十分なため、気づかれない撮影で「大規模かつ構造的な」プライバシー侵害を招きうるとした。使う人だけでなく、製品を売るMetaにも周囲の人を守る責任があると認めた点が重い。オランダに住む人の映像などをAIの学習に使うことも禁じた。従わない場合、1月18日から1日10万ユーロ、最大1,000万ユーロの制裁金が科される。Metaは、製品の仕組みを誤って評価しているとして控訴する方針。カメラ付きの端末を扱う企業は、写り込む第三者への配慮を設計の段階から求められそうだ。

🔗 [Dutch court orders immediate ban on sale of Meta glasses in the Netherlands over privacy concerns（PBS / AP）](https://www.pbs.org/newshour/world/dutch-court-orders-immediate-ban-on-sale-of-meta-glasses-in-the-netherlands-over-privacy-concerns)
🔗 [Dutch court orders Meta to halt sales of smart glasses over privacy fears（Al Jazeera）](https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears)

---

## 🟢 Security Governance

### 9. 高市首相、「能動的サイバー防御」の法改正を来年の通常国会で目指す　国内間の通信も監視対象に加えるか検討
**2026年12月25日**
高市首相はサイバーセキュリティ戦略本部で、「能動的サイバー防御」の関連法改正に向けた検討を古川サイバー安全保障担当相に指示した。来年の通常国会での改正を目指す。不正アクセスの急増を受け、政府の情報収集能力を強めるのが狙い。今の制度で政府が分析できるのは、日本を経由する外国間の通信と、国外と国内の間の通信に限られる。国内どうしの通信も対象に加えるかが焦点で、22日に初会合を開いた有識者会議が検討している。通信の秘密との両立が論点になる。同じ日にはマイナポータルの漏えいに加え、国土交通省も、職員のメールの一部が第三者に閲覧され、個人情報が漏えいした可能性があると発表した。通信事業者や重要インフラ企業は、協力や報告の義務が変わる可能性を見込んでおきたい。

🔗 [サイバー防御へ法改正検討　首相、国内通信監視念頭（共同通信 / 東京新聞）](https://www.tokyo-np.co.jp/article/537480)
🔗 [「能動的サイバー防御」来年の通常国会に改正案提出へ　高市首相「喫緊の課題」と検討指示（産経新聞 / Yahoo!ニュース）](https://news.yahoo.co.jp/articles/43b6d5d9ffeeb268fb3b2bd6ff771d9990d01043)
🔗 [国土交通省のメールシステムに不正アクセス　個人情報漏えいの可能性（アクト）](https://act1.co.jp/2026-12-25-10/)

---

## 🟣 Crypto Currency

### 10. Coinbase、クリスマスに入金処理のバグを突かれ自社資金が流出　推計約8,560万ドル、顧客資産に影響なし
**2026年12月25日**
米暗号資産取引所最大手のCoinbaseは、入金処理の欠陥を悪用され、会社の資金を盗まれたと発表した。欠陥は修正済みで、顧客の資産や口座、業務に影響はないとしている。同社は被害を「少額」と説明し、金額を示していない。一方、分析会社Lookonchainは約8,560万ドルと推計しており、多くはステーブルコインのUSDCで引き出され、ETHとDAIに替えられた。欠陥の詳しい内容や攻撃者、回収できた額は分かっていない。Chainalysisによると、取引所などからの2026年の盗難額はこの件を含めて89億6,000万ドルを超え、2025年の3倍以上になった。約7割を10月のBinanceの事件が占める。秘密鍵が盗まれなくても、入金を帳簿に反映する処理の誤りだけで資金は流出する。利用者は、返金や補償を名乗る偽の連絡に注意したい。

🔗 [Coinbase suffers $85 million Christmas Day exploit as crypto thefts approach $9 billion in 2026（CryptoSlate）](https://cryptoslate.com/coinbase-suffers-85-million-christmas-day-exploit-as-crypto-thefts-approach-9-billion-in-2026/)
🔗 [Coinbase confirms exploit on Christmas, says user funds safe（Cointelegraph / TradingView）](https://www.tradingview.com/news/cointelegraph:67097f57a094b:0-coinbase-confirms-exploit-on-christmas-says-user-funds-safe/)

---

## 📊 今日のカテゴリ別注目度

| カテゴリ | 注目度 | 主なキーワード |
|----------|--------|----------------|
| Cyber Security | 🔴🔴🔴 | anacron、Ubuntu 26.10、ScyllaDB Cloud、PaperCut |
| AI Risk | 🟠 | PentestCode、AIエージェント、ダウンロードサイト改ざん |
| Data & Privacy | 🟡🟡🟡🟡 | マイナポータル、アイリスプラザ、東北電気保安協会、韓国税関、Metaスマートグラス |
| Security Governance | 🟢 | 能動的サイバー防御、国内間通信、国土交通省 |
| Crypto Currency | 🟣 | Coinbase、入金処理のバグ、Chainalysis |

---

*次回配信予定：2026年12月27日（日） | 収集ソース：SecurityOnline、TheTechBag、The CyberSec Guru、SecurityWeek、BreachNews、Tenable（Security Boulevard）、Forethreat、GBHackers、ケータイ Watch、日本経済新聞、coki、サイバーセキュリティ.com、テクノエッジ、青森放送、The Korea Times、Investing.com、PBS（AP）、Al Jazeera、東京新聞（共同通信）、産経新聞、アクト、CryptoSlate、Cointelegraph、xAI Grok API*
