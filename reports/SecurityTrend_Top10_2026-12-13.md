# セキュリティトレンド Top 10 ニュース
**配信日：2026年12月13日（日）**

> ⚠️ この記事はClaude AIとxAI Grok API（話題性分析）を組み合わせて収集・編集したものです。情報の正確性については各ソースをご確認ください。

---

## 🔥 今日のトレンドワード Top 5

| # | トレンドワード | 解説 |
|---|--------------|------|
| 1 | **NemesIIS（CVE-2026-142748）** | IIS/ASP.NETの未認証RCE（CVSS 9.8）。パッチ公開から数時間で悪用が始まり、数千台規模のサーバーが被害。「AI支援で見つかった初の実害級脆弱性」とも呼ばれる。 |
| 2 | **ARTEX（エージェント型攻撃フレームワーク）** | 偵察から認証情報窃取までを自動化するオープンソースのAI攻撃ツール。NemesIISの悪用や米政府機関への侵入で使われたとされる。 |
| 3 | **KEV短期期限** | CISAがNemesIIS・Exchange・エッジ機器の欠陥をKEVに相次いで追加し、連邦機関に数日以内の対応を命じた。パッチを当てるまでの猶予が急速に縮んでいる。 |
| 4 | **ランサムウェア支払い禁止** | 英国の国家サイバー行動計画の柱。公共部門と重要インフラは支払いを禁止され、中・大規模企業には報告義務が課される。 |
| 5 | **サードパーティ経由漏洩** | Ryanair・Jet2の決済事業者経由の漏洩など、委託先が攻撃の入口になる事案が続き、サプライチェーン管理が問われている。 |

---

## 🔴 Cyber Security

### 1. Microsoft IIS「NemesIIS」が大規模悪用、パッチ公開から数時間で攻撃開始
**2026年12月8日〜12日**
12月8日のPatch Tuesdayで修正された、classic ASP.NETの未認証RCE脆弱性（CVE-2026-142748、CVSS 9.8）が公開直後から悪用されています。Huntressなどの報告では数千組織のIISサーバーが影響を受けました。CISAは12月9日にKEVへ追加し、連邦機関に12月12日までの対応を命じています。あわせてmachineKeyを漏らすHTTP.sysの欠陥「IIS2Bleed」（CVE-2026-145705）にもパッチを当てるよう推奨されています。

🔗 [Critical NemesIIS Microsoft flaw now widely exploited in attacks（BleepingComputer）](https://bleepingcomputer.com/news/security/critical-nemesiis-microsoft-flaw-now-widely-exploited-in-attacks)
🔗 [Exploitation of NemesIIS Targets IIS Servers Running ASP.NET（Huntress）](https://huntress.com/blog/nemesiis-exploitation-iis-aspnet)

---

### 2. 中国系ハッカーがAIツールで米政府サイト80件超を短時間で侵害
**2026年12月11日**
Infrawatchによると、中国語を話すハッカーがARTEXなどのAIツールを使い、連邦機関7つ、裁判所、州・自治体を含む80以上の米政府ウェブサイトを数時間で侵害し、ウェブシェルを設置しました。これに先立ちNYTは、CIA・FBI・農務省への侵入にもAIツールが使われた疑いがあると報じています。国家レベルのAI自動攻撃が実戦段階に入ったことを示す事案です。

🔗 [Chinese-speaking hackers used AI to breach 80 US government websites（CNN）](https://www.cnn.com/2026/12/11/politics/chinese-speaking-hackers-ai-breach-80-us-government-websites)
🔗 [China-Linked Hackers Suspected in AI-Assisted Breaches of Federal Agencies（SecurityInfoWatch）](https://www.securityinfowatch.com/cybersecurity/news/55423265/china-linked-hackers-suspected-in-ai-assisted-breaches-of-federal-agencies)

---

### 3. Fortinet・Palo Alto・F5・Ciscoのエッジ機器脆弱性が同時に悪用
**2026年12月9日〜12日**
Fortinet FortiManager/Analyzerの認証バイパス（CVE-2026-147577）、Palo Alto PAN-OSのSAMLの欠陥、F5 BIG-IP APM、Cisco Secure Email Gatewayの悪用が相次いで確認されました。ネットワーク境界の機器が複数ベンダーで同時に狙われています。これとは別に、Exchange OWAのゼロデイ（CVE-2026-145693、CVSS 9.3）も緩和策しかない状態で悪用が続いています。

🔗 [Exploitation of NemesIIS .NET Framework Flaw Surges（SecurityWeek・関連エッジ機器記事あり）](https://securityweek.com/exploitation-of-nemesiis-net-framework-flaw-surges)
🔗 [Microsoft Warns of Exploited Exchange Zero-Day（SecurityWeek）](https://securityweek.com/microsoft-warns-of-exploited-exchange-zero-day)

---

## 🟠 AI Risk

### 4. Anthropic、自動AI R&Dのリスク評価を「不確実」に引き上げ、次期モデルの事前学習を延期
**2026年12月10日〜11日**
Anthropicはリスクレポートを更新し、AIが後継モデルの開発を自動化するリスクの評価を「低」から「不確実」に改めました。ミスアライメントリスクも引き上げています。次期フロンティアモデルの事前学習開始を11月から1月に延期し、人員をアライメントとセキュリティに振り向けると説明しました。Amodei CEOは、他のテックリーダーがAIリスクを理解していないとも発言しています。

🔗 [Anthropic Risk Report Updates（Anthropic）](https://www.anthropic.com/news/risk-report-updates)
🔗 [Anthropic CEO Amodei says tech leaders misunderstand AI risks（Reuters）](https://www.reuters.com/legal/legalindustry/anthropic-ceo-amodei-says-tech-leaders-misunderstand-ai-risks-2026-12-11/)

---

### 5. エージェント型AI攻撃が「運用上の現実」に。NemesIIS攻撃でARTEXの使用を確認
**2026年12月12日**
Bitdefenderの分析では、NemesIISの悪用開始から約3時間で人手による操作が始まり、約4.5時間後にはARTEX型のフル展開が確認されました。FBIは自律型AIフレームワークが偵察からデータ窃取までを自動化していると警告し、英NCSCもエージェント型攻撃を運用上の問題と位置づけています。次に警戒すべき点として、侵入したエージェントがそのままネットワーク内を横展開する段階が挙げられています。

🔗 [NemesIIS: AI Agents Joined the Edge Exploitation Playbook in Four Hours（Bitdefender）](https://www.bitdefender.com/en-au/blog/businessinsights/nemesiis-ai-agents-join-edge-exploitation-playbook-in-four-hours)
🔗 [NemesIIS hackers use ARTEX AI to hunt（The Hacker News）](https://thehackernews.com/2026/12/nemesiis-hackers-use-artex-ai-to-hunt.html)

---

## 🟡 Data & Privacy

### 6. Ryanair・Jet2、決済事業者経由で計約57.5万人の乗客データが漏洩
**2026年12月12日**
Ryanairは、決済事業者APEXX Globalへの侵害で乗客約50万人の氏名・連絡先・予約番号が漏洩したと発表しました（自社システムへの影響はないとしています）。Jet2も同じ事業者経由で約7.5万人が影響を受け、一部では決済情報も含まれます。Wizz Airでも別件でアカウント情報への不正アクセスがあり、GDPRに基づく当局への通知が進んでいます。

🔗 [European airlines say customer data compromised（CNN）](https://www.cnn.com/2026/12/12/business/european-airlines-data-compromised)
🔗 [Ryanair data breach at payment provider impacts 500,000 passengers（BleepingComputer）](https://www.bleepingcomputer.com/news/security/ryanair-data-breach-at-payment-provider-impacts-500000-passengers/)

---

### 7. Australia Post、顧客500万人と従業員33.5万人のデータ漏洩を開示
**2026年12月8日**
Australia Postは攻撃者によるデータ窃取を確認しました。影響は顧客約500万人と、現・元従業員約33.5万人に及びます。豪州では12月10日から、プライバシーポリシーで自動意思決定（ADM）の透明性を開示する義務も始まっており、規制当局の監視が強まる中での大規模漏洩となりました。

🔗 [Australia Post discloses data breach affecting 5 million customers（BleepingComputer）](https://www.bleepingcomputer.com/news/security/australia-post-discloses-data-breach-affecting-5-million-customers/)

---

## 🟢 Security Governance

### 8. 英国が国家サイバー行動計画を発表。公共部門・重要インフラのランサムウェア支払いを禁止へ
**2026年12月9日**
Dan Jarvis安全保障担当相が40以上の施策からなるNational Cyber Action Planを発表しました。柱は、公共部門と一部の重要インフラ事業者による身代金支払いの禁止と、中・大規模企業への報告義務です。報告は攻撃の発見から72時間以内、28日後に追加報告、禁止対象外の組織が支払った場合は24時間以内の通知が求められます。施策は今後の国家安全保障法案に盛り込まれる予定で、Computer Misuse Actの改革（セキュリティ研究者の法的保護）も含まれます。

🔗 [Everything you need to know about the UK government's new National Cyber Action Plan（ITPro）](https://www.itpro.com/cybersecurity/everything-you-need-to-know-about-the-uk-governments-new-national-cyber-action-plan)
🔗 [Ransomware payments ban and reporting to be imposed in the UK（Pinsent Masons）](https://www.pinsentmasons.com/out-law/news/ransomware-payments-ban-reporting-imposed-uk)

---

### 9. CISA、悪用中の脆弱性をKEVへ次々と追加。対応期限は数日に短縮、監察官は未検証ツールの展開を指摘
**2026年12月9日〜11日**
CISAはNemesIIS、Exchange、Fortinet、Palo Alto、F5、CiscoなどをKEVに追加し、連邦機関に12月10日〜13日という短い期限での緩和を命じました。最高リスクの欠陥は3日以内にパッチを当てるとしたBOD 26-04の運用が本格化しています。一方、DHS監察官は、CISAが独立したテストの契約が切れた後に、未検証のCDMツールを約100の連邦機関へ展開していたと指摘し、ガバナンス上の課題も浮かびました。

🔗 [CISA adds six exploited flaws to federal patch list（The Five Nines）](https://www.thefivenines.com/security/cisa-adds-six-exploited-flaws-to-federal-patch-list)
🔗 [CISA failed to test cyber tools deployed to 100 federal agencies（The Record）](https://therecord.media/cisa-failed-to-test-cyber-tools-deployed-to-100-federal-agencies)

---

## 🟣 Crypto Currency

### 10. Ledgerの署名処理に欠陥。秘密鍵が導出される恐れがあり、資金の移動を呼びかけ
**2026年12月11日〜12日**
報道によると、Ledger SDKの乱数処理に偏りがあり、署名が一定数たまると秘密鍵を導出できる欠陥が見つかりました。旧Bitcoin（Taproot）アプリやKaspaなど8アプリが影響を受け、TaprootアドレスからBTCが抜き取られたという報告も出ています。Ledgerはアプリを更新したうえで資金を新しいアドレスへ移すよう推奨しています。リカバリーフレーズは影響を受けないとされます。今年はZilliqaアプリやColdcardでも鍵生成・署名の欠陥が相次ぎ、ハードウェアウォレットの信頼性が改めて問われています。

🔗 [Ledger signing flaw exposes private keys in 8 crypto apps（LavX News）](https://news.lavx.hu/article/ledger-signing-flaw-exposes-private-keys-in-8-crypto-apps-after-dozens-of-taproot-addresses-emptied)
🔗 [$130k+ drained from single Ledger Taproot address（Bitcoin Forum）](https://bitcointalk.org/index.php?topic=5602441.0)

---

## 📊 今日のカテゴリ別注目度

| カテゴリ | 注目度 | 主なキーワード |
|----------|--------|----------------|
| Cyber Security | 🔴🔴🔴 | NemesIIS、ARTEX、エッジ機器、Exchangeゼロデイ |
| AI Risk | 🟠🟠 | 自動AI R&D、事前学習延期、エージェント型攻撃 |
| Data & Privacy | 🟡🟡 | 決済事業者経由漏洩、Australia Post、GDPR通知 |
| Security Governance | 🟢🟢 | ランサムウェア支払い禁止、KEV短期期限、BOD 26-04 |
| Crypto Currency | 🟣 | Ledger署名欠陥、Taproot、秘密鍵導出 |

---

*次回配信予定：2026年12月14日（月） | 収集ソース：BleepingComputer、Huntress、SecurityWeek、CNN、SecurityInfoWatch、Bitdefender、The Hacker News、Anthropic、Reuters、ITPro、Pinsent Masons、The Five Nines、The Record、LavX News、Bitcoin Forum、xAI Grok API*
