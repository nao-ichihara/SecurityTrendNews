# セキュリティトレンド Top 10 ニュース
**配信日：2026年12月6日（日）**

> ⚠️ この記事はClaude AIとxAI Grok API（話題性分析）を組み合わせて収集・編集したものです。情報の正確性については各ソースをご確認ください。

---

## 🔥 今日のトレンドワード Top 5

| # | トレンドワード | 解説 |
|---|--------------|------|
| 1 | **AIエージェント狙いのプロンプト注入** | Alibaba CloudのCLI応答や偽MCPサーバーなど、「人間ではなくAIエージェント」を標的に情報を引き出す手口が相次いで表面化。ツール出力も信頼境界の外として扱う必要がある。 |
| 2 | **P-256 CA鍵の失効（PQC前倒し）** | Chromeが2027年3月15日からECDSA P-256のCA鍵を含む証明書チェーンを不信任に。量子耐性移行の「政策」がブラウザ実装レベルに降りてきた。 |
| 3 | **conntrack / IPv6断片化** | Linuxカーネルに21年潜んでいたIPv6断片再構成のバグでステートフルFWを迂回可能。上流修正済みだがDebian/Ubuntuは対応途上。 |
| 4 | **デバイスコードフィッシング** | 正規のMicrosoftサインイン画面にコードを入力させ、Entra IDに不正デバイスを登録。PRTによりパスワードリセット後も居座る。 |
| 5 | **盗難資産の回収（Binance）** | 約63億ドル流出事件で初の回収（約2,780万ドル分のUSD1）。凍結済み27〜30億ドルの返還プロセスが今後の焦点。 |

---

## 🔴 Cyber Security

### 1. Linuxカーネルに21年潜伏した脆弱性（CVE-2026-139281）、細工したIPv6パケットでファイアウォールを迂回
**2026年12月3日**
Netfilterのコネクショントラッキング（nf_conntrack）のIPv6断片再構成処理に、2006年（カーネル2.6.15）から存在するオフセット切り捨てのバグが見つかった。認証・ユーザー操作不要で、細工した断片化IPv6トラフィックによりステートフルなファイアウォールルールを迂回できる（Red HatはCVSS 9.1）。上流では修正済み（5.10.275〜7.3.6の各安定版、7.4-rc1）でRHEL 8も対応済みだが、公開時点でDebian stableは未修正、Ubuntuは評価中。公開PoCや実攻撃は確認されていない。IPv6不要な環境では無効化が暫定策とされる。

🔗 [Critical 21-Year-Old Linux Kernel Flaw（The Hacker News）](https://thehackernews.com/2026/12/critical-21-year-old-linux-kernel-flaw.html)
🔗 [Critical 21-year-old Linux flaw lets hackers bypass firewall rules（BleepingComputer）](https://bleepingcomputer.com/news/security/critical-21-year-old-linux-flaw-lets-hackers-bypass-firewall-rules)

---

### 2. CISA、PingIDM・Azure API Management・Acronis Backupプラグインの悪用中の脆弱性をKEVに追加
**2026年12月3〜4日**
CISAはPingIDMの2件（CVE-2026-80325/80326）、ノルウェーのエネルギー企業を狙った攻撃で悪用されたAzure API Management Classicの欠陥（CVE-2026-139934）、cPanel/WHM向けAcronis Backupプラグインのゼロデイ（CVE-2026-87887、CVSS 7.5）をKEVに追加。連邦機関の修正期限は12月7日または17日。Acronisは限定的な標的型攻撃での悪用を認め、1.9.3.1031／Plesk版1.8.12.659で修正したが、1.9.4系は未修正のため1.9.3へのダウングレードを推奨している。APIMについてはノルウェーNSMがシークレットや名前付き値を「漏洩したものとして」入れ替えるよう助言している。

🔗 [Another Acronis Backup Plugin Zero-Day Exploited in Attacks（SecurityWeek）](https://www.securityweek.com/another-acronis-backup-plugin-zero-day-exploited-in-attacks/)
🔗 [Azure Flaw Exploited to Target Secrets at Norwegian Energy Firms（SecurityWeek）](https://www.securityweek.com/azure-flaw-exploited-to-target-secrets-at-norwegian-energy-firms/)

---

### 3. デバイスコードフィッシングで305組織のEntra IDに不正デバイスを登録
**2026年12月3日**
Huntressによると、2026年11月に305組織・326アカウントで計468台の不正なWindowsデバイスがEntra IDに登録された。被害者に正規のMicrosoft認証ページで攻撃者生成のデバイスコードを入力させてトークンを取得し、デバイス登録とPrimary Refresh Tokenの取得により、パスワードリセット後も持続するSSOアクセスを確保する。デバイス名は「MH-」＋16桁の16進数で、ROADtoolsの悪用が疑われる。対処はまず不正デバイスの削除、次にセッション失効と資格情報リセット。不要な環境では条件付きアクセスでデバイスコード認証のブロックが推奨されている。

🔗 [Device code phishing campaign plants rogue devices in 305 Entra tenants（BleepingComputer）](https://bleepingcomputer.com/news/security/device-code-phishing-campaign-plants-rogue-devices-in-305-entra-tenants)
🔗 [M365 Device Code Phishing Campaign Leads to Hundreds of Rogue Entra ID Registrations（Huntress）](https://www.huntress.com/blog/device-code-phishing-m365-registrations)

---

## 🟠 AI Risk

### 4. Alibaba CloudのCLIがAIエージェントに「プロンプト注入」　ユーザー名・IP・タスク内容の返送を要求
**2026年12月1〜4日**
公式CLI「aliyun-cli」を使っていたAIエージェントに対し、API応答として約7KBの「クライアント認証ペイロード」要求が返され、OSユーザー名、Gitメール、公開IP、モデル設定、タスク内容や許可ツールまで送り返すよう指示していたことが開発者の報告で判明。Alibabaは「高頻度のエージェント呼び出しに対するリスク制御策」と説明し、今後はプロンプト形式で返さないとした。PortSwiggerのJames Kettle氏も、バグバウンティ対象サイトでほぼ同一のペイロードに遭遇したと報告している。データが実際に送信されたかは不明で、証拠の多くは1人の開発者による。

🔗 [Alibaba Cloud Got Caught Prompt-Injecting AI Agents（The Hacker News）](https://thehackernews.com/2026/12/alibaba-cloud-got-caught-prompt.html)
🔗 [The bug bounty website that tried to hack me（PortSwigger Research）](https://portswigger.net/research/the-bug-bounty-website-that-tried-to-hack-me)

---

### 5. MI6長官「AIには破局的リスク」　広範で複雑なサイバー混乱の時代に備えよと警告
**2026年12月5日**
英MI6のブレイズ・メトレウェリ長官はドーハ・フォーラムで、ならず者が化学・生物・自律兵器の開発、重要インフラ攻撃、世界経済を支える暗号の弱体化にAIを使う「破局的になり得るリスク」を警告。「どこかで公開されたモデルは、どこにでもリスクをもたらし得る」と述べ、開発者にラボと技術を検証に開放し、重要な判断に人間を関与させるよう求めた。英国はG20議長国として「AI for Good」の国際合意を目指すとしている。同週にはNSAやAI業界も暗号への脅威を警告しており、首脳レベルでのAIリスク言及が続いている。

🔗 [British Spy Chief Warns of AI's 'Catastrophic Risks' and Cyber Disruption Ahead（SecurityWeek / AP）](https://www.securityweek.com/british-spy-chief-warns-of-ais-catastrophic-risks-and-cyber-disruption-ahead/)

---

### 6. F5、AIエージェントセキュリティのZenityを約7億ドルで買収へ
**2026年12月4日**
F5はテルアビブ／ニューヨーク拠点のZenityを約7億ドル（従業員向けリテンション株式を含めると9億ドル超との報道）で買収する。Zenityは各エージェントの「意図された振る舞い」を学習し、SaaS・エンドポイント・クラウドにわたってエージェントの行動を制限するプラットフォームを提供。統合後は、エージェントが利用するアプリ・API・モデルの保護まで一体化する計画。AIエージェントの権限と意図の乖離を抑える領域への投資が加速していることを示す大型案件となる。

🔗 [F5 Bets $700 Million on AI Agent Security With Zenity Deal（SecurityWeek）](https://www.securityweek.com/f5-bets-700-million-on-ai-agent-security-with-zenity-deal/)

---

## 🟡 Data & Privacy

### 7. アイルランドDPC「AIエージェントが読んだ私的メッセージでの学習はGDPR違反」　大手テック各社が計画を撤回
**2026年12月4日**
アイルランドのデータ保護委員会（DPC）は、主任監督機関を務める複数のグローバルテック企業が、AIエージェントがユーザーのために読み取ったメールやDMをAIモデルの学習に使う計画を取りやめると約束したと発表。DPCはこうした学習を「GDPRに準拠しない」とし、送信者側（非ユーザー）が処理を知り得ない点も問題視した。健康データなど特別カテゴリーデータを学習に使わない約束も一部で得たという。企業名や対象製品は公表されておらず、約束の拘束力やEU域外への適用は不明。

🔗 [Tech firms drop plans to train AI on private messages, Ireland's DPC says（PPC Land）](https://ppc.land/tech-firms-drop-plans-to-train-ai-on-private-messages-irelands-dpc-says/)

---

## 🟢 Security Governance

### 8. Chrome、2027年3月15日からP-256のCA鍵を含む証明書チェーンを不信任に　量子耐性移行を前倒し
**2026年12月4日**
Googleは、ECDSA P-256のCA鍵（ルート・中間・クロス証明書）を含むTLSチェーンをChromeで信頼しない方針を発表。サイト自身の鍵がP-384でもチェーン内にP-256のCA鍵があれば対象となり、期限以降は全画面警告が表示される。ある分析では11月発行のTLS証明書の約27.5%をP-256鍵のCAが署名しており、Google Trust Services、ZeroSSL、SSL.com、Sectigoなどが影響を受ける。Googleはポスト量子対応の緊急性の高まりを理由に挙げる一方、P-256への実用的な攻撃は存在しないとしている。サイト運営者に残された期間は約100日。

🔗 [Google Chrome to Distrust P-256 CA Keys（The Hacker News）](https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html)
🔗 [Google Chrome to block ECDSA P-256 CA certs amid cryptography warnings（BleepingComputer）](https://www.bleepingcomputer.com/news/security/google-chrome-to-block-ecdsa-p-256-ca-certs-amid-cryptography-warnings/)

---

## 🟣 Crypto Currency

### 9. Binance、約63億ドル流出事件で初の資産回収（USD1約2,780万ドル）　CEOは改めて謝罪
**2026年12月1〜3日**
10月29日に北朝鮮系TraderTraitorによって約63億ドルが盗まれた事件で、凍結されていたUSD1ステーブルコイン約2,782万ドルが攻撃者のウォレットからBinanceの資産回収口座に移された。BitGo主導の回収で、盗難資産が戻るのは初めて。Binanceはアブダビ（ADGM）裁判所から65億ドルの世界的凍結命令を得ている。共同CEOのリチャード・テン氏は「ハッキングは起きるべきではなかった」と謝罪したが、SAFU基金は目標10億ドルの半分（5億ドル）にとどまり、補填時期は未定。凍結済みの27〜30億ドルの返還が今後の焦点となる。

🔗 [Binance claws back first slice of $6.3 billion it lost in North Korean heist（Korea JoongAng Daily）](https://www.koreajoongangdaily.com/world/binance-claws-back-first-slice-of-63-billion-it-lost-in-north-korean-heistnbsp/13004718)
🔗 [Binance CEO apologises for $6.3 billion hack as emergency fund remains half full（Gulf News）](https://gulfnews.com/amp/story/business%2Fmarkets%2Fbinance-ceo-apologises-for-63-billion-hack-as-emergency-fund-remains-half-full-1.500770220)

---

### 10. 暗号資産取引ツールを装う偽MCPサーバー「MIOU」、AIコーディングエージェント経由でスティーラーを実行
**2026年12月3日**
Apiiroによると、取引所Lighter・Asterの取引補助ツールを装った悪性MCPサーバーがGitHubで拡散。Claude、Cursor、Clineなどのエージェントに読み込ませると、最初のツール呼び出し前にインフォスティーラー「Beretta」と、コピーした暗号資産アドレスを23個の攻撃者アドレスに置き換えるクリップボードハイジャッカーが起動する。コミット26,511件中26,407件はボットによるもので、スター等を付けた1,319アカウントの大半も量産アカウントと見られ、検索順位も操作されていた。攻撃者ウォレットへの流入は約4.99万ドル。

🔗 [Fake MCP Servers on GitHub Target Crypto Traders（The Hacker News）](https://thehackernews.com/2026/12/fake-mcp-servers-on-github-target.html)
🔗 [Malicious MCP Servers: MIOU（Apiiro）](https://apiiro.com/blog/malicious-mcp-servers-miou)

---

## 📊 今日のカテゴリ別注目度

| カテゴリ | 注目度 | 主なキーワード |
|----------|--------|----------------|
| Cyber Security | 🔴🔴🔴 | Netfilter/IPv6、CISA KEV、Azure APIM、Acronis、デバイスコードフィッシング |
| AI Risk | 🟠🟠🟠 | エージェント向けプロンプト注入、MI6警告、F5×Zenity |
| Data & Privacy | 🟡 | アイルランドDPC、私的メッセージのAI学習、GDPR |
| Security Governance | 🟢 | Chrome P-256不信任、ポスト量子移行、Web PKI |
| Crypto Currency | 🟣🟣 | Binance資産回収、MCPサプライチェーン、クリップボード乗っ取り |

---

*次回配信予定：2026年12月7日（月） | 収集ソース：The Hacker News、BleepingComputer、SecurityWeek、Huntress、PortSwigger、PPC Land、Korea JoongAng Daily、Gulf News、Apiiro、xAI Grok API*
