# セキュリティトレンド Top 10 ニュース
**配信日：2026年12月30日（水）**

> ⚠️ この記事はClaude AIとxAI Grok API（話題性分析）を組み合わせて収集・編集したものです。情報の正確性については各ソースをご確認ください。

---

## 🔥 今日のトレンドワード Top 5

| # | トレンドワード | 解説 |
|---|--------------|------|
| 1 | **認証情報の悪用** | Google、小学館の侵入はいずれも認証情報が関係。Citrixでは保管されていた認証情報が盗まれた。 |
| 2 | **AIモデルの窃取** | GoogleがGemini 4の一部コードの盗難を公表した。AI企業のモデルそのものが標的になっている。 |
| 3 | **保管した秘密の総入れ替え** | Citrixの端末管理、Ansible Galaxyの侵害で、パスワードやトークンの再発行が必要になった。 |
| 4 | **12月31日期限** | SonicWallの米政府機関向け対処期限と、米AI企業の安全監査体制づくりの期限が重なる。 |
| 5 | **AIと攻撃の高速化** | PaperCutへの攻撃は「AI支援」とされ、Ansible Galaxyでも攻撃の速さからAI利用が疑われている。 |

---

## 🔴 Cyber Security

### 1. Ansible Galaxyがゼロデイで侵害され停止　管理者認証情報や各種トークンが漏れる
**2026年12月7日侵入・26日公表・29日報道**
自動化ツールAnsibleの共有レジストリGalaxyで、取り込み処理の未知の欠陥が悪用され、本番環境に侵入された。調査会社Lavaによると、管理者の認証情報、31件のAPIトークン、62件のGitHubトークン、AWSの鍵などがログに露出した。速さからAI利用の可能性も指摘されるが、確定していない。12月7日以降に取得したコレクションの改ざん確認、公開用トークンの再発行、GitHub側の「Ansible Galaxy」連携の取り消しが推奨されている。

🔗 [Red Hat takes Ansible Galaxy offline following security breach（BleepingComputer）](https://www.bleepingcomputer.com/news/security/red-hat-takes-ansible-galaxy-offline-following-security-breach/)

---

### 2. SonicWall SMA1000の認証回避、悪用を確認　米政府機関の期限は31日
**2026年12月28日KEV追加**
リモートアクセス装置SMA1000の管理APIに、ログインなしで設定を読み書きできる欠陥（CVE-2026-152654、CVSS 9.8）がある。米CISAは悪用を確認した脆弱性の一覧（KEV）に追加し、政府機関に31日までの対処を求めた。12.4.3-03670以前の12.4系が対象で、12.4.3-04052以降で修正される。更新しても攻撃者が加えた変更は元に戻らないため、設定の点検も必要だ。

🔗 [SonicWall SMA 1000 authentication bypass CVE-2026-152654 is now exploited（HOL）](https://hol.org/blog/sonicwall-sma1000-152654-auth-bypass)

---

### 3. 【続報】PaperCutが修正版を公開　7件を修正、うち2件は深刻度9.2
**2026年12月29日**
悪用中のゼロデイに対応する26.0.8と25.0.15が公開された。修正は7件。同社によると、攻撃は最大4件を連鎖させて遠隔でのコード実行に至った。一部の発見にはAnthropicの脅威対策チームが協力した。24系以前には修正がないため移行が必要。適用と確認が済むまで外部からの接続を遮断し、侵害が疑われる場合はサーバーを作り直して正常なバックアップから復元する。

🔗 [PaperCut patches seven flaws exploited in zero-day attacks（BleepingComputer）](https://www.bleepingcomputer.com/news/security/papercut-patches-seven-flaws-exploited-in-zero-day-attacks/)

---

### 4. 独Phoenix Contactにサイバー攻撃　データ窃取を確認、ITシステムを停止
**2026年12月26日発生・28日公表**
産業用オートメーション大手のPhoenix Contactは、攻撃の形跡がランサムウェアの準備を示していると公表した。データが盗まれたが、重要な業務データが含まれる兆候は現時点でないという。予防的にITシステムを止めたため業務に影響が出ており、制限は今週いっぱい続く見込み。取引のある製造業や重要インフラ事業者は、続報と納期への影響を確認したい。

🔗 [IT Security Incident at Phoenix Contact（Phoenix Contact）](https://www.phoenixcontact.com/en-us/events-and-news/news/it-security-incident-at-phoenix-contact)

---

## 🟠 AI Risk

### 5. GoogleのGemini 4のコードが盗まれる　クリスマスにテスト環境へ侵入
**2026年12月24〜25日発生・29日公表**
Googleは、独立したクラウド上のテスト環境に侵入され、Gemini 4 HydrogenとCarbonの一部バージョンのコードをコピーされたと発表した。従業員の認証情報に関わる欠陥が悪用された。モデルの改ざん、内部関係者の関与、顧客データや学習データへのアクセスの形跡はないという。盗まれた範囲の詳細は明らかにされていない。自社でモデルを扱う組織は、検証環境の認証情報と保管物を本番並みに管理したい。

🔗 [Google Confirms Hackers Stole Gemini 4 AI Model Code（The Hacker News）](https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html)
🔗 [Google says hacker stole code of two Gemini AI models（Arab News / Reuters）](https://www.arabnews.com/world/google-says-hacker-stole-code-of-two-gemini-ai-models-in-data-breach-3018233)

---

### 6. ByteDanceのAIエージェントUI-TARSに悪用　修正版はnpmに未公開
**2026年12月26日悪用一覧に追加・29日報道**
UI-TARS-desktopの部品に、認証なしでコマンドを実行される欠陥（CVE-2026-81735、CVSS 10.0）があり、VulnCheckが悪用を確認した。GitHub上では修正されたが、npmの配布版は1.2.4のままで、リポジトリは読み取り専用になった。別の欠陥（DNSリバインディング）は未修正。利用中なら`--port`や`--host`を付けない標準入出力方式に切り替え、外部から到達できたサーバーは侵害を前提に鍵を交換したい。

🔗 [Hackers Exploit CVSS 10 ByteDance UI-TARS Vulnerability（GBHackers）](https://gbhackers.com/bytedance-ui-tars-vulnerability/)

---

## 🟡 Data & Privacy

### 7. Citrixの端末管理クラウドに侵入　全顧客に認証情報の交換を要請
**2026年12月24日発生・28日公表**
Citrix Endpoint Managementのクラウドが、サポート切れ部品Apache Axis 1.4の既知の欠陥（CVE-2026-90436）で侵入され、顧客データがコピーされた。端末の位置履歴に加え、Active DirectoryやEntra IDのパスワード、Wi-Fi・VPNのパスワード、証明書などが含まれ得る。影響は一部顧客だが、同社は全クラウド顧客に交換を求めている。通知がなくても対応し、24日以降の不審な操作も確認したい。

🔗 [Citrix Says Hacker Stole Customer Data in Endpoint Management Cloud Breach（The Hacker News）](https://thehackernews.com/2026/12/citrix-says-hacker-stole-customer-data.html)

---

### 8. 小学館で約228万人に漏えいのおそれ　管理者の認証情報を悪用される
**2026年12月25日検知・29日公表**
小学館は、「小学館ID」などのシステムが不正アクセスを受け、メールアドレスや氏名などが漏えいした可能性があると発表した。クレジットカード情報は含まれない。228万人は調査段階の推計で、確定した漏えい人数ではない。停止していた小学館IDは再開した。同社はメールなどでパスワードやカード情報の入力を求めないとしており、同社をかたる連絡に注意したい。

🔗 [小学館、管理者の認証情報悪用で侵入　推計約228万人に漏えいのおそれ（ビジネス+IT）](https://www.sbbit.jp/article/cont1/189786)
🔗 [小学館、228万人の個人情報漏洩か（日本経済新聞）](https://www.nikkei.com/article/DGXZQOUC293CQ0Z21C26A2000000/)

---

## 🟢 Security Governance

### 9. 米AI企業の外部監査体制、期限は12月31日　ホワイトハウス合意の最初の節目
**2026年12月31日期限（米国）**
Google、OpenAI、Anthropicなど6社は、31日までに社内の安全監視チームを設け、外部監査者を起用し、技術的管理策の工程表を示すと合意した。業界団体は23日、AmazonとMicrosoftを含む8社が外部評価者を確保する見通しを示した。合意は自主的なもので罰則はなく、監査の完了期限も定めていない。利用企業は、各社が誰を起用し、どこまで調べさせるかを確認したい。

🔗 [AI labs agree to hire external safety auditors by 31 December（The Next Web）](https://thenextweb.com/news/ai-safety-auditors-deadline-trump-task-force-accord)
🔗 [All eight AI firms to have outside safety assessors by 31 December, group says（CASRAI）](https://casrai.org/news/frontier-model-forum-accord-external-assessors-december-31-2026)

---

## 🟣 Crypto Currency

### 10. 韓国情報機関「北朝鮮の今年の暗号資産窃取は9.3兆ウォン」
**2026年12月29日**
韓国の国家情報院は年次評価で、北朝鮮が2026年に海外の暗号資産企業から約9.3兆ウォン（報道換算で約69.5億ドル、過去最高）を盗んだと発表した。10月のBinanceへの攻撃も含む。被害企業ごとの額や算出方法は公表していない。2027年も金銭目的の攻撃が続くと予測し、自律型AIツールの悪用にも警戒を呼びかけた。暗号資産事業者は、採用を装う接触や端末の侵害への対策を見直したい。

🔗 [South Korea says North Korea stole nearly $7B in crypto in 2026（crypto.news）](https://crypto.news/north-korea-crypto-theft-7-billion-2026-south-korea/)

---

## 📊 今日のカテゴリ別注目度

| カテゴリ | 注目度 | 主なキーワード |
|----------|--------|----------------|
| Cyber Security | 🔴🔴🔴🔴 | Ansible Galaxy、SonicWall、PaperCut、Phoenix Contact |
| AI Risk | 🟠🟠 | Gemini 4、UI-TARS |
| Data & Privacy | 🟡🟡 | Citrix、小学館 |
| Security Governance | 🟢 | AI安全監査の期限 |
| Crypto Currency | 🟣 | 北朝鮮、国家情報院 |

---

*次回配信予定：2026年12月31日（木） | 収集ソース：BleepingComputer、HOL、Phoenix Contact、The Hacker News、Arab News、GBHackers、ビジネス+IT、日本経済新聞、The Next Web、CASRAI、crypto.news、xAI Grok API*
