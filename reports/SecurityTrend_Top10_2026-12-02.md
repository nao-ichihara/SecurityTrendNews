# セキュリティトレンド Top 10 ニュース
**配信日：2026年12月2日（水）**

> ⚠️ この記事はClaude AIとxAI Grok API（話題性分析）を組み合わせて収集・編集したものです。情報の正確性については各ソースをご確認ください。

---

## 🔥 今日のトレンドワード Top 5

| # | トレンドワード | 解説 |
|---|--------------|------|
| 1 | **エージェント型攻撃フレームワーク（AOF）** | ARTEX、Cairn、PentAGI、HexStrikeなど、LLMが偵察から侵入までを自律的に進める攻撃ツール群。CISAが米政府・重要インフラで「多数」の事案を確認したと警告した。 |
| 2 | **AI支援型侵入の同時多発** | 米国、カナダ（NEXCOL）、スイス、英国、欧州委員会で、AIツールを使った侵入の公表が同じ週に相次いだ。国家レベルで「実害フェーズ」に入ったとの見方が広がっている。 |
| 3 | **Countershift** | FBIが11月30日に始めた90日間の防御キャンペーン。ARTEX型の高速攻撃（標的選定から特権取得まで3時間未満）に備え、6つの防御テーマを示している。 |
| 4 | **構造化格子（Module-LWE）への量子攻撃** | Anthropicの未公開Claudeモデルが、ML-KEM／ML-DSAの数学的基盤に理論的な量子攻撃を見つけた。実用性は「天文学的に」遠いが、PQCの長期的な安全性の議論が再燃している。 |
| 5 | **ハッキング被害＞オンチェーン収益** | 2026年の暗号資産ハッキング被害は累計87億ドルに達した。オンチェーン収益の推計56億ドルを、2020年以来初めて上回る見通しだ。 |

---

## 🔴 Cyber Security

### 1. CISA、エージェント型AI攻撃フレームワークによる米政府・重要インフラへの「多数」の侵入を警告
**2026年12月1日（アラートは11月30日付）**
CISAは11月中、連邦民生機関、州・地方政府、重要インフラを狙ったエージェント型攻撃フレームワーク（AOF）による事案を「多数観測し対応した」と警告した。名前が挙がったのはARTEX、Cairn、PentAGI、HexStrike、Cyber Strike AIだ。FBIによると、ARTEXを使った攻撃では標的選定から特権取得まで3時間かからなかった事例がある。MicrosoftはARTEXの利用をStorm-0940やSalt Typhoonと結び付けている。CISAが勧告したのは、インターネットに露出した資産の削減、高リスク脆弱性からの優先的なパッチ適用、フィッシング耐性MFA、ネットワーク分離、最小権限の徹底だ。

🔗 [CISA warns of 'numerous' AI attacks on US government, critical infrastructure systems (The Register)](https://www.theregister.com/security/2026/12/01/cisa-warns-of-numerous-ai-attacks-on-us-government-critical-infrastructure-systems/5313752)
🔗 [CISA Urges Agencies to Patch as AI Agents Speed Up Attacks (Hackread)](https://hackread.com/cisa-urges-agencies-patch-ai-agents-speed-up-attacks/)

---

### 2. カナダ政府、軍事輸出許可システム「NEXCOL」の侵害を公表、AI支援の侵入を疑う
**2026年12月1日**
Global Affairs Canadaの輸出管理システムNEXCOLが侵害され、一時停止した（その後、週末に復旧）。連邦ネットワークでは数週間にわたって不正な活動が検知されており、政府はAIを使った攻撃ツールの関与を疑っている。データへのアクセス有無や攻撃者、他システムへの影響はまだ確認されていない。NEXCOLは2025年に5,724件の輸出許可申請を処理した重要システムだ。政府CIO室は、パッチ適用のため一部の公開ページを予防的に停止する可能性があるとしている。

🔗 [Hackers Breach Canada's Military Export Permit System in Suspected AI-Assisted Attack (The Hacker News)](https://thehackernews.com/2026/12/hackers-breach-canadas-military-export.html)
🔗 [Canadian Government Detects Suspected AI-Assisted Cyberattack (SecurityWeek)](https://www.securityweek.com/canadian-government-detects-suspected-ai-assisted-cyberattack-warns-some-services-may-go-offline/)

---

### 3. スイス連邦サイバーセキュリティ庁（BACS）、AIエージェントによる攻撃を初めて確認、5件中4件が侵害に成功
**2026年11月26日（12月1日まで続報）**
BACSは、AIエージェントを使った攻撃を5件確認し、うち4件でシステムへの侵入が成功したと公表した。Grokの分析と報道によると、成功例には電力・水道・通信といった重要インフラが含まれる。攻撃は脆弱性の探索から実行までほぼ自律的に進み、人間の介入は最小限だったという。米CISA、カナダ、英国の発表と重なり、AIエージェント型攻撃が各国で同時期に表面化した形だ。

🔗 [AI agents used in five cyber attacks, Switzerland government says (Reuters)](https://www.reuters.com/legal/litigation/ai-agents-used-five-cyber-attacks-switzerland-government-says-2026-11-26/)
🔗 [Switzerland reports successful cyberattacks by AI agents (Digital Watch)](https://dig.watch/updates/switzerland-successful-cyberattacks-ai-agents)

---

## 🟠 AI Risk

### 4. Anthropicの未公開Claude、ポスト量子暗号ML-KEM／ML-DSAの数学的基盤に理論的な量子攻撃を発見
**2026年12月1日（発表は11月30日）**
Anthropicの未公開Claudeモデルが、一部のModule-LWE／Ring-LWE問題を量子計算機上で準多項式時間で解くアルゴリズムを見つけた。Lean 4による形式証明つきの論文4本も公開された。暗号学者21人による独立レビューは、現行システムへの実用的な脅威はないと結論づけた。攻撃規模は「天文学的（galactic）」で、ML-KEM-512でも既知の攻撃より遥かにコストが高いという。それでもAnthropic自身は、構造化格子の長期的な安全性への確信が下がったと述べている。PQCへの移行は継続し、可能な限り高いセキュリティレベル、ハイブリッド方式、アルゴリズムを差し替えられる設計（暗号アジリティ）を採るよう推奨されている。

🔗 [Claude AI Finds Quantum Attack on ML-KEM and ML-DSA Math, but It Is Far From Practical (The Hacker News)](https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html)
🔗 [Anthropic's bombshell cryptography breakthrough is kind of fine, actually (MIT Technology Review)](https://www.technologyreview.com/2026/12/01/1150237/anthropics-bombshell-cryptography-breakthrough-is-kind-of-fine-actually/)
🔗 [What Anthropic's new research means for PQC (IBM Research)](https://research.ibm.com/blog/anthropic-pqc-security)

---

## 🟡 Data & Privacy

### 5. 認証なしで公開された2つのデータベースから35億件超の記録が露出、中国の国民ID約8.4億件も
**2026年11月25日〜12月1日**
研究者が、認証なしでアクセスできる2つのデータベースを見つけた。中身は約20億件のログイン情報と、約16.4億件の中国関連記録（国民ID約8.4億件、学生記録約1,100万件を含む）だ。影響は数十か国に及ぶとみられるが、第三者がダウンロードしたかどうかは分かっていない。認証情報の使い回しを狙ったクレデンシャルスタッフィング攻撃に悪用されるおそれがあり、パスワード変更とMFAの導入が推奨される。

🔗 [Two exposed databases held over 3.5 billion records (Malwarebytes)](https://www.malwarebytes.com/blog/data-breaches/2026/11/two-exposed-databases-held-over-3-5-billion-records)
🔗 [Two open databases exposed 3.5 billion records including 840 million Chinese ID (RuntimeWire)](https://runtimewire.com/article/two-open-databases-exposed-3-5-billion-records-including-840-million-chinese-id)

---

### 6. 仏CNIL、生命保険会社に500万ユーロの制裁金、顧客パスワード180万件を平文で保存
**2026年12月1日（週次まとめ）**
CNILは社名非公表の生命保険会社に500万ユーロの制裁金を科した。顧客パスワード約180万件が平文で保存され、ログテーブルにも73万件超が残っていた。さらに、職員8人が1つの共用アカウントで約130万件の顧客記録にアクセスし、IBANは削除されないまま保持されていた。実際の漏えいは確認されていないが、GDPRの安全管理義務違反として高額の制裁となった。同じ週には、シンガポールPDPCによる法律事務所への制裁金（約14万人分の漏えい）や、ルーマニアでのMFA未導入を理由とする制裁など、「基本的な対策の不備」への処分が続いている。

🔗 [Cyber Law Review Weekly Issue #21 – December 2026, Week 1 (ImmuniWeb)](https://www.immuniweb.com/blog/issue-21-december-2026-week-1.html)

---

## 🟢 Security Governance

### 7. FBI、AI駆動型サイバー攻撃に対抗する90日間キャンペーン「Countershift」を開始
**2026年11月30日〜12月1日**
FBIは、Operation Winter Shieldを引き継ぐ90日間の防御キャンペーンを開始した。テーマは、盗まれたソフトウェア認証情報、改ざんされたアップデート、なりすまし、AIツールを機密システムに接続するリスク、復旧システムを無力化する障害など6つ。FBIサイバー部門のBrett Leatherman次長は、ARTEXの攻撃者が標的選定から特権取得まで3時間未満で到達したと説明した。ARTEXとの関連が指摘される侵害には、CIA/ODNI、財務省FinCEN、College Boardが含まれる。不審な侵入はFBI支局またはIC3へ報告するよう呼びかけている。

🔗 [FBI's Countershift cyber campaign focuses on thwarting attackers' use of AI tools (CyberScoop)](https://cyberscoop.com/fbi-countershift-cyber-campaign-artex-ai/)
🔗 [FBI Launches Countershift to Combat AI-Driven Cyber-Attacks (Infosecurity Magazine)](https://www.infosecurity-magazine.com/news/fbi-countershift-combat-ai/)

---

### 8. CIRCIA最終規則がOIRAの審査中、2027年初頭の施行が見込まれる（インシデント72時間・身代金24時間の報告義務）
**2026年11月23日（続報）**
CISAのCIRCIA最終規則は10月1日にOIRAへ提出され、審査が続いている。成立すると、重要インフラ事業者はサイバーインシデントを72時間以内に、身代金の支払いを24時間以内に報告する義務を負う。小規模事業者は対象外となる見込みで、対象は31万を超える事業者と推計されている。AIによって攻撃の速度が上がるなか、報告体制の整備は急務だ。

🔗 [CIRCIA Final Rule Nears Completion: Prepare Now for New Cyber Incident Reporting (Womble Bond Dickinson)](https://www.womblebonddickinson.com/us/insights/federal-government/102oapk/circia-final-rule-nears-completion-prepare-now-for-new-cyber-incident-reporting)

---

## 🟣 Crypto Currency

### 9. Binance 63億ドルハッキング、アブダビ（ADGM）の裁判所が凍結資産返還に「6週間期限」を支持
**2026年12月1日**
10月に起きた史上最大の暗号資産盗難（FBIは北朝鮮TraderTraitorの犯行と断定）で、資産回収が進んでいる。ADGMの判事は、凍結済みの約28.6億ドルの返還手続きについて6週間の期限を維持した。これに先立ち、TetherやCircleによるブロックを含めて約28.5億ドルが凍結・差し止めされ、米司法省も12億ドル超を押収・保全する権限を得ている。Binanceは顧客資産を自己資金で全額補填し、87ネットワークで出金を再開した。

🔗 [Judge Backs Six-Week Deadline to Return Crypto from Binance Hack (Cointelegraph)](https://cointelegraph.com/news/binance-explores-singapore-legal-route-recover-63b-hack)
🔗 [Binance Wins Court Order to Recover 45% of Its Stolen Funds (Yahoo Finance / BeInCrypto)](https://finance.yahoo.com/markets/crypto/articles/binance-wins-court-order-recover-195237953.html)

---

### 10. 2026年の暗号資産ハッキング被害が87億ドルに、オンチェーン収益（推計56億ドル）を2020年以来初めて上回る見通し
**2026年12月1日**
ARK InvestのLorenzo Valente氏は、2026年の累計ハッキング被害87億ドルが、同年のオンチェーン収益の推計約56億ドルを上回ると指摘し、「セキュリティがボトルネックだ」と述べた。主な事案はBinance（63億ドル）、Bitget（3.87億ドル）、Liquid Network（3.2億ドル）、Drift Protocol（2.95億ドル）。PeckShieldによると、11月は仏銀行Crédit Mutuel Arkéaの約1.33億ドル（同行は金額を未確認、委託先経由の侵入と説明）を筆頭に、64件で約2.68億ドルが失われた。DeFiのTVLは、Binanceのハッキング後に約1割減っている。

🔗 [Crypto Hack Losses Hit $8.7B in 2026, Outpacing Annual On-Chain Revenue (Gokhshtein)](https://gokhshtein.com/news/2026-12-01-crypto-hack-losses-hit-87b-in-2026-outpacing-annual-on)
🔗 [Crédit Mutuel Arkéa $133M Hack Tops November Crypto Thefts (BitcoinWorld)](https://bitcoinworld.co.in/credit-mutuel-arkea-133m-november-crypto-thefts/)

---

## 📊 今日のカテゴリ別注目度

| カテゴリ | 注目度 | 主なキーワード |
|----------|--------|----------------|
| Cyber Security | 🔴🔴🔴 | CISA AOF警告、ARTEX、NEXCOL、スイスBACS、重要インフラ |
| AI Risk | 🟠 | Anthropic、ML-KEM/ML-DSA、構造化格子、PQC移行 |
| Data & Privacy | 🟡🟡 | 35億件露出、中国国民ID、CNIL 500万ユーロ、平文パスワード |
| Security Governance | 🟢🟢 | FBI Countershift、CIRCIA最終規則、72時間報告 |
| Crypto Currency | 🟣🟣 | Binance回収、ADGM 6週間期限、被害87億ドル、Crédit Mutuel Arkéa |

---

*次回配信予定：2026年12月3日（木） | 収集ソース：The Register、The Hacker News、SecurityWeek、Reuters、CyberScoop、Infosecurity Magazine、MIT Technology Review、IBM Research、Malwarebytes、ImmuniWeb、Cointelegraph、BitcoinWorld、xAI Grok API*
