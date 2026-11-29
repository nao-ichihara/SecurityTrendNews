# セキュリティトレンド Top 10 ニュース
**配信日：2026年11月30日（月）**

> ⚠️ この記事はClaude AIとxAI Grok API（話題性分析）を組み合わせて収集・編集したものです。情報の正確性については各ソースをご確認ください。

---

## 🔥 今日のトレンドワード Top 5

| # | トレンドワード | 解説 |
|---|--------------|------|
| 1 | **NFS2ROOT（CVE-2026-99362）** | Linuxカーネルのnfsdに12年間潜んでいたヒープオーバーフロー。TCP 2049に届けば認証なしでroot権限を奪える。カーネル3.16以降が対象。 |
| 2 | **exploit_agent** | Google GTIGが「実環境で初めて確認した完全自律型の脆弱性研究・悪用フレームワーク」と報告。パッチ公開から数時間でエクスプロイト化できる段階に入った。 |
| 3 | **KARTE不正アクセス** | プレイドのKARTE侵害は約2,200社に波及。ニューバランス最大374万件、ワールド最大932万件と、利用企業の発表が出るたびに影響規模が膨らんでいる。 |
| 4 | **3日パッチ期限（CI Fortify）** | ホワイトハウスが打ち出した連邦機関向けの包括策。高リスク脆弱性は3日以内の修正を義務化し、CISAの増員も進める。 |
| 5 | **開発基盤の認証トークン窃取** | SAPは従業員トークンを使われGitHub上のコードを改ざんされ、PolinRiderは7,600超のリポジトリを汚染した。開発者アカウントとリポジトリが主戦場になっている。 |

---

## 🔴 Cyber Security

### 1. Linux NFSサーバーに12年物の未認証root奪取脆弱性「NFS2ROOT」（CVE-2026-99362）
**2026年11月27日（続報11月29日）**
Linuxカーネルのnfsdに、2014年のカーネル3.16から存在したヒープバッファオーバーフローが見つかった。nfsd v4.1/4.2が有効でTCP 2049に到達できれば、認証なしでrootとしてコードを実行できる（CVSS 9.8）。仏ANSSIの研究者が8月に修正を提出し、OpenSecが完全なリモートroot攻撃コードを作成している。実環境での悪用は未報告。6.12.117／6.18.61／7.3.2以降へ更新して再起動するか、2049番ポートを遮断する必要がある。

🔗 [New NFS2ROOT Linux flaw can let attackers gain root privileges (BleepingComputer)](https://www.bleepingcomputer.com/news/security/new-nfs2root-linux-flaw-can-let-attackers-gain-root-privileges/)
🔗 [NFS2ROOT: 12-Year-Old Linux NFS Flaw Gives Attackers Root (Security Affairs)](https://securityaffairs.com/204204/security/nfs2root-12-year-old-linux-nfs-flaw-gives-attackers-root.html)

---

### 2. SAPがサイバー攻撃を確認、従業員の認証トークンでGitHub上のソースコードを複製・改ざんか
**2026年11月27日**
独シュピーゲル誌の報道を受け、SAPは開発インフラを狙ったインシデントを調査中だと認めた。報道によれば、攻撃者は従業員の認証トークンを入手し、GitHub上のソースコードをコピー・改変した。SAPは「顧客の業務データへの不正アクセスの証拠はない」と説明している。署名鍵の差し替え、GitHubアクセスの制限、開発自動化の一時停止を実施したとされる。改ざんされたコードが顧客に届いたという報告はないが、ERP大手のサプライチェーンへの影響が注視されている。

🔗 [SAP Confirms Cyberattack, Source Code Reportedly Compromised (SecurityWeek)](https://www.securityweek.com/sap-confirms-cyberattack-source-code-reportedly-compromised/)
🔗 [SAP security incident: stolen tokens raise supply chain concerns (Security Affairs)](https://securityaffairs.com/204121/data-breach/sap-security-incident-stolen-tokens-raise-supply-chain-concerns.html)

---

### 3. 北朝鮮系「PolinRider」、7,600超のGitHubリポジトリを汚染、C2はイーサリアム取引に隠す
**2026年11月26日**
Apiiroの推計では、PolinRiderは2,330アカウントが所有する7,609以上のリポジトリに感染しており、多くは実在する開発者のものだ。仕込まれたPythonローダーはutilsパッケージやconftest.pyに潜み、import時に最新の自己送金イーサリアム取引を読み取ってJavaScriptとして実行する（NullReceiver手法）。C2のIPはウォレットアドレスに埋め込まれているため、サーバーを止めても攻撃は止まらない。VS CodeやCursorに常駐するRATが確認されており、北朝鮮の「Contagious Interview」作戦と並行するサブクラスターとみられている。

🔗 [North Korea-Linked PolinRider Poisons Over 7,600 GitHub Repositories to Spread Malware (The Hacker News)](https://thehackernews.com/2026/11/north-korea-linked-polinrider-poisons.html)

---

## 🟠 AI Risk

### 4. Google GTIG、完全自律型のAI攻撃フレームワーク「exploit_agent」を実環境で初確認
**2026年11月（続報11月29日）**
Google Threat Intelligence GroupはMandiantと共同のQ4 AI Threat Trackerで、LLMが脆弱性研究から悪用までを人手なしで行うフレームワーク「exploit_agent」を報告した。2026年7〜9月に、侵害されたステージングサーバー上で見つかった。PaperCutの脆弱性（CVE-2026-81578／CVE-2026-82078）は公開から24時間以内に悪用されている。ゼロデイ悪用は年初の月平均11件から8月には22件へ倍増した。「パッチ公開＝攻撃開始の合図」となる時間軸を前提に、修正運用を組み直す必要が出てきた。

🔗 [Google Threat Group Says AI Can Weaponize Patched Bugs Within Hours (TokenPost)](https://tokenpost.com/news/technology/64588)
🔗 [Google spots the first hacker AI system that finds and exploits flaws autonomously (CSO Online)](https://www.csoonline.com/article/4249595/google-spots-the-first-hacker-ai-system-that-finds-and-exploits-flaws-autonomously.html)

---

### 5. EU AI法、既存の生成AIに機械可読マーク義務の猶予が12月2日で終了
**2026年11月29日**
Digital Omnibus（規則(EU) 2026/1744）で追加された第111条(4)により、2026年8月2日より前に市場投入された生成AIシステムにも、12月2日までに第50条(2)の機械可読マーキング（透かし・メタデータ）が義務付けられる。違反した場合の制裁金は最大1,500万ユーロまたは全世界売上高の3%。一部の画像・動画生成APIはまだ対象外で、旧モデルは標準以外のサンプリング設定で透かしが安定しないといったベンダー側の穴も指摘されている。提供者（provider）と導入者（deployer）の責任範囲を、契約で整理し直すよう求める声が出ている。

🔗 [EU AI Act Requires Machine-Readable Marks on Older GenAI (beri.net)](https://beri.net/article/eu-ai-act-article-50-2-marking-deadline-december-2-2026-legacy-generative-ai-systems-provider-vs-deployer-watermark-metadata-code-of-practice)

---

## 🟡 Data & Privacy

### 6. ニューバランスジャパン、委託先KARTEへの不正アクセスで最大約374万件の顧客情報に影響
**2026年11月26日（英語圏報道11月29日）**
プレイドのCX基盤「KARTE」への不正アクセスにより、公式オンラインストア会員の顧客番号・性別・生年月日・最終購入商品名（最大約374万件）と、ハッシュ化されたメールアドレス約12万件が漏えいした恐れがある。氏名・電話番号・カード情報・パスワードは含まれないとされる。プレイドによると侵入は11/13に始まり、影響は約2,200社に及ぶ。ワールド（最大932万件）、ミスターマックス（最大約180万件）など、利用企業の発表が相次いでいる。KARTEは2027年1月中旬から段階的に再開する予定。

🔗 [ニューバランス、最大374万件の情報漏洩 委託先へ不正アクセス（日本経済新聞）](https://www.nikkei.com/article/DGXZQOUC26C9A0W6A121C2000000/)
🔗 [ニューバランスジャパンがKARTE不正アクセスで最大約374万件の顧客情報漏えいを発表（サイバーセキュリティ.com）](https://cybersecurity-jp.com/news/118983)
🔗 [ワールド最大932万件、ニューバランス最大374万件 KARTE漏えい、企業で数字が膨らむ（ビジネス＋IT／Yahoo!ニュース）](https://news.yahoo.co.jp/articles/42c81a03f4d1b825ca2228660bf12fff67a2de08)

---

### 7. 韓国郵政（Korea Post）で書留郵便の利用者11万3千人超の個人情報が流出
**2026年11月28日**
韓国郵政事業本部は、海外IPからの攻撃者がオンライン郵便サービスの「受取場所変更」機能を悪用し、11/17〜11/24に配送中だった書留郵便の受取人の氏名・住所・電話番号が流出したと発表した。1日分の分析だけで法人を含む11万3,855人の被害が判明しており、全容は調査中。個人情報保護委員会と警察に届け出たうえで、受取場所変更とゲストログインを停止し、モバイルサイトへの海外IPからのアクセスを遮断した。11/29配信のKEPCO漏えいに続き、韓国の公共サービスで被害が続いている。

🔗 [Korea Post confirms data breach affecting at least 113,000 (The Korea Herald)](https://www.koreaherald.com/article/10952405)

---

## 🟢 Security Governance

### 8. ホワイトハウス、重要インフラ防衛の包括策を発表：高リスク脆弱性は3日以内に修正、CISAを大幅増員
**2026年11月25日（各紙報道11月26〜29日）**
連邦機関への侵害が相次いだことを受け、ホワイトハウスは「政府一体」の重要インフラ防衛策を発表した。CISAは200人超を増員済みで、さらに400人超を採用する計画。新プログラム「CI Fortify」を立ち上げ、連邦機関に高リスク脆弱性の3日以内の修正を義務付けた。人事面では、NSA長官兼サイバー軍司令官にJoshua M. Rudd大将を任命し、国家サイバー長官（ONCD）にKirsten Davies氏を指名した。DOJによる中国人ハッカー12人の起訴や、財務省によるランサムウェア関連の制裁もあわせて公表されている。

🔗 [President Trump Unleashes Whole-of-Government Effort to Protect America's Critical Infrastructure (The White House)](https://www.whitehouse.gov/releases/2026/11/president-trump-unleashes-whole-of-government-effort-to-protect-americas-critical-infrastructure/)
🔗 [Trump Orders Federal Cybersecurity Overhaul With 72-Hour Deadline to Fix Critical Vulnerabilities (YourNews)](https://yournews.com/2026/11/26/7283914/trump-orders-federal-cybersecurity-overhaul-with-72-hour-deadline-to-fix/)

---

### 9. ISACAが「COBIT 7」を公開、2019年以来の大改訂でAIリスクシナリオを追加
**2026年11月23日**
ISACAは、ITガバナンスのフレームワークCOBITを2019年以来の大幅改訂で「COBIT 7」とし、新しいデジタルプラットフォーム上で公開した。I&Tリスクプロファイルの設計要素にAIリスクシナリオを加え、実装方法ではAIとクラウドを考慮するようにした。3段階の評価ツールを備えたパフォーマンス管理・アセスメントモジュールを新設し、設計ガイドは4ステップから3ステップに簡素化した。「組織の健全性」と「情報・データ管理戦略」の2つの設計要素も新たに加わった。AIガバナンスを既存のIT統制にどう組み込むかの参照枠になりそうだ。

🔗 [COBIT 7 adds AI risk scenarios to ISACA's governance framework (Help Net Security)](https://www.helpnetsecurity.com/2026/11/23/isaca-cobit-7-released/)

---

## 🟣 Crypto Currency

### 10. BNBチェーンのPOTS Moneyで571万ドル流出、特権ガバナンスアカウントがIBSトークンを10億枚発行
**2026年11月29日**
BNBチェーン上のPOTS Moneyで、特権を持つガバナンスアカウントが10億枚のIBSトークンを発行（mint）してUSDTに換え、IBS/USDT流動性プールから約571万ドルが抜き取られた。Blockaidが11/29 04:59 UTCに攻撃を検知し、PeckShieldは盗まれたUSDTが単一ウォレットに集約されたことを追跡している。IBSの価格はほぼ100%下落した。攻撃者がガバナンス権限を入手した経路は不明で、攻撃アドレスの1つがプロトコル文書に記載された実行用アカウントと一致すると指摘されている。DeFiでは、鍵や特権アカウントの管理不備が引き続き最大の弱点になっている。

🔗 [POTS Money suffers $5.71 million exploit as IBS token price collapses on BNB Chain (crypto.news)](https://crypto.news/pots-money-ibs-exploit-bnb-chain/)

---

## 📊 今日のカテゴリ別注目度

| カテゴリ | 注目度 | 主なキーワード |
|----------|--------|----------------|
| Cyber Security | 🔴🔴🔴 | NFS2ROOT、SAPソースコード侵害、PolinRider |
| AI Risk | 🟠🟠 | exploit_agent、EU AI法第50条(2) |
| Data & Privacy | 🟡🟡 | KARTE（ニューバランス）、韓国郵政 |
| Security Governance | 🟢🟢 | CI Fortify・3日パッチ期限、COBIT 7 |
| Crypto Currency | 🟣 | POTS Money、ガバナンス権限悪用 |

---

*次回配信予定：2026年12月1日（火） | 収集ソース：BleepingComputer、Security Affairs、SecurityWeek、The Hacker News、TokenPost、CSO Online、beri.net、日本経済新聞、サイバーセキュリティ.com、Yahoo!ニュース、The Korea Herald、The White House、YourNews、Help Net Security、crypto.news、xAI Grok API*
