# セキュリティトレンド Top 10 ニュース
**配信日：2026年12月4日（金）**

> ⚠️ この記事はClaude AIとxAI Grok API（話題性分析）を組み合わせて収集・編集したものです。情報の正確性については各ソースをご確認ください。

---

## 🔥 今日のトレンドワード Top 5

| # | トレンドワード | 解説 |
|---|--------------|------|
| 1 | **AI攻撃フレームワーク（AOF）** | ARTEXやCAIRNなど、AIエージェントで偵察から侵入までを自動化する攻撃基盤。CISAが連邦機関や重要インフラへの攻撃で多数の使用を確認したと警告した。 |
| 2 | **ReLeak** | Microsoft 365 Copilotに見つかった3つのゼロクリック情報窃取チェーン。未開封のメールだけで社内のメールやファイルが外部へ漏れうる。 |
| 3 | **ランサム支払い禁止** | 英国が公共部門と重要インフラに身代金の支払いを禁じ、事業者に72時間以内の報告を義務づける。「世界初」とうたう規制。 |
| 4 | **ポスト量子暗号（PQC）移行** | AIが暗号の数学的基盤に理論的な攻撃を見つけたことを受け、米政府と大手テック8社がNIST承認PQCへの移行を急ぐよう共同で呼びかけた。 |
| 5 | **ソフトウェアサプライチェーン** | 暗号資産取引所ツールを装った悪性PyPIパッケージなど、開発者を入口に資産や認証情報を狙う攻撃が続いている。 |

---

## 🔴 Cyber Security

### 1. CISA、AI攻撃フレームワーク「ARTEX」「CAIRN」による連邦機関・重要インフラへの攻撃多数を警告
**2026年12月2日〜3日**
CISAは、エージェント型AIで攻撃を自動化する「AI攻撃フレームワーク（AOF）」が、米連邦機関や重要インフラへの侵入に多数使われていると警告し、FBIなどと防御ガイダンスを公表した。11月のFBIによるARTEX警報に続くもので、侵入の速さと規模が従来の手作業による攻撃を大きく上回る点を強調している。正規の認証情報で「ログインする」攻撃が中心とされ、ID管理と異常検知の強化が求められる。

🔗 [CISA says numerous attacks on governments used ARTEX, CAIRN AOFs (The Record)](https://therecord.media/cisa-says-numerous-attacks-on-govs-artex-cairn-aofs)
🔗 [CISA warns of hackers using AI tools to target federal agencies (BleepingComputer)](https://bleepingcomputer.com/news/security/cisa-warns-of-hackers-using-ai-tools-to-target-federal-agencies)
🔗 [Federal agencies targeted in AI-assisted attacks as CISA, FBI release guidance (SecurityWeek)](https://www.securityweek.com/federal-agencies-targeted-in-ai-assisted-attacks-as-cisa-fbi-release-guidance/)

---

### 2. Accenture、INCランサムウェアのデータ窃取主張に回答　影響は「1顧客の環境に限定」
**2026年12月3日**
ランサムウェア集団INCが、コンサルティング大手Accentureから約35GBのデータを盗んだとリークサイトで主張した。Accentureは調査中としたうえで、影響は1つの顧客環境に限られると説明している。前日にはFoxconnもWhiteArmorによる侵害を認めており、大手企業を狙う恐喝型攻撃が相次いでいる。

🔗 [Accenture responds to INC ransomware group's data theft claims (SecurityWeek)](https://www.securityweek.com/accenture-responds-to-inc-ransomware-groups-data-theft-claims/)

---

### 3. vBulletinの認証不要RCE「CVE-2026-61511」に公開エクスプロイト　早急な更新を
**2026年12月3日**
フォーラムソフトvBulletinで、ログインなしでリモートからコードを実行できる重大な脆弱性CVE-2026-61511が修正され、直後にPoCエクスプロイトが公開された。公開AJAXテンプレートから`eval()`に到達する経路が原因とされる。公開PoCがあるため悪用が広がるおそれが高く、運用者は修正版への更新が必要だ。同時期にJetBrains TeamCityの認証バイパスやMitel MiCollabなどの悪用も報告されている。

🔗 [vBulletin fixes critical pre-auth RCE flaw with public exploit (BleepingComputer)](https://www.bleepingcomputer.com/news/security/vbulletin-fixes-critical-pre-auth-rce-flaw-with-public-exploit/)
🔗 [CVE-2026-61511 (SentinelOne Vulnerability Database)](https://www.sentinelone.com/vulnerability-database/cve-2026-61511/)

---

## 🟠 AI Risk

### 4. Microsoft 365 Copilotに3つのゼロクリック情報窃取チェーン「ReLeak」
**2026年12月3日**
Cato Networksの研究チームは、Microsoft 365 Copilotのプロンプトインジェクション対策を回避し、ユーザーが開いていないメールだけで社内のメールやファイルの機密情報を外部へ送り出せる3つの攻撃チェーン「ReLeak」を公表した。Microsoftは修正済みで、実際の被害は確認されていない。2025年のEchoLeakに続き、エージェント型AIアシスタントが組織データの新たな漏えい経路になることをあらためて示した。

🔗 [ReLeak: Three zero-click data exfiltration chains in Microsoft 365 Copilot (Cato Networks)](https://www.catonetworks.com/blog/releak-three-zero-click-data-exfiltration-chains-in-microsoft-365-copilot/)
🔗 [Zero-click attacks in Microsoft 365 Copilot enabled data theft (BleepingComputer)](https://www.bleepingcomputer.com/news/security/zero-click-attacks-in-microsoft-365-copilot-enabled-data-theft/)

---

## 🟡 Data & Privacy

### 5. 米資産運用Osaic Wealthでデータ侵害、約330万人の社会保障番号などが流出
**2026年12月2日〜3日**
米国の独立系ブローカーディーラー大手Osaic Wealthは、約330万人の個人情報が流出したと通知した。社会保障番号などの機微な情報が含まれる。Osaicは過去にもサイバー対策の不備でFINRAから罰金を科されており、金融業界のデータ管理体制が問われている。

🔗 [Osaic Wealth data breach impacts personal info of 3.3 million people (BleepingComputer)](https://www.bleepingcomputer.com/news/security/osaic-wealth-data-breach-impacts-personal-info-of-33-million-people/)
🔗 [Osaic Wealth Data Breach Affects 3.3 Million Individuals (SecurityWeek)](https://www.securityweek.com/osaic-wealth-data-breach-affects-3-3-million-individuals/)

---

### 6. ロッテルダム港湾公社で従業員データ流出の調査　大規模個人情報漏えいの通知が続く
**2026年12月3日**
欧州最大の港を運営するロッテルダム港湾公社が、従業員情報が流出した可能性のあるデータ侵害を調査していると明らかにした。今週はほかにも、米メンタルヘルス大手LifeStance Healthの患者記録流出の主張や、決済処理事業者からの約73.7万件のカード情報窃取など、大規模な漏えいが続いている（Grok分析より、詳細は続報待ち）。

🔗 [Port of Rotterdam Authority investigates data breach exposing employee info (BleepingComputer)](https://www.bleepingcomputer.com/news/security/port-of-rotterdam-authority-investigates-data-breach-exposing-employee-info/)

---

## 🟢 Security Governance

### 7. 英国、公共部門と重要インフラのランサムウェア支払いを禁止へ　72時間以内の報告も義務化
**2026年12月3日**
英国政府は、病院・学校・地方自治体・電力・交通などの公共部門と重要国家インフラによる身代金の支払いを禁じる「世界初」の措置を発表した。あわせて、一定規模以上の企業には攻撃を受けてから72時間以内の報告を義務づける。攻撃者の収益源を断つねらいだが、支払いでしか復旧できない場合の業務継続をどう担保するかが課題として指摘されている。

🔗 [Government to make UK hardest place in the world to conduct ransomware cyber attacks (GOV.UK)](https://www.gov.uk/government/news/government-to-make-uk-hardest-place-in-the-world-to-conduct-ransomware-cyber-attacks-by-introducing-first-of-its-kind-ban)
🔗 [UK to ban ransomware payments for public sector, critical infrastructure orgs (Help Net Security)](https://www.helpnetsecurity.com/2026/12/03/uk-ransomware-payments-ban/)
🔗 [UK to Ban Ransom Payments & Mandate Incident Reporting (Dark Reading)](https://www.darkreading.com/cybersecurity-operations/uk-ban-ransom-payments-mandate-incident-reporting)

---

### 8. 米政府と大手テック8社、ポスト量子暗号への移行加速を共同で呼びかけ
**2026年12月3日**
NSA・CISA・国家サイバー長官室（ONCD）と、Amazon、Anthropic、Apple、Google、Microsoft、OpenAIなど大手テック8社が、NIST承認のポスト量子暗号（PQC）へ早急に移行するよう共同声明で呼びかけた。AIモデルが現行のPQCの数学的基盤に理論的な攻撃を見つけたことがきっかけで、実用的な脅威はまだ先とされる。それでも各国政府と業界の移行計画の前倒しを促す動きとなっている。

🔗 [Governments, tech giants urge faster transition to post-quantum cryptography (SecurityWeek)](https://www.securityweek.com/governments-tech-giants-urge-faster-transition-to-post-quantum-cryptography/)

---

## 🟣 Crypto Currency

### 9. 暗号資産取引所ツールを装う悪性PyPIパッケージ8件　依存関係を「鍵」にマルウェアを起動
**2026年12月3日**
暗号資産取引所LighterやAsterの開発ツールを装った8つの悪性PyPIパッケージが見つかった。特定のPython依存関係がそろったときだけマルウェアを起動する「DevGating」と呼ばれる手法で検知を避け、偽のGitHubリポジトリをクローンさせて開発者の環境を狙う。取引ボットや自動売買を開発するユーザーは、パッケージの出所を確認する必要がある。

🔗 [The Hacker News（PyPI悪性パッケージ報道、12月3日）](https://thehackernews.com/)

---

### 10. DeFiプロトコルHydrationでエクスプロイト、約223万ドルが流出
**2026年12月2日〜3日**
Polkadot系のDeFiプロトコルHydrationが攻撃を受け、約223万ドル相当の資産が流出した。攻撃者はETHを外部へ移しており、プロジェクト側はオンチェーンで報奨金（バウンティ）を提示して返還を求めている。前日のApeChainの不正ミントに続いて、小〜中規模のDeFi被害が相次いでいる。

🔗 [DeFi Protocol Hydration Hit by Exploit, $2.23M Stolen (KuCoin News)](https://www.kucoin.com/news/flash/defi-protocol-hydration-hit-by-exploit-2-23m-stolen)
🔗 [Hydration Hack News: ETH Outflow Shocks DeFi (CoinGabbar)](https://www.coingabbar.com/en/hydration-hack-news-eth-outflow-bounty-message-hdx-price)

---

## 📊 今日のカテゴリ別注目度

| カテゴリ | 注目度 | 主なキーワード |
|----------|--------|----------------|
| Cyber Security | 🔴🔴🔴 | ARTEX/CAIRN, AOF, Accenture, INC, vBulletin CVE-2026-61511 |
| AI Risk | 🟠 | ReLeak, Microsoft 365 Copilot, ゼロクリック |
| Data & Privacy | 🟡🟡 | Osaic Wealth 330万人, ロッテルダム港, 大規模漏えい |
| Security Governance | 🟢🟢 | 英国ランサム支払い禁止, 72時間報告, PQC共同声明 |
| Crypto Currency | 🟣🟣 | PyPI DevGating, Hydration, DeFiエクスプロイト |

---

*次回配信予定：2026年12月5日（土） | 収集ソース：The Record, BleepingComputer, SecurityWeek, Cato Networks, GOV.UK, Help Net Security, Dark Reading, SentinelOne, The Hacker News, KuCoin News, CoinGabbar、xAI Grok API*
