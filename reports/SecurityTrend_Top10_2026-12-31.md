# セキュリティトレンド Top 10 ニュース
**配信日：2026年12月31日（木）**

> ⚠️ この記事はClaude AIとxAI Grok API（話題性分析）を組み合わせて収集・編集したものです。情報の正確性については各ソースをご確認ください。

---

## 🔥 今日のトレンドワード Top 5

| # | トレンドワード | 解説 |
|---|--------------|------|
| 1 | **年始の対処期限** | CISAが12月30日に悪用確認した8件のうち6件は、米政府機関の期限が1月2日。休み中の対応が必要になる。 |
| 2 | **AI支援攻撃** | 米ワイオミング州が緊急事態を宣言。NetScalerへの大量攻撃でもAIエージェントの関与が疑われている。 |
| 3 | **AI規制の具体化** | 米下院がAI大手5社のCEOを2月に招く。カリフォルニア州では自動意思決定の新ルールが明日から適用される。 |
| 4 | **医療データの大規模漏えい** | 米Oscar Healthで約810万人、シンガポールNHG Healthでは健診結果などにも被害が広がった。 |
| 5 | **照合・検証の不備** | Coinbaseは実在しない入金を計上した。Bittensorは鍵移行の検証が悪用された疑いがある。 |

---

## 🔴 Cyber Security

### 1. CISAが悪用確認の8件を追加　Trellix HX、VMware vCenter、PaperCut、多くは1月2日期限
**2026年12月30日**
米CISAは、Trellix HX Console 3件、PaperCut NG/MF 4件、vCenter 1件を悪用確認済みの一覧（KEV）に加えた。米政府機関の期限は6件が1月2日、2件が1月13日。PaperCutの一部は26.0.8または25.0.15、vCenterはBroadcomのVMSA-2026-0012に沿って修正版へ更新する。Trellix HXは自社版の修正状況を確認し、管理画面への接続元を絞りたい。

🔗 [CISA Adds Eight Known Exploited Vulnerabilities to Catalog（CISA）](https://www.cisa.gov/news-events/alerts/2026/12/30/cisa-adds-eight-known-exploited-vulnerabilities-catalog)
🔗 [8件の期限と修正版の整理（WindowsForum）](https://windowsforum.com/news/cisa-adds-eight-exploited-trellix-papercut-and-vmware-vcenter-flaws-to-kev-catalog.459209/)

---

### 2. 米ワイオミング州がサイバー緊急事態を宣言　12月の宣言は4州目
**2026年12月28日宣言・30日報道**
12月8日から25日にかけて4件の攻撃を受け、うち2件はAI支援とみられている。州の財務システム事業者がシステムを停止し、個人情報の漏えいもあった（人数は非公表）。州兵5人とCISAが対応を支援している。州の最高情報責任者は、25を超える州が同様の攻撃を受けたと述べた。

🔗 [Wyoming Becomes Fourth State to Declare Cyber Emergency in December（SecurityWeek）](https://www.securityweek.com/wyoming-becomes-fourth-state-to-declare-cyber-emergency-in-december/)

---

### 3. Citrix NetScalerに大量攻撃　8秒で94台の有効なセッションを取得
**2026年12月24日発生・30日報道**
調査会社SOCRadarによると、攻撃者は69カ国の9,337台を調べ、認証回避の欠陥（CVE-2026-19490）で94台のセッションCookieを得た。この欠陥は8月に修正済みで、AIエージェント関与の疑いがあるが攻撃者は不明。修正版の適用に加え、侵害の痕跡の確認と既存セッションの無効化を検討したい。

🔗 [Hacker Exploits Critical Citrix NetScaler Flaw（The Hacker News）](https://thehackernews.com/2026/12/hacker-exploits-critical-citrix.html)

---

### 4. マツダの認証システムに不正アクセス　最大1万831件が漏えいの可能性
**2026年12月24〜25日発生・30日公表**
社内の認証システムのサーバーが脆弱性を突かれた。対象はグループ会社、販売会社、取引先を含む従業員の氏名、メールアドレス、ユーザーID、パスワードで、件数は重複を含む。顧客の情報は含まれない。一部の業務システムを停止している。パスワードの使い回しがある人は変更し、この件をかたるメールに注意したい。

🔗 [当社システムへの不正アクセスによる個人情報漏えいの可能性（マツダ）](https://newsroom.mazda.com/ja/publicity/release/2026/202612/261230a.pdf)

---

## 🟠 AI Risk

### 5. AI大手5社のCEOが2月9日に米下院で証言へ
**2026年12月29日**
次期下院エネルギー・商業委員長のパローン議員は、Anthropic、Google、Meta、OpenAI、SpaceXの各CEOが出席すると発表した。AIの安全性が主な論点となる見通し。なお本日31日（米国時間）は、ホワイトハウス合意に基づく外部監査者の起用などの期限でもある。

🔗 [Leaders of top AI companies are set to testify before Congress in February（ABC News）](https://abcnews.com/Technology/wireStory/leaders-top-ai-companies-set-testify-congress-february-139240533)
🔗 [AI labs agree to hire external safety auditors by 31 December（The Next Web）](https://thenextweb.com/news/ai-safety-auditors-deadline-trump-task-force-accord)

---

## 🟡 Data & Privacy

### 6. 米保険Oscar Health、3件の侵害で810万人超の情報が漏えい
**2026年11月〜12月発生・30日報道**
従業員アカウントの不正利用、偽の医療提供者アカウントの登録、外部で漏れた認証情報の悪用という3件が起きた。対象は件により異なり、氏名、住所、社会保障番号、診断などの医療情報、保険請求の内容が含まれる。通知は12月23日に始まった。ポータルの登録審査と多要素認証を見直す材料になる。

🔗 [Oscar Health Data Breach Impacts 8.1 Million People（SecurityWeek）](https://www.securityweek.com/oscar-health-data-breach-impacts-8-1-million-people/)

---

### 7. 【続報】シンガポールNHG Health、約24.6万人は健診結果なども閲覧される
**2026年12月30日更新**
顧客管理システムへの不正アクセスで影響を受けた約110万人のうち、約24.6万人は健診結果、ワクチン接種、健康プランなどの情報にもアクセスされていた。診療用の記録システムは対象外。同国では12月に大型の侵害が相次ぎ、政府はサイバー脅威の警戒レベルを引き上げた。

🔗 [About 246,000 individuals' Healthier SG data accessed（AsiaOne）](https://www.asiaone.com/singapore/nhg-data-breach-healthier-sg)
🔗 [Singapore Reels From Cyberattacks as AI Raises the Threat Level（Insurance Journal）](https://www.insurancejournal.com/news/international/2026/12/30/897431.htm)

---

## 🟢 Security Governance

### 8. カリフォルニア州、自動意思決定技術（ADMT）の義務が1月1日から適用
**2027年1月1日適用**
融資、住宅、雇用、教育、医療の重要な判断に自動意思決定を使うCCPA対象企業は、事前通知、オプトアウト、利用内容の開示請求への対応が必要になる（例外あり）。導入済みの外部ソフトの機能も対象になり得る。同州の住民の情報を扱う日本企業も、該当の有無と利用中の機能を確認したい。

🔗 [Your Business May Face CCPA Privacy Compliance Deadlines in 2027（Procopio）](https://www.procopio.com/resource/your-business-may-face-ccpa-privacy-compliance-deadlines-in-2027)
🔗 [2027 privacy and data security horizon scan（McDermott）](https://www.mcdermottlaw.com/insights/2027-privacy-and-data-security-horizon-scan/)

---

## 🟣 Crypto Currency

### 9. 【続報】Coinbaseの流出、約19カ月の下準備との分析　推計8,756万ドル
**2026年12月29日**
分析会社BitOKによると、不審な試行は2025年5月に始まり、164アドレスで340件確認された。Solana上の取引は本物でも、Coinbase側が受け取っていない資金を入金として計上していたという。金額は同社の推計で、Coinbaseは公表していない。顧客資産への影響はなく、欠陥は修正済みとしている。

🔗 [Coinbase hacker spent 19 months preparing for $87.56M exploit（crypto.news）](https://crypto.news/coinbase-hacker-probed-crypto-exchanges-19-months/)

---

### 10. Bittensorで約3,700万〜3,900万ドル相当が不正送金か　ネットワークを一時停止
**2026年12月30日**
5つの大口アカウントから約23万TAOが移され、ブロック生成が停止した。耐量子暗号への鍵移行機能の悪用が疑われているが、原因は確定していない。開発側は同機能を無効化し、約9万1,000TAOを回収したと報じられた。韓国の取引所UpbitとBithumbは入出金を止めた。

🔗 [Bittensor disables quantum key migration after TAO drain（Cryptopolitan）](https://www.cryptopolitan.com/bittensor-disables-quantum-key-after-drain/)
🔗 [Bittensor recovered around 91,000 TAO（Pluang）](https://pluang.com/en/news-feed/peretasan-bittensor-91000-tao-pulih-kompensasi-pengguna)

---

## 📊 今日のカテゴリ別注目度

| カテゴリ | 注目度 | 主なキーワード |
|----------|--------|----------------|
| Cyber Security | 🔴🔴🔴🔴 | KEV 8件、ワイオミング州、NetScaler、マツダ |
| AI Risk | 🟠 | 米下院公聴会、外部監査の期限 |
| Data & Privacy | 🟡🟡 | Oscar Health、NHG Health |
| Security Governance | 🟢 | CCPA、自動意思決定技術 |
| Crypto Currency | 🟣🟣 | Coinbase、Bittensor |

---

*次回配信予定：2027年1月1日（金） | 収集ソース：CISA、WindowsForum、SecurityWeek、The Hacker News、マツダ、ABC News、The Next Web、AsiaOne、Insurance Journal、Procopio、McDermott、crypto.news、Cryptopolitan、Pluang、xAI Grok API*
