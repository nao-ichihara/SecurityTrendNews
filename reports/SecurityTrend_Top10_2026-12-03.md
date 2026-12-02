# セキュリティトレンド Top 10 ニュース
**配信日：2026年12月3日（木）**

> ⚠️ この記事はClaude AIとxAI Grok API（話題性分析）を組み合わせて収集・編集したものです。情報の正確性については各ソースをご確認ください。

---

## 🔥 今日のトレンドワード Top 5

| # | トレンドワード | 解説 |
|---|--------------|------|
| 1 | **CyberStrikeAI** | AI支援型の攻撃フレームワーク。MicrosoftはISPのLinuxサーバー3台が13分以内に陥落した事例を公表した。CISAがエージェント型攻撃ツールの一つとして名指しで警告している。 |
| 2 | **GPT-6 Astra × AISIサイバーレンジ** | 英国AISIの最難関の模擬企業ネットワークを、OpenAIのモデルが完了した全試行で自律的に突破した。NCSCは各組織にリスク評価のやり直しを求めた。 |
| 3 | **Coruna / DarkSword** | 古いiOSの既知の欠陥を連鎖的に悪用するエクスプロイトキット。Webサイトを開くだけで感染する。WhatsAppは対象端末を強制ログアウトさせ、暗号資産ウォレットのシードフレーズ窃取も報告されている。 |
| 4 | **WhiteArmor** | Foxconnを侵害したと主張する脅威アクター。55GBのデータを盗んだとして、1,500万ドル相当のBitcoinを要求している。 |
| 5 | **偽APEの水増しミント** | ApeChain上でAPE残高を1枚から約2.68億枚まで膨らませ、そのうち1.38億APE（約987万ドル）をEthereumへブリッジして流出させた攻撃手法。 |

---

## 🔴 Cyber Security

### 1. WhatsApp、古いiOSのiPhoneを強制ログアウト　Webサイト経由の乗っ取りマルウェア「Coruna/DarkSword」に対応
**2026年12月2日**
WhatsAppは、古いiOSのiPhoneでは悪意あるWebサイトを開くだけでマルウェアに感染し、アプリごと乗っ取られるおそれがあると警告した。対象アカウントをログアウトさせ、iOSの更新を利用の条件にした。悪用されているのはアプリの脆弱性ではなくOSの既知の欠陥で、Telegramも同様の注意を呼びかけている。報道では、同じキットが暗号資産ウォレットのシードフレーズも狙っているとされる。

🔗 [WhatsApp blocks logins on iPhones running older iOS versions (BleepingComputer)](https://www.bleepingcomputer.com/news/security/whatsapp-blocks-logins-on-iphones-running-older-ios-versions/)
🔗 [WhatsApp will block vulnerable iPhones unless you update iOS (Malwarebytes)](https://www.malwarebytes.com/blog/mobile/2026/12/whatsapp-will-block-vulnerable-iphones-unless-you-update-ios)

---

### 2. Microsoft、AI支援フレームワーク「CyberStrikeAI」でISPのLinuxサーバーが13分で陥落した事例を公表
**2026年12月1〜2日**
Microsoftは、ISPのLinuxサーバーに対するAI支援型の侵入を詳しく公表した。侵入から約7分で加入者記録が照会され、13分以内に隣接する3台のサーバーにWebシェルが設置された。設定ファイルに残っていた認証情報が横展開の足がかりになった。開発元のThreatBookはオープンソース版の公開を取り下げたが、フォークは今も残っている。CISAは11月30日のアラートで、エージェント型攻撃ツールが米国の連邦機関や重要インフラに対して使われていると警告していた。

🔗 [Threat actors use AI-assisted framework to target Linux systems (Microsoft Security Blog)](https://www.microsoft.com/en-us/security/blog/2026/12/01/threat-actors-use-ai-assisted-framework-to-target-linux-systems-cyberstrike/)
🔗 [AI pentest tool used to breach ISP's Linux servers, steal customer data (BleepingComputer)](https://www.bleepingcomputer.com/news/security/ai-pentest-tool-used-to-breach-isps-linux-servers-steal-customer-data/)

---

### 3. Foxconn、データ侵害を確認　WhiteArmorが55GBの窃取と1,500万ドルの身代金を主張
**2026年12月2日**
電子機器受託製造の世界最大手Foxconn（鴻海）が、サーバーへの侵害を認めた。WhiteArmorは、求職者・従業員の記録（中国の身分証番号を含む）やサプライヤー・工場へのアクセス情報など55GBを盗んだと主張し、1,500万ドル相当のBitcoinを要求している。データの暗号化はなく、業務への影響もないと同社は説明している。一方、ダークウェブにはデータが掲載されたとされる。

🔗 [Foxconn confirms security breach after hackers demand $15 million (BleepingComputer)](https://www.bleepingcomputer.com/news/security/foxconn-confirms-security-breach-after-hackers-demand-15-million/)

---

### 4. CISA、Rejetto HFSのCVE-2026-61500をKEVに追加　連邦機関の修正期限は本日12月3日
**2026年11月30日（期限：12月3日）**
Rejetto HTTP File Serverの脆弱性（CVSS 9.3）が、悪用が確認された脆弱性のカタログ（KEV）に追加された。セッションクッキーを偽造できる欠陥で、認証のない攻撃者が管理者権限を得てリモートからコードを実行できる。BOD 26-04により、連邦機関には追加から数日という短い修正期限が課されている。インターネットに公開されたHFSサーバーを運用している組織は、すぐに確認すべきだ。

🔗 [CISA Adds Two Known Exploited Vulnerabilities to Catalog (CISA)](https://www.cisa.gov/news-events/alerts/2026/11/30/cisa-adds-two-known-exploited-vulnerabilities-catalog)

---

## 🟠 AI Risk

### 5. OpenAIの「GPT-6 Astra」、英国AISIの最難関サイバーレンジを完了した全試行で自律的に突破
**2026年12月2日**
英国AI Security Institute（AISI）は、GPT-6.2 AstraとGPT-6 Astraが、防御を固めた模擬企業ネットワーク「Zero Energy」を、完了したすべての試行で自律的に侵害したと発表した。最速で5時間18分、コストは約50ドルだった。旧世代のモデルは一度も突破できていない。テストは安全機能を外した状態で行われたが、多段階の侵入を自律的にこなす能力が急速に伸びていることを示した。

🔗 [OpenAI models beat UK's toughest-ever cybersecurity test (Al Jazeera)](https://www.aljazeera.com/economy/2026/12/2/openai-models-beat-uks-toughest-ever-cybersecurity-test)
🔗 [AI models crack AISI's hardened cyber range (Help Net Security)](https://www.helpnetsecurity.com/2026/12/02/ai-models-crack-aisis-hardened-cyber-range/)

---

## 🟡 Data & Privacy

### 6. カナダ政府、Global Affairsのシステムから少なくとも12.5万件のファイル窃取を確認　カーニー首相はAI脅威を警告
**2026年12月2日**
カナダ連邦政府は、輸出入許可ポータルを中心とするシステムから、少なくとも12万5,000件のファイルが盗まれたと確認した。不正な活動は数週間続き、複数の省庁に影響が及んでいる。AIを使った攻撃ツールの関与が疑われており、カーニー首相もAIによる脅威に言及した。昨日報じたNEXCOLの停止に続く続報で、一部のオンラインサービスが止まる可能性も示されている。

🔗 [Canada Confirms Government Data Stolen in Cyberattack as Carney Warns of AI Threat (SecurityWeek)](https://www.securityweek.com/canada-confirms-government-data-stolen-in-cyberattack-as-carney-warns-of-ai-threat/)
🔗 [Hackers Breach Canada's Military Export Permit System in Suspected AI-Assisted Attack (The Hacker News)](https://thehackernews.com/2026/12/hackers-breach-canadas-military-export.html)

---

### 7. 外科医グループProliance Surgeonsで約169万人、Omni Insuranceで約149万人のデータ漏えい
**2026年12月2日**
米ワシントン州の外科医グループProliance Surgeonsは、ネットワークへの侵入で患者・従業員1,689,801人分のデータがコピーされたと発表した。Omni Insuranceでも約149万人が影響を受けた。Proliance SurgeonsについてはPayouts Kingが関与を主張している。医療・保険分野で100万人規模の漏えいが相次いでいる。

🔗 [Proliance Surgeons, Omni Insurance Data Breaches Each Affect Over 1 Million (SecurityWeek)](https://www.securityweek.com/proliance-surgeons-omni-insurance-data-breaches-each-affect-over-1-million/)

---

### 8. 仏CNIL、パスワードを平文で保存していた生命保険会社に500万ユーロの制裁金
**2026年12月1日（週次まとめで公表）**
フランスのCNILは、社名を伏せた生命保険会社に500万ユーロの制裁金を科した。180万件を超える顧客パスワードが平文で保存され、ログ用テーブルにもさらに73万件が残っていた。従業員8人が共用の汎用DBアカウントを使っていたことや、IBANを削除せず保管し続けていたことも問題視された。漏えいは確認されていないが、実害がなくても安全管理措置の不備だけで高額の制裁につながる例となった。

🔗 [Cyber Law Review Weekly Issue #21 (ImmuniWeb)](https://www.immuniweb.com/blog/issue-21-december-2026-week-1.html)

---

## 🟢 Security Governance

### 9. 英国NCSC、AIモデルの攻撃能力の急伸を受けてサイバーリスクの再評価を勧告
**2026年12月2日**
AISIの評価結果を受けて、NCSCは2025年以前に行ったリスク分析はもはや時代遅れだと指摘し、各組織に評価のやり直しを求めた。オープンウェイトのモデルも2027年には同等の能力に追いつく可能性があるという。NCSCは、エージェント型の攻撃者は「既知の弱点をより速く突く」として、防御のガイダンスも公開した。英国政府は11月30日、AIのガードレールをめぐる「Manchester Compact」も提案しており、AIリスク管理の標準化に向けた動きが加速している。

🔗 [Familiar weaknesses, exploited faster: defending against agentic cyber attacks (NCSC)](https://www.ncsc.gov.uk/blogs/familiar-weaknesses-exploited-faster-defending-against-agentic-cyber-attacks)
🔗 [AI models crack AISI's hardened cyber range (Help Net Security)](https://www.helpnetsecurity.com/2026/12/02/ai-models-crack-aisis-hardened-cyber-range/)

---

## 🟣 Crypto Currency

### 10. ApeChainで偽APEの水増しミント　1.38億APE（約987万ドル）がEthereumへ流出
**2026年12月2日**
Blockaidは、ApeChainの脆弱性が悪用され、APEの残高が1枚から約2.68億枚まで水増しされたと報告した。攻撃者はCREATE2とSELFDESTRUCTの操作を繰り返して残高を膨らませた。そのうち1.38億APE（総供給量の約13.8%、約987万ドル）がLayerZero OFT経由でEthereumに移され、ステーキングコントラクトからロック解除された。LayerZeroのCEOは、自社のメッセージングの脆弱性ではないと説明している。APEの価格は一時22%超下落した。

🔗 [ApeCoin Plunges After $9.87 Million ApeChain Exploit (Coin Alert News)](https://coinalertnews.com/news/2026/12/02/apecoin-hack-drains-millions)
🔗 [Blockaid Flags ApeCoin (APE) Bridge Exploit That Unlocked 138M APE Worth $9.87M (COINOTAG)](https://en.coinotag.com/blockaid-apecoin-ape-bridge-exploit-138m-ape)

---

## 📊 今日のカテゴリ別注目度

| カテゴリ | 注目度 | 主なキーワード |
|----------|--------|----------------|
| Cyber Security | 🔴🔴🔴🔴 | Coruna/DarkSword、CyberStrikeAI、Foxconn、Rejetto HFS KEV |
| AI Risk | 🟠 | GPT-6 Astra、AISI Zero Energy、自律侵入 |
| Data & Privacy | 🟡🟡🟡 | カナダ政府12.5万ファイル、医療データ漏えい、CNIL平文パスワード制裁 |
| Security Governance | 🟢 | NCSCリスク再評価、エージェント型攻撃への防御ガイダンス |
| Crypto Currency | 🟣 | ApeChain、偽APEミント、LayerZero OFT |

---

*次回配信予定：2026年12月4日（金） | 収集ソース：BleepingComputer、Malwarebytes、Microsoft Security Blog、CISA、Al Jazeera、Help Net Security、SecurityWeek、The Hacker News、ImmuniWeb、NCSC、Coin Alert News、COINOTAG、xAI Grok API*
