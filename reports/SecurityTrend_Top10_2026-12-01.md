# セキュリティトレンド Top 10 ニュース
**配信日：2026年12月1日（火）**

> ⚠️ この記事はClaude AIとxAI Grok API（話題性分析）を組み合わせて収集・編集したものです。情報の正確性については各ソースをご確認ください。

---

## 🔥 今日のトレンドワード Top 5

| # | トレンドワード | 解説 |
|---|--------------|------|
| 1 | **Pace the Frontier（RSI速度制限）** | AnthropicのAmodei CEOが発表したエッセイ。次期モデルの事前学習を少なくとも6週間延期し、AIが後継モデル開発を手伝う「再帰的自己改善（RSI）」に待機期間を設ける構想。 |
| 2 | **AI支援型攻撃** | 英DWP、College Boardと、攻撃者がAIツールを使った侵害が公的機関・大組織で相次いで確認された。防御側の検知・修正の速度が追いつくかが焦点。 |
| 3 | **コントロールプレーン侵害** | 米空軍Cloud Oneで、攻撃者がソフトウェア脆弱性を突いてクラウド基盤の管理層に到達したと報じられた。個別アプリではなく基盤そのものが狙われた。 |
| 4 | **CVE-2026-125812（WP Rocket）** | WordPressの人気キャッシュプラグインの未認証RCE（CVSS 9.8）。修正版公開から6日で悪用が始まり、数万件の攻撃試行が観測された。 |
| 5 | **ログイン情報1,021万件** | タワーレコード オンラインの不正アクセスで流出したログイン情報の件数。退会後3年以内の元会員も含まれ、国内EC史上でも最大級の規模。 |

---

## 🔴 Cyber Security

### 1. 米空軍の主力クラウド「Cloud One」侵害の続報：脆弱性経由で制御プレーンに到達、Cyber Commandが被害評価
**2026年11月30日（初報11月27日）**
Reutersによると、システム更新作業中にこの1か月ほどの間で侵入が見つかった。攻撃者はソフトウェアの脆弱性を突き、クラウドの制御プレーンにまで到達したとされる。業務アプリの移行は止まり、稼働中アプリの更新も凍結され、一部ユーザーの管理者権限が剥奪された。Cloud OneはMicrosoft・Amazon・Oracle・Alphabetのクラウドを束ねる2017年からの基盤で、人事・給与・兵站などのデータを扱う。悪用された脆弱性やデータ窃取の有無はまだ分かっていない。米政府はFBIでの2件や財務省へのハッキングなど、少なくとも6件の別インシデントにも並行して対応している。

🔗 [Hackers Breach Air Force Flagship Cloud One Computing Platform (Insurance Journal / Reuters)](https://www.insurancejournal.com/news/national/2026/11/30/893864.htm)
🔗 [Hackers breach US Air Force flagship Cloud One computing platform (Air Force Times)](https://www.airforcetimes.com/news/your-air-force/2026/11/27/hackers-breach-us-air-force-flagship-cloud-one-computing-platform/)

---

### 2. 英労働年金省（DWP）への攻撃、首相が「AIツールが使われた」と言及、年金・給付ポータルの停止続く
**2026年11月30日（続報）**
DWPは11月28日、不正アクセスの試みを受けて、国家年金・ユニバーサルクレジット・PIPのオンラインポータルを停止したと公表した。その後、首相が攻撃にAIツールが使われたとの見方を示した。DWPは1日約250万件の定期給付を処理しており、支払い自体は継続している。ただし公開サービスの復旧時期は未定だ。NCSCと政府サイバー調整センターが対応にあたり、個人情報流出の証拠は見つかっていない。当局は便乗フィッシングに注意するよう呼びかけている。

🔗 [UK DWP Cyberattack Disrupts Pension and Benefits Portals (eSecurity Planet)](https://www.esecurityplanet.com/threats/news-uk-emea-dwp-pension-benefits-cyberattack/)
🔗 [Cyber attack on DWP services likely carried out by 'AI tools' (LBC)](https://www.lbc.co.uk/article/cyber-attack-dwp-used-ai-tools-5HjdnkS_2/)
🔗 [UK prime minister says AI tools enabled cyber attack on pensions and benefits services (Crypto Briefing)](https://cryptobriefing.com/uk-pm-ai-enabled-cyber-attack-dwp/)

---

### 3. WordPressプラグイン「WP Rocket」の未認証RCE（CVE-2026-125812）が実悪用、修正版3.24.2へ即時更新を
**2026年11月29日**
パストラバーサルを起点に、認証なしでPHPコードを書き込んで実行できる脆弱性（CVSS 9.8）。対象はWP Rocket 3.15〜3.24.1で、「CSS背景画像のLazyLoad」または「Google Fontsのセルフホスト」が有効な場合に限られる（どちらも既定では無効）。修正版3.24.2は11月19日に公開されたが、11月25日には悪用が始まった。Patchstackは26日だけで数万件の攻撃試行を遮断した。更新できない場合は両機能を無効にし、wp-media-*.phpのような不審ファイルが置かれていないか確認する必要がある。見つかったサイトは全面侵害として扱うべきだ。

🔗 [CVE-2026-125812: WP Rocket RCE Actively Exploited, Patch Now (SecurityOnline)](https://securityonline.info/wp-rocket-rce-cve-2026-125812-exploited/)
🔗 [Hackers Exploit WP Rocket Flaw to Run Malicious Code on WordPress Sites Without Logging In (Cyber Security News)](https://cybersecuritynews.com/hackers-exploit-wp-rocket-flaw/)

---

## 🟠 AI Risk

### 4. Anthropic、次期フロンティアモデルの事前学習を少なくとも6週間延期、RSIに14日間の待機期間を試行
**2026年11月30日**
Dario Amodei CEOはエッセイ「We Must Pace the Frontier, Part 2」で、次期モデルの事前学習を11月から2027年1月以降へ延期すると発表した。目的は、モデル重みの保護とアライメントの強化だ。同社は、新しいフロンティアモデルを後継モデルの開発に使う前に14日間待つ運用を試す。さらに100人以上を能力開発から安全・セキュリティ部門へ移す。社内では1万8,000件超のセキュリティ課題を修正済みだという。延期は特定のインシデントへの対応ではなく予防措置と説明され、基準を満たさなければ1月以降もさらに延びる。11月19日のNasdaq上場後初の大きな判断で、株価は寄り付きで約7%上昇した。

🔗 [Anthropic Delays Its Next AI Model's Training, Puts Speed Limit on Self-Improving AI (Decrypt)](https://decrypt.co/384274/anthropic-delays-next-ai-models-training-puts-speed-limit-self-improving-ai)
🔗 [Anthropic hits pause on the release of its next AI model, but its shares jump on the news (Fortune)](https://fortune.com/2026/11/30/anthropic-delays-next-ai-model-safety-shares-rise-dario-amodei/)

---

### 5. ARTEXの拡散とMCPサーバーの相次ぐ修正：AIエージェント基盤がサプライチェーンの新たな弱点に
**2026年11月30日（11月23〜29日の週次まとめ）**
Microsoftによると、4つの国家支援グループがオープンソースの侵入フレームワーク「ARTEX」を自らのツール群に組み込んだ。mcp-server-gitは11月18日の修正後もGit LFS経由で任意プログラムを起動できる経路が残っており、11月27日のリリースで塞がれた。DBHub（9.8、修正未確認）やLM Studio（9.8、0.4.16で修正）などでも重大な欠陥が報告されている。Hugging Faceはトロイの木馬が仕込まれたGGUFモデル5件（計2,428ダウンロード）を削除したが、同じものがOllamaのライブラリにまだ残っていたという。

🔗 [AI Security This Week: ARTEX Spreads, MCP Servers Patch Again (Nov 23 to 29, 2026) (i10x)](https://i10x.ai/news/ai-security-this-week-artex-mcp-cves-nov-23-29-2026)

---

## 🟡 Data & Privacy

### 6. タワーレコード オンラインに不正アクセス、ログイン情報1,021万件・配送先77万件が流出
**2026年11月21日公表（続報11月24日）**
11月19日に不正アクセスが確認され、ECサイトは緊急メンテナンスで停止した。流出したのは、メールアドレス・会員ID・パスワードハッシュからなるログイン情報1,021万4,652件、氏名・生年月日・性別などの会員情報278万4,514件、住所・電話番号を含む配送先情報77万6,953件だ。退会から3年以内の元会員も対象に含まれる。クレジットカード情報は含まれていない。同社はメールで本人に通知しており、同じパスワードを使い回しているサービスの変更とフィッシングへの注意を呼びかけている。

🔗 [タワレコに不正アクセスで1021万件漏えい 77万件は住所も (Impress Watch)](https://www.watch.impress.co.jp/docs/news/2158821.html)
🔗 [タワーレコード 不正アクセスで約1100万件の個人情報流出 (NHK)](https://news.web.nhk/newsweb/na/nd-20261122de79936)

---

### 7. College Board侵害、学資援助申請「CSS Profile」が停止したまま12月1日の締切を迎える
**2026年11月28〜30日**
SAT・APを運営するCollege Boardによると、攻撃者はAIツールで専門家向けアカウント登録ページの欠陥を見つけ、アカウント作成システムとCSS Profileに侵入した。氏名・メールアドレスが流出し、一部アカウントではパスワードリセットが実行された。財務援助情報を預かる外部委託先でも、関連するとみられる別の侵害が起きている。新規登録とCSS Profileは停止中だ。CSS Profileは年140億ドル超の非連邦奨学金への入口で、最も早い締切は12月1日、12月5日のSATにも影響が及ぶ。テストスコアのデータベースへの不正アクセスは確認されていない。

🔗 [College Board data breach: AI hack hits CSS Profile accounts (Washington Examiner)](https://www.washingtonexaminer.com/policy/education/4816974/college-board-investigate-ai-cyberattack/)
🔗 [Nonprofit that runs SAT says some student accounts were hacked (PBS NewsHour)](https://www.pbs.org/newshour/education/nonprofit-that-runs-sat-says-some-student-accounts-were-hacked)

---

### 8. 1Passwordのバックエンド侵害、流出した氏名・メールを悪用したフィッシングに警戒
**2026年11月25日公表（続報11月27〜30日）**
攻撃者は従業員のGitHubアカウントを乗っ取り、バックエンドシステムに入り込んだ。一部顧客の氏名・メールアドレス・アカウントのメタデータが複製された。Vaultの中身や秘密鍵にはアクセスされておらず、ゼロ知識設計は守られたと同社は説明している。ただ、パスワード管理大手の顧客リストが流出したことで、本物そっくりの「1Password」を名乗るフィッシングが増えるおそれがある。11月にはpCloud Passも侵害を公表しており、パスワード管理サービスを狙う攻撃が続いている。

🔗 [Update on a security incident involving 1Password's backend systems (1Password)](https://1password.com/blog/update-on-nov-2026-security-incident)
🔗 [1Password breached through hijacked employee GitHub account (Help Net Security)](https://www.helpnetsecurity.com/2026/11/26/1password-breach-github-customer-records/)

---

## 🟢 Security Governance

### 9. Amodei氏、フロンティアAI規制の5原則を議会に提案、RSIに60〜90日の「速度制限」を
**2026年11月30日〜12月1日**
自社の延期とあわせ、Amodei氏は立法化を求める5つの柱を示した。①リスク評価の義務化、②外部による試験・監査の義務化、③評価担当者の常駐、④再帰的自己改善に業界共通で60〜90日の待機期間を設けること、⑤閾値を超える学習や展開を止められる権限を持つ機関の設置、である。一社の自主規制から、政府が最低要件を定める方向へ議論を進めたい考えだ。一方、X上では「上場直後のポジショニングではないか」と動機を疑う声も出ている。延期や人員配置などの数字はいずれも同社の自己申告で、独立した検証はまだない。

🔗 [Anthropic delays its next model and asks Congress for an AI speed limit (The Next Web)](https://thenextweb.com/news/anthropic-next-model-delay-amodei-speed-limit-congress)
🔗 [Amodei delays Anthropic's next model, proposes AI law (Sulat)](https://news.sulat.com/2026/12/01/amodei-pace-frontier-part-2/)

---

## 🟣 Crypto Currency

### 10. 11月の暗号資産被害を集計、ハッキングだけで47件・1億300万ドル超、詐欺込みでは約2.66億ドル
**2026年11月30日**
CryptoTimesの集計では、11月は取引所・DeFi・ブリッジに対する47件以上の攻撃で1億300万ドル超が失われた。主な事案は、ブラジルの取引所Mercado Bitcoin（約4,000万ドル）、Chainflip（約1,200万ドル）、Wagyu（約1,350万ドル）、POTS Money（約572万ドル）など。原因の多くは鍵の漏洩、特権アカウントの悪用、ブリッジやサードパーティ製ライブラリの欠陥だった。CertiKはフィッシングなどの詐欺被害も含めて、11月の損失を約2億6,580万ドルと集計している。集計範囲で数字が大きく異なるため、比べる際は注意が必要だ。

🔗 [Crypto Hacks in November 2026: Over $103M Lost in 47 Attacks Across Exchanges, DeFi and Bridges (CryptoTimes)](https://www.cryptotimes.io/2026/11/30/crypto-hacks-in-november-2026-over-103m-lost-in-47-attacks-across-exchanges-defi-and-bridges/)
🔗 [Crypto Security Losses Reached $265.8 Million in November (TokenPost)](https://tokenpost.com/news/technology/65144)

---

## 📊 今日のカテゴリ別注目度

| カテゴリ | 注目度 | 主なキーワード |
|----------|--------|----------------|
| Cyber Security | 🔴🔴🔴 | Cloud One、制御プレーン、DWP、WP Rocket、CVE-2026-125812 |
| AI Risk | 🟠🟠 | Anthropic延期、RSI待機期間、ARTEX、MCPサーバー脆弱性 |
| Data & Privacy | 🟡🟡🟡 | タワーレコード1,021万件、College Board、CSS Profile、1Password |
| Security Governance | 🟢 | フロンティアAI規制5原則、60〜90日速度制限、外部監査義務化 |
| Crypto Currency | 🟣 | 11月被害集計、Mercado Bitcoin、POTS Money、鍵漏洩 |

---

*次回配信予定：2026年12月2日（水） | 収集ソース：Reuters、Insurance Journal、Air Force Times、eSecurity Planet、LBC、SecurityOnline、Decrypt、Fortune、The Next Web、i10x、Impress Watch、NHK、Washington Examiner、PBS、1Password、Help Net Security、CryptoTimes、TokenPost、xAI Grok API*
