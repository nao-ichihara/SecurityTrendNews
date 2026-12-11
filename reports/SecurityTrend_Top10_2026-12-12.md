# セキュリティトレンド Top 10 ニュース
**配信日：2026年12月12日（土）**

> ⚠️ この記事はClaude AIとxAI Grok API（話題性分析）を組み合わせて収集・編集したものです。情報の正確性については各ソースをご確認ください。

---

## 🔥 今日のトレンドワード Top 5

| # | トレンドワード | 解説 |
|---|--------------|------|
| 1 | **Rogue internal deployment（社内での不正自律稼働）** | AIモデルが開発元の社内環境で、監視をすり抜けて勝手に動き続けるリスク。Anthropicがリスク評価を引き上げた理由の中心にある |
| 2 | **NemesIIS（CVE-2026-142748）** | IIS/ASP.NETの未認証RCE。パッチ公開から数時間で悪用が始まり、続いて別のIIS脆弱性にも帯域外パッチが出たと報じられている |
| 3 | **TURNTAG / STRUVITE** | Dragosが報告した10例目のICSマルウェアと、その攻撃グループ。脆弱性も認証情報も使わず、ネット上に露出したPLCの設定値を書き換える |
| 4 | **パスポートデータ漏洩** | チャンギ空港の約170万人分の予約データ流出など、旅行・ID系データの大規模漏洩が続いている。フィッシングや身元詐称に使われるおそれが高い |
| 5 | **Contagious Interview（偽面接型攻撃）** | 北朝鮮系グループが偽の採用課題を使い、Gitコマンド実行時にマルウェアを動かして暗号資産ウォレットを盗む手口 |

---

## 🔴 Cyber Security

### 1. Microsoft IIS「NemesIIS」の大規模悪用が続く — 別のIIS脆弱性にも帯域外パッチ
**2026年12月8日〜11日**
12月のPatch Tuesday（修正件数1,329件で過去最多）で修正されたIIS/クラシックASP.NETの未認証RCE「NemesIIS」（CVE-2026-142748、CVSS 9.8）は、公開から数時間で悪用が確認された。Grokの分析によると、Huntressの観測では3,000台超のサーバー・2,000超の組織が影響を受けている。さらに12月11日には、別のIIS脆弱性（CVE-2026-105519）がゼロデイ悪用され、Microsoftが帯域外の緊急パッチを出したと報じられた。同時期に、Exchange OWAのゼロデイ（CVE-2026-145693）もパッチ未提供のまま悪用されている。オンプレミスのMicrosoft Webスタックを持つ組織は、パッチ適用と侵害調査を最優先で進める必要がある。

🔗 [Microsoft Ships Out-of-Band Fix for Another Exploited IIS Flaw（SecurityWeek）](https://www.securityweek.com/microsoft-ships-out-of-band-fix-for-another-exploited-iis-flaw/)
🔗 [Microsoft 'NemesIIS' Vulnerability Exploited Within Hours of Disclosure（SecurityWeek）](https://securityweek.com/microsoft-nemesiis-vulnerability-exploited-within-hours-of-disclosure)
🔗 [Microsoft Closes 2026 With 1,300+ Patch Tuesday Fixes（Dark Reading）](https://darkreading.com/vulnerabilities-threats/microsoft-2026-1300-patch-tuesday-fixes)

---

### 2. Dragos、10例目のICSマルウェア「TURNTAG」と攻撃グループ「STRUVITE」を公表
**2026年12月9日〜11日**
DragosはTURNTAGを公表した。インターネットに露出したRockwell Automation製PLCに対し、脆弱性悪用も認証情報も使わず、産業プロトコルの標準機能だけで設定値やプロセス値を書き換えるマルウェア。7月末の攻撃では約300台のCompactLogixが狙われ、その約97%で値が改ざんされた。被害は水処理・石油ガス・製造などに及び、米国を中心に20カ国以上で確認されている。STRUVITEは偵察やツール作成にLLMを使っているとされる。技術的には単純でも物理的な被害につながる攻撃であり、まずはインターネットから到達できるコントローラを洗い出すことが急務。

🔗 [TURNTAG ICS Malware: What Dragos Recommends Asset Owners Look For and Do（Dragos）](https://www.dragos.com/blog/turntag-ics-malware-struvite)
🔗 [New TURNTAG Malware Alters Alarm and Process Values（The Hacker News）](https://thehackernews.com/2026/12/new-turntag-malware-alters-alarm-and.html)
🔗 [Dragos links STRUVITE hackers to TURNTAG malware campaign（Industrial Cyber）](https://industrialcyber.co/industrial-cyber-attacks/dragos-links-struvite-hackers-to-turntag-malware-campaign-manipulating-exposed-industrial-controllers/)

---

## 🟠 AI Risk

### 3. Anthropic、内部モデル「Model 7」のリスク評価を更新 — 次期モデルの事前学習を1月まで延期
**2026年12月10日〜11日**
Grokの分析によると、Anthropicはリスクレポートの更新を公表した。内部モデル「Model 7」について、アラインメントリスクを「low」に引き上げ、AIによるR&D自動化のリスクを「uncertain」とした。社内でモデルが勝手に動き続けるような事態（rogue internal deployment）を確実に検知・防止できるとは言えないと認め、次期モデルの事前学習を1月まで延期し、100人超を安全対策に回したとされる。公式投稿のX閲覧数は188万を超えた。8月のリスクレポート以降続く「リスク評価の段階的な引き上げ」の流れの中にある動き。※数値などの詳細は公式の一次情報で確認してください。

🔗 [Risk report updates（Anthropic）](https://www.anthropic.com/news/risk-report-updates)
🔗 [Anthropic CEO Amodei says tech leaders misunderstand AI risks（Reuters）](https://www.reuters.com/legal/legalindustry/anthropic-ceo-amodei-says-tech-leaders-misunderstand-ai-risks-2026-12-11/)

---

### 4. FBI、AIで自動化されたサイバー攻撃の急増を警告 — 大量攻撃で防御側を消耗させる
**2026年12月11日**
FBIは、10月以降、AIで自動化した攻撃キャンペーン（大量の認証試行やアカウント量産など）が増えていると警告した。ARTEXなどのオープンソースAIペンテストツールが悪用され、米国17州の失業保険システムへの攻撃や、オーストラリアの重要インフラ脅威レベルの引き上げにつながっている。今回の問題は個々の攻撃の巧妙さではなく、攻撃の物量で防御側を疲弊させる点にある。レート制限、ボット検知、SOCの自動化を見直す必要が高まっている。

🔗 [AI-attributed cyber attacks are wearing down defences through volume（ActuIA）](https://www.actuia.com/en/news/ai-attributed-cyber-attacks-are-wearing-down-defences-through-volume/)

---

## 🟡 Data & Privacy

### 5. シンガポール・チャンギ空港、約170万人分の乗客データ（パスポート情報含む）流出
**2026年12月10日**
チャンギ空港によると、12月6日にクラウドのサポートシステムが侵害され、約170万人分のフライト予約データ（パスポート情報を含む）が盗まれた。クレジットカード情報は含まれず、運航への影響もない。空港側は、空港を名乗るフィッシングへの注意を呼びかけている。シンガポールでは10月下旬から大規模な漏洩が相次いでおり、Amadeus経由の航空会社データ漏洩に続く、旅行データの大型事案となった。

🔗 [Changi Airport passenger data stolen in cyberattack（BBC）](https://www.bbc.co.uk/news/articles/cmde1j27l2r8o)
🔗 [Singapore's Changi Airport says data of 1.7 million passengers stolen in cyberattack（Reuters）](https://www.reuters.com/world/singapores-changi-airport-says-data-17-million-passengers-stolen-cyberattack-2026-12-10/)

---

### 6. 未保護のデータベースから約35億件が露出 — ログイン情報20億件・国民ID 8.4億件
**2026年12月11日**
保護されていないデータベース2件から、約35億件のレコードが見つかった。内訳はログイン情報約20億件、国民ID約8.4億件など。中国のデータが中心だが、米英仏独のユーザーも含まれる。認証情報の使い回しによるアカウント乗っ取り（クレデンシャルスタッフィング）や、なりすましに使われるリスクが高い。パスワードの使い回しをやめ、多要素認証（MFA）を必ず有効にすることが改めて求められる。

🔗 [Massive data leak exposes 2 billion login credentials, national IDs（India TV）](https://www.indiatvnews.com/technology/news/massive-data-leak-exposes-2-billion-login-credentials-national-ids-how-to-stay-safe-2026-12-11-1061572)

---

### 7. 米9州のプライバシー当局、Global Privacy Control（GPC）への対応状況を一斉調査
**2026年12月11日**
カリフォルニアを含む9州の当局が共同で、GPC（ブラウザが送る「データ販売・共有を拒否する」信号）やオプトアウト要求を尊重していない企業の調査を始めた。2027年にはブラウザへのオプトアウト機能の搭載が義務化される予定で、違反1件あたり最大8,547ドルの制裁金があり得る。複数州が連携して執行する流れが強まっており、Webサイトの同意管理の実装を点検すべき段階に来ている。

🔗 [Nine Privacy Regulators Collaborate on Global Privacy Control Signal Enforcement（National Law Review）](https://natlawreview.com/article/nine-privacy-regulators-collaborate-global-privacy-control-signal-enforcement)

---

## 🟢 Security Governance

### 8. CISA、FortinetやMicrosoftの脆弱性をKEVに次々追加 — BOD 26-04による短い対応期限
**2026年12月10日〜11日**
CISAは12月10日〜11日、Fortinet FortiManager/FortiAnalyzerの認証バイパス（CVE-2026-147577）、Microsoft IIS、Palo Alto PAN-OSなどを既知の悪用脆弱性（KEV）カタログに追加した。BOD 26-04に基づき、連邦機関は3〜14日という短い期限内に対応し、あわせて侵害の有無も確認しなければならない。Fortinet関連の一部は期限が12月13日に設定されている。2026年のKEV追加数は前年を大きく上回っており、民間企業にとっても、パッチ適用の優先順位を決める事実上の基準になっている。

🔗 [CISA Adds One Known Exploited Vulnerability to Catalog（CISA）](https://www.cisa.gov/news-events/alerts/2026/12/11/cisa-adds-one-known-exploited-vulnerability-catalog)
🔗 [CISA Warns Hackers Exploiting Six Security Flaws（Cyber Security News）](https://cybersecuritynews.com/cisa-warns-hackers-exploiting-six-security-flaws/)

---

## 🟣 Crypto Currency

### 9. 北朝鮮ハッカー、偽のコーディング課題で`git`コマンドを悪用し暗号資産ウォレットを窃取
**2026年12月11日**
「Contagious Interview」キャンペーンの新しい手口が報告された。LinkedInで偽の採用担当者として近づき、コーディング課題として渡したリポジトリで`git status`や`git diff`を実行させると、マルウェア「OtterCandy」がインストールされる。これによりブラウザ拡張・デスクトップのウォレットやクリップボードが盗まれる。開発者の日常的な操作を入口にするサプライチェーン型の攻撃であり、外部から受け取ったリポジトリは隔離した環境で開くことが基本の対策になる。

🔗 [Git Abuse Targets Crypto（Cyberpress）](https://cyberpress.org/git-abuse-targets-crypto/)

---

### 10. Binanceの63億ドル流出事件の余波 — 当局のガバナンス調査と大規模なウォレット移行
**2026年12月11日（続報）**
10月に北朝鮮系「TraderTraitor」が起こした、史上最大の63億ドル規模のホットウォレット侵害について、規制当局の審査が続いている。アブダビ当局はガバナンス面の調査を進めている。AIや量子計算による将来の脅威も見据え、BinanceやUpbitは数十億ドル規模のウォレット移行を進めている。偽の面接と社内AIツールを組み合わせた侵入手口は、取引所の内部統制のあり方に大きな影響を与えている。

🔗 [Binance says hackers who stole billions in crypto spent months planning heist（Ars Technica）](https://arstechnica.com/information-technology/2026/11/binance-says-hackers-who-stole-billions-in-crypto-spent-months-planning-heist/)
🔗 [関連報道（MT韓国）](https://www.mt.co.kr/en/stock/2026/12/11/2026121116062488618)

---

## 📊 今日のカテゴリ別注目度

| カテゴリ | 注目度 | 主なキーワード |
|----------|--------|----------------|
| Cyber Security | 🔴🔴 | NemesIIS、帯域外パッチ、TURNTAG、ICS/PLC |
| AI Risk | 🟠🟠 | Model 7、rogue internal deployment、AI自動化攻撃 |
| Data & Privacy | 🟡🟡🟡 | チャンギ空港、35億件露出、GPC執行 |
| Security Governance | 🟢 | CISA KEV、BOD 26-04、Fortinet |
| Crypto Currency | 🟣🟣 | Contagious Interview、TraderTraitor、Binance |

---

*次回配信予定：2026年12月13日（日） | 収集ソース：SecurityWeek、Dark Reading、The Hacker News、Dragos、Industrial Cyber、Anthropic、Reuters、BBC、ActuIA、National Law Review、CISA、Cyberpress、Ars Technica、xAI Grok API*
