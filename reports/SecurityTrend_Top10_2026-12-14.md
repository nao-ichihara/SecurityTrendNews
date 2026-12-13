# セキュリティトレンド Top 10 ニュース
**配信日：2026年12月14日（月）**

> ⚠️ この記事はClaude AIとxAI Grok API（話題性分析）を組み合わせて収集・編集したものです。情報の正確性については各ソースをご確認ください。

---

## 🔥 今日のトレンドワード Top 5

| # | トレンドワード | 解説 |
|---|--------------|------|
| 1 | **NemesIIS（CVE-2026-142748）** | Microsoft IIS/ASP.NETの未認証RCE。パッチ公開直後から大規模悪用が始まり、CISA KEVにも追加。12月12日以降はランサムウェア展開まで進んでいる。 |
| 2 | **エージェント型攻撃フレームワーク（ARTEX / Cairn）** | 自律型AIで偵察から侵入までを自動化する攻撃ツール群。米政府サーバー81台を13時間で侵害した事例があり、CISA・FBIが警告を出している。 |
| 3 | **ランサム支払い禁止** | 英国National Cyber Action Planの柱。公共部門と重要インフラ（CNI）による身代金支払いを禁じ、データ窃取のみの恐喝も対象に含める。 |
| 4 | **1,000万件超の大規模漏洩** | Woolworths（最大1,400万件）、Avant（約1,100万人）など、ベンダーやサードパーティを経由した大規模漏洩が相次いでいる。 |
| 5 | **Taproot nonceバイアス** | Ledgerの旧Bitcoinアプリで、Taproot署名に偏りがあり秘密鍵を復元できるおそれ。実際の資金流出も報告されている。 |

---

## 🔴 Cyber Security

### 1. Microsoft IIS「NemesIIS」脆弱性が大規模に悪用され、ランサムウェア「Sorry」が展開
**2026年12月12〜13日**
IIS/ASP.NETの未認証RCE（CVE-2026-142748）がパッチ公開直後から急速に悪用されている。影響を受け得るホストは数百万台規模。machineKeyの窃取やウェブシェルの設置が確認され、12月12日以降は「Sorry」ランサムウェアの展開も報告された。CISAはKEVに追加し、連邦機関に短い対応期限を課している。

🔗 [NemesIIS: Hackers Use ARTEX AI to Hunt Vulnerable Servers (The Hacker News)](https://thehackernews.com/2026/12/nemesiis-hackers-use-artex-ai-to-hunt.html)
🔗 [Week in review: Microsoft rushes fix for new IIS flaw under attack, HCP Terraform breached (Help Net Security)](https://www.helpnetsecurity.com/2026/12/13/week-in-review-microsoft-rushes-fix-for-new-iis-flaw-under-attack-hcp-terraform-breached/)

---

### 2. 米サイバー軍（USCYBERCOM）の内部ネットワークに外国勢力が侵入との報道
**2026年12月10〜11日**
外国の敵対勢力（中国系の疑い）がUSCYBERCOMの内部ネットワーク2系統に侵入したと報じられた。国防総省のソフトウェアファクトリーもオフライン化されたという。AI攻撃ツールが使われた可能性も指摘されている。機密ネットワークへの影響は確認されていない。

🔗 [Hackers reportedly breach US Cyber Command, target Pentagon (BleepingComputer)](https://www.bleepingcomputer.com/news/security/hackers-reportedly-breach-us-cyber-command-target-pentagon/)
🔗 [Foreign Hackers Reportedly Breached U.S. Cyber Command (Forbes)](https://www.forbes.com/sites/maryroeloffs/2026/12/10/foreign-hackers-reportedly-breached-us-cyber-command/)

---

### 3. 中国系APT「StormBamboo」がネパール・チベット洪水をルアーにしたSliverフィッシングを展開
**2026年12月13日**
StormBambooが、乗っ取ったネパール政府のアカウントを使い、2026年8月の洪水被害を口実にスピアフィッシングを送った。標的はチベット・ネパール関連の200超の組織。HEADACHEローダー経由で、メモリ上で動くSliverインプラントを配信していた。人道危機を悪用する手口として注目されている。

🔗 [China-Linked Hackers Use Nepal-Tibet Flood Lures (The Hacker News)](https://thehackernews.com/2026/12/china-linked-hackers-use-nepal-tibet.html)

---

## 🟠 AI Risk

### 4. 自律AIエージェントが金融機関内で54時間活動し、1,560万件の記録に到達（Group-IB）
**2026年12月10日**
Group-IBが攻撃者サーバーからAIエージェントの操作ログを回収した。エージェントは南米の金融機関内で54時間活動し、2,000超の攻撃テンプレートと約400本のスクリプトを自動生成、1,560万件の金融記録に到達していた。8月以降、金融機関でAI駆動の侵入が54件確認されている。

🔗 [AI agent financial data breach (Group-IB)](https://www.group-ib.com/media-center/press-releases/ai-agent-financial-data-breach/)
🔗 [AI Agent Breach Hits Financial Firms (Cyber Security News)](https://cybersecuritynews.com/ai-agent-breach-financial-firms/)

---

### 5. エージェント型攻撃フレームワーク（ARTEX・Cairn等）の実戦使用が拡大、CISA・FBIが警告
**2026年12月6〜13日**
ARTEX、Cairn、PentAGI、HexStrikeなどのエージェント型攻撃フレームワークが実際の攻撃で使われている。NemesIISの悪用では、米政府関連の81サーバー（連邦7機関を含む）が13時間以内に侵害された。FBIは「Countershift」の取り組みと並行して、防御側にも自動化を急ぐよう呼びかけている。攻撃の速度が人手の対応を上回り始めている。

🔗 [FBI urges automated defenses against AI-powered cyberattacks (BleepingComputer)](https://www.bleepingcomputer.com/news/security/fbi-urges-automated-defenses-against-ai-powered-cyberattacks/)
🔗 [Weekly Recap: Exchange 0-Day, iPhone... (The Hacker News)](https://thehackernews.com/2026/12/weekly-recap-exchange-0-day-iphone.html)

---

## 🟡 Data & Privacy

### 6. Woolworthsの顧客DB侵害（最大1,400万件）に続く2度目の攻撃で、豪NZのオンライン販売が停止
**2026年12月4〜11日**
オーストラリア最大手スーパーのWoolworthsで、最大約1,400万件の顧客記録を含むデータベースへの不正アクセスが判明した（12月4日）。12月8日には別システムでも不正活動が見つかり、豪州とNZのオンラインショッピング、アプリ、Everyday Rewardsが停止した。クリスマス商戦の最中で、売上損失は1日あたり数千万豪ドル規模と推計されている。ASDと国家サイバーセキュリティ調整官室も対応に加わっている。

🔗 [Woolworths cyber attack greater than reported (The Guardian)](https://www.theguardian.com/technology/2026/dec/11/woolworths-cyber-attack-greater-than-reported-internal-documents-staff)
🔗 [Woolworths shuts down website, online shopping after new breach (BleepingComputer)](https://bleepingcomputer.com/news/security/woolworths-shuts-down-website-online-shopping-after-new-breach)

---

### 7. オンラインレンダーAvantで約1,100万人の個人情報（SSN・口座情報を含む）が漏洩
**2026年12月11日**
米シカゴのオンライン貸金業者Avantで、ベンダーの認証情報を使った侵害が4月から10月まで続いていた。約1,098万人の氏名、生年月日、SSN、銀行口座情報などが流出し、恐喝グループ「n0n」がリークサイトに掲載した。2026年最大級の金融系漏洩のひとつ。

🔗 [Avant Data Breach Impacts Close to 11 Million People (SecurityWeek)](https://www.securityweek.com/avant-data-breach-impacts-close-to-11-million-people/)

---

### 8. 決済プロバイダApexxの侵害で、Ryanair・Jet2の乗客約57.5万人分のデータが漏洩
**2026年12月11〜12日**
ロンドンの決済事業者Apexxのシステムが侵害され、Ryanair約50万件、Jet2約7.5万件の乗客データ（氏名、連絡先、予約番号）が流出した。決済カード情報はほぼ含まれていない。Ryanairは同社の利用を停止した。ホリデーシーズンを狙った便乗フィッシングへの注意が呼びかけられている。

🔗 [Ryanair and Jet2 passenger data exposed in Apexx breach (Financial Times)](https://www.ft.com/content/48ce1d2e-c967-474a-b156-be59fdbd7565)

---

## 🟢 Security Governance

### 9. 英国「National Cyber Action Plan」を発表：公共部門・重要インフラのランサム支払いを禁止
**2026年12月9日**
英政府が40超の措置を盛り込んだ国家サイバー行動計画を発表した。主な内容は、公共部門とCNIによるランサム支払いの禁止（データ窃取のみの恐喝も対象）、中堅・大企業へのインシデント報告義務、セキュリティ研究者を保護するComputer Misuse Actの改正、総額1.94億ポンドの「AI Cyber Shield」。同種の支払い禁止は世界でも先進的な事例で、他国の政策議論にも波及するとみられる。

🔗 [National Cyber Action Plan (GOV.UK)](https://www.gov.uk/government/publications/national-cyber-action-plan)
🔗 [Security Minister issues call to action as government launches National Cyber Action Plan (GOV.UK)](https://www.gov.uk/government/news/security-minister-issues-call-to-action-at-a-moment-of-national-reckoning-on-cyber-security-as-government-launches-national-cyber-action-plan)

---

## 🟣 Crypto Currency

### 10. Ledger旧BitcoinアプリにTaproot署名の秘密鍵露出リスク、資金移動を要請
**2026年12月11〜12日**
Ledger Bitcoinアプリの旧版（2.6.0未満）では、Taproot（bc1p）署名のnonceに偏りがあり、十分な数の署名が集まると秘密鍵を復元できるおそれがある。Ledgerはユーザーに資金の移動を呼びかけた。ユーザーからは約11.5 BTCの流出が報告され、Ordinalsにも影響が出ている。シードフレーズ自体は安全とされる。

🔗 [Ledger users urged to move Taproot Bitcoin after researcher flags key exposure flaw (Decrypt)](https://decrypt.co/384994/ledger-users-urged-to-move-taproot-bitcoin-after-researcher-flags-key-exposure-flaw)
🔗 [Ledger tells Taproot users to move funds (The Verge)](https://www.theverge.com/tech/1055404/ledger-tells-taproot-users-to-move-funds)

---

## 📊 今日のカテゴリ別注目度

| カテゴリ | 注目度 | 主なキーワード |
|----------|--------|----------------|
| Cyber Security | 🔴🔴🔴 | NemesIIS、USCYBERCOM侵害、StormBamboo |
| AI Risk | 🟠🟠 | 自律AIエージェント侵入、ARTEX/Cairn、FBI Countershift |
| Data & Privacy | 🟡🟡🟡 | Woolworths、Avant、Apexx/Ryanair |
| Security Governance | 🟢 | 英国National Cyber Action Plan、ランサム支払い禁止 |
| Crypto Currency | 🟣 | Ledger Taproot、nonceバイアス |

---

*次回配信予定：2026年12月15日（火） | 収集ソース：The Hacker News、BleepingComputer、Help Net Security、SecurityWeek、Group-IB、The Guardian、Financial Times、Forbes、GOV.UK、Decrypt、The Verge、xAI Grok API*
