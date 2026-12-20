# セキュリティトレンド Top 10 ニュース
**配信日：2026年12月21日（月）**

> ⚠️ この記事はClaude AIとxAI Grok API（話題性分析）を組み合わせて収集・編集したものです。情報の正確性については各ソースをご確認ください。

---

## 🔥 今日のトレンドワード Top 5

| # | トレンドワード | 解説 |
|---|--------------|------|
| 1 | **NemesIIS → ランサムウェア「57秒」** | IISの未認証RCE（CVE-2026-142748）が、侵入から57秒でWeaxorランサムウェアが動き出す段階まで進んだ。少なくとも8つの攻撃グループが同じ公開エクスプロイトを使っている。 |
| 2 | **「AIチェルノブイリ」** | Google DeepMindで解釈可能性チームを率いたNeel Nandaが辞任し、AIの開発速度が安全研究を追い越していると警告した。安全研究者の業界離れを象徴する言葉になっている。 |
| 3 | **AI企業は自社の安全検査官ではない** | 4州の司法長官がOpenAI・Anthropic・Google・Metaなどを訴えた際の共同声明の一文。独立した第三者による監視をAI開発の前提にしようとする動きを表している。 |
| 4 | **メールゲートウェイ狙いの連続ゼロデイ** | Barracuda ESGで、11月以降3件目となる悪用中の脆弱性が見つかった。root権限を奪ったうえでログを消すため、パッチを当てるだけでなく侵害の痕跡調査も欠かせない。 |
| 5 | **サードパーティ経由の漏えい（Yotpo）** | レビュー基盤のYotpoが侵害され、Barnes & Nobleや欧州の小売各社の顧客データが流出した。自社が無事でも委託先から情報が漏れる、サプライチェーン型の事案。 |

---

## 🔴 Cyber Security

### 1. NemesIISの悪用が本格的なランサムウェア攻撃に、侵入から暗号化まで最短57秒
**2026年12月16日〜20日**
Microsoft IIS上のASP.NETにある未認証RCE「NemesIIS」（CVE-2026-142748、CVSS 9.8）は、12月8日のパッチ公開直後から悪用が始まり、その被害がランサムウェアに広がっている。ThreatDownは、侵入からWeaxorランサムウェアの実行まで57秒しかかからなかった事例を報告した。Sophosは12月8日〜13日だけで1,200超の顧客の1,600台超のIISサーバーを調査し、Weaxorと「Sorry」という2系統のランサムウェアを確認している。Acronisは同じ公開エクスプロイトを使う攻撃グループを少なくとも8つ数え、ESETは自動で感染を広げるワーム「NemesIIS Autohunt」を見つけた。CISAもKEVに登録したうえで警告を出している。パッチは当てた後にサーバーを再起動しないと効かず、サポート切れのWindows Server 2012 R2には修正が提供されない。

🔗 [CISA, cyber researchers warn of ransomware gangs using 'NemesIIS' bug（The Record）](https://therecord.media/cisa-researchers-warn-of-ransomware-gangs-exploiting-nemesIIS)
🔗 [Hackers turn NemesIIS exploit into ransomware attack in 57 seconds（CSO Online）](https://www.csoonline.com/article/4261231/hackers-turn-nemesiis-exploit-into-ransomware-attack-in-57-seconds.html)
🔗 [NemesIIS leads to multiple strains of ransomware（Sophos）](https://www.sophos.com/en-us/blog/nemesiis-leads-to-multiple-strains-of-ransomware)

---

### 2. Barracuda ESGで11月以降3件目の悪用中脆弱性、root権限を奪いログを消去
**2026年12月16日〜20日**
Barracudaは12月16日、Email Security Gatewayのメールログ関連エンドポイントに未認証のOSコマンドインジェクション（CVE-2026-151754、CVSS v4.0で9.2）があると公表した。すでに一部の機器で悪用され、攻撃者はroot権限を取り、永続化用のファイルを置き、ログを消していた。修正はパッチBNSF-40690（バージョン9.4.0.033）で、11月に出たCVE-2026-116606と-111560のパッチではこの脆弱性は直らない。CISAは12月17日にKEVへ追加し、連邦機関に12月20日までの対応を求めた。ログが消されている前提で、外部のログや通信記録から侵害の有無を確かめる必要がある。

🔗 [Barracuda Warns of Third Exploited ESG Vulnerability Since November（SecurityWeek）](https://www.securityweek.com/barracuda-warns-of-third-exploited-esg-vulnerability-since-november/)
🔗 [Attackers exploit Barracuda ESG flaw to gain root access, delete log entries（Help Net Security）](https://helpnetsecurity.com/2026/12/18/barracuda-esg-flaw-exploited-cve-2026-151754)

---

### 3. イランとの関連が疑われるスパイ活動「RandApp」、偽のAtlantic Council・CBS Newsのページで有識者を狙う
**2026年12月中旬**
Iruは、イラン政府とのつながりが疑われるスパイ活動「RandApp」の報告書を公開した。攻撃者はAtlantic Councilの会議ポータルやCBS Newsのゲスト招待フォームに似せた偽サイトを作り、偽のCloudflare認証（ClickFix型）を表示して、macOSのターミナルにコマンドを貼り付けさせる。これでmacOS向けとWindows向けのバックドアが入る。狙われているのは、シンクタンクの研究員、元政府高官、報道機関からコメントを求められる専門家など。RAND・Atlantic Council・CBS Newsの各組織そのものは侵害されていない。取材依頼や会議招待の手順を悪用するソーシャルエンジニアリングとして、政策分野の関係者は注意が必要。

🔗 [Suspected Iranian Hackers Use Fake Atlantic Council and CBS News Pages（The Hacker News）](https://thehackernews.com/2026/12/suspected-iranian-hackers-use-fake.html)
🔗 [Iranian hackers fake CBS News, Atlantic Council pages（CyberScoop）](https://cyberscoop.com/iranian-hackers-fake-cbs-news-atlantic-council-randapp-dotnetagent/)

---

## 🟠 AI Risk

### 4. Google DeepMindの解釈可能性チームの責任者Neel Nandaが辞任、「AIチェルノブイリ」を警告
**2026年12月18日〜20日**
Google DeepMindで3年間、機械論的解釈可能性（mechanistic interpretability）チームを率いたNeel Nandaが12月18日に辞任し、AIを外部から評価する非営利団体METRに移った。本人はXで「この分野がAIの安全性や解釈可能性を間に合うように解決できる見込みはない。AIの進歩が速すぎる」と述べ、開発を減速させて安全研究を急ぐよう訴えた。現在のアラインメント手法は「見える問題をひたすら塞いでいるだけ」で、思考過程（CoT）を監視できる期間も残り数カ月から1年ほどだという。今年はDeepMindのBilal ChughtaiやJosh Engelsなど、安全研究者の辞任が相次いでおり、フロンティアAIの開発体制そのものが改めて問われている。

🔗 [Google DeepMind's Interpretability Lead Neel Nanda Resigns（OfficeChai）](https://officechai.com/ai/google-deepminds-interpretability-lead-neel-nanda-resigns-says-ai-is-moving-too-fast-to-solve-ai-safety-in-time/)
🔗 [Top Google DeepMind Researcher Resigns With Warning of an 'AI Chernobyl'（IBTimes）](https://www.ibtimes.com/google-deepmind-researcher-warns-ai-chernobyl-3811094)

---

### 5. AIを使った攻撃が急増し、インシデント対応企業が被害企業を断り始める
**2026年12月上旬〜19日**
CrowdStrikeによると、AIを使った侵入は7月から11月までに91倍に増え、10月と11月だけで約600件に達した。Recorded FutureはAIを使った攻撃ツールを数千種類追跡しており、ツール1つあたり平均50の標的を狙っているという。Reutersが16社に聞いた調査では、10月の侵害調査件数は前年比で30〜100%増えており、Sygniaなど一部のインシデント対応企業は新規の依頼を断らざるを得なくなっている。オープンソースのAI攻撃フレームワーク「ARTEX」のように、人の手をほとんど介さずに複数の手順をこなすエージェント型ツールが無料で手に入ることが背景にある。パッチ適用までの期間を短くし、外部のインシデント対応企業との契約（リテーナー）をあらかじめ確保しておくことが、経営層の課題になりつつある。

🔗 [Scoop: Hidden AI hacking wave hits thousands（Axios）](https://axios.com/2026/12/10/ai-hacking-wave-thousands-cyberattacks)
🔗 [Overwhelmed cyber firms turn away hack victims as AI-powered attacks surge（Business Insurance / Reuters）](https://www.businessinsurance.com/overwhelmed-cyber-firms-turn-away-hack-victims-as-ai-powered-attacks-surge/)

---

## 🟡 Data & Privacy

### 6. コナミの通販サイト「コナミスタイル」に不正アクセス、最大約224万件の会員情報が流出のおそれ
**2026年12月16日〜19日**
コナミデジタルエンタテインメントは、通販サイト「コナミスタイル」が12月16日に不正アクセスを受けたと発表した。流出したおそれがあるのは、2003年7月から2026年12月16日までに登録された最大約224万件の会員情報（氏名、生年月日、電話番号、住所、メールアドレス、購入履歴、ログインID）と、最大約600万件の配送先情報。同社はパスワードとクレジットカード情報は対象外としている。販売済みを含むPCゲームやDLCのデジタルコードが漏れた可能性もあり、サイトは緊急メンテナンスで停止した。20年以上前のデータまで残っていた点は、データ保持期間の設計を見直す材料になる。

🔗 [Konami reports security breach at Japan online store, with 2.24 million accounts potentially affected（AUTOMATON）](https://automaton-media.com/en/news/konami-reports-security-breach-at-japan-online-store-with-2-24-million-accounts-potentially-affected-alongside-digital-game-codes/)
🔗 [Konami Suffers Major Data Breach Affecting Over 2 Million Accounts（Beebom）](https://beebom.com/konami-online-japan-store-breach-hits-over-2-million-accounts/)

---

### 7. レビュー基盤Yotpoの侵害で、Barnes & Nobleや欧州小売の顧客情報が流出
**2026年12月13日〜18日**
EC向けにレビューやロイヤルティプログラムを提供するYotpoは12月13日、社内システムに第三者が不正にアクセスし、顧客企業のデータをダウンロードしたと認めた。Barnes & Nobleは12月14日、bn.comとPaper Sourceの顧客の氏名、メールアドレス、注文内容、一部の電話番号が流出したと通知した（決済情報は含まれていない）。フィンランドのLumeneや書店チェーンSuomalainen Kirjakauppaも被害を公表しており、影響は米国と欧州に広がっている。注文内容を知っている攻撃者からの年末商戦期のフィッシングや偽の配送通知に注意が必要で、委託先管理（TPRM）の重要性を示す事例になった。

🔗 [Barnes & Noble discloses data breach exposing customer info（BleepingComputer）](https://bleepingcomputer.com/news/security/barnes-and-noble-discloses-data-breach-exposing-customer-info)
🔗 [Barnes & Noble confirms data breach（TechRadar）](https://techradar.com/pro/security/barnes-and-noble-confirms-data-breach-us-bookseller-giant-says-customer-info-was-exposed)

---

## 🟢 Security Governance

### 8. 4州の司法長官がOpenAI・Anthropic・Google・Metaなどを提訴、独立監視が付くまで高リスクAIの開発停止を求める
**2026年12月16日〜20日**
ロードアイランド、ケンタッキー、ニューハンプシャー、ニューメキシコの4州（共和党系2州、民主党系2州）の司法長官は、ロードアイランド州の連邦地裁に訴えを起こした。被告はOpenAI、Anthropic、Google、Meta、SpaceXと、中国のDeepSeek、Alibaba、Moonshot、Z.ai。4州は損害賠償は求めず、高リスクAIを「超危険活動（ultrahazardous activity）」と位置づけたうえで、次のような差し止め命令を求めている：裁判所が承認した独立モニター（費用は企業負担）が付くまで高リスクAIの学習とリリースを止めること、計算資源の10%以上を安全研究に充てること、内部告発を妨げる守秘義務契約を禁じること。共同声明は「AI企業が自社の安全検査官であってはならない」としている。連邦レベルの規制が進まないなか、州が訴訟を通じてAIの安全性を求める流れを示す事案で、Anthropicは訴えの主張には同意しないとしつつ、政府による強力な監督は支持すると表明した。

🔗 [AI companies sued by 4 states seeking more safety measures before 'high-risk' technology is released（ABC7 / AP）](https://abc7news.com/story/ai-companies-sued-4-states-seeking-more-safety-measures-before-high-risk-technology-is-released/20168642/)
🔗 [Four states sue to halt high-risk AI（Tech Policy Press）](https://www.techpolicy.press/four-states-sue-to-halt-high-risk-ai/)

---

## 🟣 Crypto Currency

### 9. Gala GamesのEthereumブリッジが攻撃されたもよう、GALAが不正に大量発行され価格は22%下落（未確認）
**2026年12月18日〜19日**
ブロックチェーンを監視するアカウントの指摘によると、Gala GamesのEthereumブリッジでGALAトークンがヌルアドレスから一度に2億1,000万枚ずつブリッジに発行され、新しいウォレットへ送られた。報道では合計約14億GALAが不正に発行され、20種類ほどのトークンが1つのアドレスにまとめて移されたとされる。流出額は約180万〜450万ドルと報道によって幅がある。GALAの価格は最大で22%下がった。12月18日の終わりの時点でGala Gamesは公式声明を出しておらず、独立した確認はまだ取れていない。同社のGalaChainは8月にも、失敗した取引の署名を再利用される攻撃で約300万ドルを失っている。ブリッジの鍵の管理と、トークン発行の権限設計が繰り返し狙われている。

🔗 [Attacker reportedly mints 1.4 billion GALA tokens in Gala exploit（Crypto Briefing）](https://cryptobriefing.com/attacker-mints-1-4-billion-gala-tokens/)
🔗 [Gala Games Bridge Exploited as Billions of GALA Are Minted（CoinAlertNews）](https://coinalertnews.com/news/2026/12/18/gala-bridge-exploit-billions-minted)

---

### 10. CertiK「Hack3D 2026」：Web3の被害額は過去最大の96.2億ドル、前年比149%増
**2026年12月15日〜18日**
CertiKの年次レポートによると、2026年1月1日から12月14日までのWeb3の被害総額は850件で96.2億ドルに達し、前年から149%増えた。10月に起きたBinanceの64億ドル流出（FBIは北朝鮮の犯行と断定）が全体の約3分の2を占める。ただ、Binanceと2025年のBybit事件を除いても、被害額は33.9%増の32.3億ドルになる。チェーン別ではEthereumが352件・46.9億ドルで最も多く、第4四半期だけで69.1億ドルに上った。Chainalysisも盗難額を100億ドル超と推計しており、AIの悪用とウォレットの侵害が年間を通じて被害を押し上げた。

🔗 [Crypto hackers shatter theft records with $9.6B haul in 2026: CertiK（Cointelegraph）](https://cointelegraph.com/news/crypto-hackers-shatter-theft-records-with-96b-haul-in-2026-certik)
🔗 [Crypto theft hits record $10B in 2026 as AI reshapes security threats: Chainalysis（Cointelegraph）](https://cointelegraph.com/news/what-happened-in-crypto-today)

---

## 📊 今日のカテゴリ別注目度

| カテゴリ | 注目度 | 主なキーワード |
|----------|--------|----------------|
| Cyber Security | 🔴🔴🔴 | NemesIIS、Weaxor、Barracuda ESG、RandApp、ClickFix |
| AI Risk | 🟠🟠 | Neel Nanda、AIチェルノブイリ、ARTEX、IR企業の受付停止 |
| Data & Privacy | 🟡🟡 | コナミスタイル、Yotpo、Barnes & Noble、委託先経由の漏えい |
| Security Governance | 🟢 | 4州のAI訴訟、独立モニター、内部告発者の保護 |
| Crypto Currency | 🟣🟣 | Gala Gamesのブリッジ、不正発行、CertiK Hack3D、96.2億ドル |

---

*次回配信予定：2026年12月22日（火） | 収集ソース：The Record、CSO Online、Sophos、SecurityWeek、Help Net Security、The Hacker News、CyberScoop、OfficeChai、IBTimes、Axios、Business Insurance（Reuters）、AUTOMATON、Beebom、BleepingComputer、TechRadar、ABC7（AP）、Tech Policy Press、Crypto Briefing、CoinAlertNews、Cointelegraph、xAI Grok API*
