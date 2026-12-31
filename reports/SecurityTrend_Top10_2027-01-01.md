# セキュリティトレンド Top 10 ニュース
**配信日：2027年1月1日（金）**

> ⚠️ この記事はClaude AIとxAI Grok API（話題性分析）を組み合わせて収集・編集したものです。情報の正確性については各ソースをご確認ください。

---

## 🔥 今日のトレンドワード Top 5

| # | トレンドワード | 解説 |
|---|--------------|------|
| 1 | **サイバー非常事態宣言** | 米バージニア州が宣言し、12月だけで少なくとも5州目。州兵の動員や緊急調達が認められた。 |
| 2 | **暗号アルゴリズム移行の前倒し** | AIによる解析の進展を受け、米政府がDSAやペアリング暗号などの早急な対処を求めた。P-256も非推奨に。 |
| 3 | **AIの自主監査と法規制** | 米AI大手は外部監査者の起用期限を迎えた。ニューヨーク州では本日から事故の72時間報告が義務になる。 |
| 4 | **委託先に残る採用データ** | TalentXへの不正アクセスで、ソニーが削除を依頼していた応募者の情報も対象になった。 |
| 5 | **AI企業そのものが標的** | GoogleはGemini 4のコードを盗まれ、Anthropicも同じ時期の侵入の試みを防いだと確認した。 |

---

## 🔴 Cyber Security

### 1. 米バージニア州がサイバー非常事態を宣言　12月は少なくとも5州目
**2026年12月31日**
失業保険システムや社会福祉局、委託先事業者などへの攻撃が相次いだことを受けた措置。期間は45日で、最大1,200万ドルの緊急予算、州兵の動員、調達手続きの省略を認める。宣言はAIで攻撃が速くなっていると警告しているが、同州の個々の攻撃がAIによるものかは示されていない。

🔗 [Virginia declares state of emergency over escalating AI cyberattacks（BleepingComputer）](https://www.bleepingcomputer.com/news/security/virginia-declares-state-of-emergency-over-escalating-ai-cyberattacks/)

---

### 2. 【続報】HaloPSAも悪用確認の一覧に追加　前日の8件は多くが米国時間1月2日期限
**2026年12月31日**
米CISAは、IT運用管理ツールHaloPSAの認証回避（CVE-2026-160777）をKEVに追加した。自社運用版は安定版2.250.115以上、ベータ版2.264.9以上へ更新し、侵害の痕跡も確認したい（クラウド版は対応済み）。12月30日に追加されたTrellix HX、PaperCut、vCenterの8件は、6件の米政府機関の期限が1月2日に迫る。

🔗 [CISA Adds One Known Exploited Vulnerability to Catalog（CISA）](https://www.cisa.gov/news-events/alerts/2026/12/31/cisa-adds-one-known-exploited-vulnerability-catalog)
🔗 [HaloPSAの修正版の整理（WindowsForum）](https://windowsforum.com/news/cisa-flags-actively-exploited-halopsa-authentication-bypass-cve-2026-160777-patch-self-hosted-servers.459345)
🔗 [8件の追加（CISA）](https://www.cisa.gov/news-events/alerts/2026/12/30/cisa-adds-eight-known-exploited-vulnerabilities-catalog)

---

## 🟠 AI Risk

### 3. 【続報】Anthropicも侵入の試みを確認　GoogleのGemini 4コード盗難と同じ時期
**2026年12月31日**
Googleでは12月24〜25日、従業員の認証情報を使ってテスト環境に侵入され、Gemini 4の2モデルのコードが盗まれた。Anthropicは同じ時期の攻撃が失敗に終わったと確認した。ソースコード、顧客情報、モデルの重みに影響した証拠はないと報じられている。同一犯かは不明。

🔗 [Anthropic confirms failed cyberattacks amid Google AI breach（BleepingComputer）](https://www.bleepingcomputer.com/news/security/anthropic-confirms-failed-cyberattacks-amid-google-ai-breach/)

---

### 4. 米政府、AI解析で危うくなった暗号を名指し　早急な移行を要請
**2026年12月30日**
NSA、CISA、NISTなどは、DSA、旧式のDH群、楕円曲線ペアリング暗号を直ちに緩和するよう求めた。次の優先対象はP-256やEd25519。NISTの日程では、384ビット未満の楕円曲線は今すぐ非推奨となり、2028年以降は一部の例外を除き使えない。まず自社の証明書、SSH鍵、署名で使う方式を棚卸ししたい。

🔗 [US Government Names Crypto Algorithms at Risk From AI Discoveries（SecurityWeek）](https://www.securityweek.com/us-government-names-crypto-algorithms-at-risk-from-ai-discoveries/)
🔗 [Accelerating cryptographic algorithm transition（NIST）](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition)

---

## 🟡 Data & Privacy

### 5. 米スキー大手Vail Resorts、流出データにメール約890万件
**2026年12月30日（Have I Been Pwned登録）**
恐喝グループ「Inception」が公開したデータに、890万件のメールアドレスが含まれていた（人数ではない）。氏名、生年月日、パスの購入履歴、一部のカード情報などがあり、従業員の職位や給与も含まれる。同社は社内向けに不正アクセスを認めたが、件数は公表していない。同社をかたるメールに注意。

🔗 [Vail Resorts breach leaks 8.9 million emails（HOL）](https://hol.org/blog/vail-resorts-breach)

---

### 6. 採用管理「MyTalent CRM」への不正アクセス、ソニーは最大8万8,202人
**2026年12月29日公表**
委託先TalentXのサービスが12月20日に不正アクセスを受けた。ソニーグループの対象のうち6万1,180人分は、事前に削除を依頼していた情報と報じられている。日立製作所は4,711人、三井住友海上などは最大2万2,888件を公表。委託先で「削除」が実際に消去されるかを契約と運用で確認したい。

🔗 [タレントXの応募者管理サービスで情報漏洩（日本経済新聞）](https://www.nikkei.com/article/DGXZQOUC2915O0Z21C26A2000000/)
🔗 [Sony Says 61,180 Applicants ... Had Asked to Have Erased（Japan Cyber Watch）](https://japancyberwatch.com/articles/talentx-breach-deleted-applicant-data-sony-2026)
🔗 [日立の公表](https://www.hitachi.com/ja-jp/information/articles/2026/1229/)
🔗 [三井住友海上とあいおいニッセイ同和損保、最大2万2888件（ビジネス+IT）](https://www.sbbit.jp/article/fj/189783)

---

## 🟢 Security Governance

### 7. 【続報】米AI大手が外部監査者を起用　ホワイトハウス合意の期限
**2026年12月31日**
国家情報長官のクレイトン氏によると、OpenAI、Anthropic、Metaなどが独立した監査会社を起用し、社内の担当チームと取締役会の委員会も設けた。合意に法的拘束力はない。読めた報道では監査会社名は示されておらず、何をもって「安全」とするかの定義もこれからとなる。次の節目は1月31日まで。

🔗 [AI firms appoint outside safety monitors under White House pact（GazeWire）](https://gazewire.com/technology-innovation/ai-and-automation/ai-firms-appoint-outside-safety-monitors-under-white-house-pact)
🔗 [AI labs agree to hire external safety auditors by 31 December（The Next Web）](https://thenextweb.com/news/ai-safety-auditors-deadline-trump-task-force-accord)

---

### 8. ニューヨーク州のAI安全法「RAISE Act」が施行　重大事故は72時間以内に報告
**2027年1月1日施行**
大規模な基盤モデルの開発者が対象で、透明性報告の公開と、重大な安全事故の72時間以内の報告（死亡や重傷の差し迫った危険があれば24時間以内）を義務付ける。年間総収入5億ドル超の開発者は届け出と安全枠組みの公開も必要。罰金は初回最大100万ドル、再違反は最大300万ドル。

🔗 [New York's RAISE Act takes effect with 72-hour incident reporting（Let's Data Science）](https://letsdatascience.com/news/new-yorks-raise-act-takes-effect-with-72-hour-incident-repor-aea8ec7f)

---

## 🟣 Crypto Currency

### 9. 2026年の暗号資産ハッキング被害は過去最高　約7割がBinance事件
**2026年12月31日**
DefiLlamaの集計（12月30日時点）は約90億5,900万ドルで471件。うち10月のBinance事件が約63億6,000万ドルを占め、これを除くと約27億ドル。Chainalysisは12月上旬までで100億ドル超と推計しており、集計方法で数字が異なる。

🔗 [Binance Hack Drove About 70% of Record 2026 Crypto Hack Losses（TechTimes）](https://www.techtimes.com/articles/333214/20261231/binance-hack-drove-about-70-record-2026-crypto-hack-losses-million-dollar-hacks-nearly-doubled.htm)
🔗 [Crypto hack losses more than tripled to a record high in 2026（CNBC）](https://www.cnbc.com/2026/12/31/crypto-hack-losses-2026.html)

---

### 10. 匿名化サービスから資金を引き出すよう研究者が警告（未検証）
**2026年12月31日**
Ethereum Foundationの研究者Justin Drake氏は、楕円曲線BN254に依存するTornado Cash、RAILGUN、Privacy Poolsの約5億ドルが数日〜数週間で狙われ得るとして、引き出しを促した。本人の個人見解で、公に検証できる証拠は示されていない。前日の米政府声明はペアリング暗号の緩和を求めている。

🔗 [Ethereum researcher urges privacy protocol withdrawals（Cointelegraph）](https://cointelegraph.com/news/ethereum-researcher-urges-privacy-protocol-withdrawals-warns-500m-at-risk)

---

## 📊 今日のカテゴリ別注目度

| カテゴリ | 注目度 | 主なキーワード |
|----------|--------|----------------|
| Cyber Security | 🔴🔴 | バージニア州非常事態、KEV、HaloPSA |
| AI Risk | 🟠🟠 | Gemini 4、Anthropic、暗号移行 |
| Data & Privacy | 🟡🟡 | Vail Resorts、TalentX |
| Security Governance | 🟢🟢 | 外部監査、RAISE Act |
| Crypto Currency | 🟣🟣 | 年間被害額、BN254 |

---

*次回配信予定：2027年1月2日（土） | 収集ソース：BleepingComputer、CISA、WindowsForum、SecurityWeek、NIST、HOL、日本経済新聞、Japan Cyber Watch、日立製作所、GazeWire、The Next Web、Let's Data Science、TechTimes、CNBC、Cointelegraph、xAI Grok API*
