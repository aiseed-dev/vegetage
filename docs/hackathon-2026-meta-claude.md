# Meta と Claude のハッカソン(2026 年 10〜11 月)の引き継ぎ

aiai の管理者のセッション(リポジトリ `aiai`)が、2026-10-15 に書いた物です。発注者は、自然農法のアプリを、
この vegetage を土台にして、Meta と Claude のハッカソンに出します。Zenn(Google Cloud、Gemini)のハッカソンには、
同じ日に aiai を出しています。3 つのハッカソンで、Gemini、Claude、Meta のモデルを同じ考え方で使い比べる形です。

## 作る物: 自然農法のアプリ(観察と、理論の構築)

- **観察**: 畑の写真を撮り、AI が読んで、葉の色、草の様子、虫や獣の跡、土の乾き具合を言葉にする。本人が「合っていた」
  「違っていた」を付けて記録する。その日の天気と気温(weather.time-j.net のデータ)を並べる。何を見るかは本人が決める
- **理論の構築**: たまった記録を AI に読ませ、なぜそうなったかの仮説を本人と立てる。根拠は海外の研究と福岡正信の著作を
  先に、出典と確かめた日を付け、推測で書かせない。仮説から次に見る物を決め、観察に戻す。本人が納得した仮説だけを理論と
  して書きためる
- **理論の出発点はりん酸**: 土にたまったりん酸をどう使うか(aiai の `nougyou/keikaku/` の手引きと同じ)。この vegetage の
  連載「リン資源枯渇と自然農法」(`natural-farming/articles/phosphorus-and-farming.adoc`)が、そのまま理論の元になる
- **最初の仮説**: 福岡正信(愛媛県伊予市)の自然農法が、気候と地層の似た石井町の畑でも効くか。どちらも中央構造線の
  南側で、三波川帯の結晶片岩の山が平野に接する所(産総研のシームレス地質図で 2026-10-15 に確かめた)

## 2 つのハッカソンで、作る所を分ける

| | Claude のハッカソン | Meta のハッカソン |
|---|---|---|
| 作る所 | 理論の構築 | 観察 |
| 使うモデル | Claude | Meta Model API の Muse Spark、SAM 3.1(写真の切り分け)、重みが公開されているモデル(手元で動かし、写真を外に出さない)、Muse Code |
| リポジトリ | 新しく作る(例: `riron`) | 新しく作る(例: `kansatsu`) |

- vegetage は土台(写真、`timelapse/` の位置合わせ、連載、記録の形)として使い、提出するコードは新しいリポジトリに置く。
  vegetage は第 3 回のハッカソンの成果で 7 月からの履歴があるので、提出物をこの中に入れると「前からあるプロジェクト」と
  見られることがある
- いま vegetage で始めてよい物(土台): 観察の記録の形(adoc)、アプリの手引き(SKILL.md)、設計書と利用者マニュアル、
  写真をため続けること、天気のデータのつなぎ。aiai の流れ(設計書とマニュアルを先に作ってから実装する)のとおり
- モデルを使う実装は、それぞれの期間に、新しいリポジトリで書く
- 2 つは記録のファイル(adoc)でつながる。観察が書いた記録を、理論が読む

## Meta Global AI Developer Hackathon(2026-10-15 に募集ページと Application Overview で確かめた)

- 主催: Meta と Cerebral Valley。オンライン、世界から、無料。https://cerebralvalley.ai/e/meta-ai-developer-hackathon
- 申し込みの締め切り: 10 月 25 日 23:59(米国東部時間)。2 万人に達したら早く閉まる。順に審査するので早く出す
- 期間: 10 月 26 日開始、提出は 11 月 4 日 21:00(米国東部時間)。審査 11 月 4〜8 日、発表 11 月 9 日
- 使う物: Muse Spark、Muse Image、SAM 3.1(Meta Model API)、重みが公開されているモデル、Muse Code。選ばれると API の
  クレジット 150 ドル
- 部門: Indie developer(個人と学生、4 人まで)と Startup。題: Build for Your World(自分の分野の問題)と Push the Frontier
- 申し込みの審査(2 つだけ、同じ重み): 作りたい物が明確で実現でき題に合うか。書いた AI のプロジェクトに見える技術の力。
  リンク(GitHub など)は確かめに使うが必須ではない。質問 13〜16 は審査に使わない
- 提出物の審査: 影響 30%、Meta の AI の道具の使い方 25%、技術の深さ 20%、デモ 25%
- 条件: 18 歳以上。Meta と Cerebral Valley の関係者、政府の関係者は不可。提出物は自分の物で、自分が権利を持つこと。
  Official Rules は 10 月 26 日の前に出る(期間中に作った物に限る決まりが入る可能性がある)
- 注意: 申し込みとイベント中に出した物は秘密として扱われず、主催者に広い利用の許可を与える。知的財産は本人の物のまま。
  名前とメールアドレスはスポンサーの宣伝に使われることがある
- 出し方: Indie developer、Build for Your World、観察の側

### 申し込みの下書き(英語の欄)

Project idea:

> I will build the observation half of a natural-farming app (no tillage, no fertilizer, no pesticides, in the tradition of Masanobu Fukuoka, who farmed in the same region of Japan, Shikoku, as my own field). Every day I photograph my field. SAM 3.1 segments crops, weeds, bare soil and animal tracks; a Muse Spark model turns each photo into a short description (leaf colour, weed height, soil dryness, signs of deer or wild boar) and compares it with the previous days. I mark each description right or wrong, and the app stores the photo, the segments, the description, my judgement and the day's weather (from a weather site I run) as plain text files that any AI can read later. Where possible I will run Meta's open-weights models on my own machine, so field photos never leave it. The records feed a separate, later part that builds theory from them. What to look at is decided by me, the farmer; the models describe and I verify. Theme: Build for Your World. Track: Indie developer.

Technical skill(`timelapse/` のことを足すとよい: スマートフォンの手持ちの写真を SIFT と RANSAC で基準の構図に合わせ、
タイムラプスにする物。畑の写真の扱いの実績):

> I built aiai (https://aiai.aiseed.dev/, AGPL-3.0, https://github.com/aiseed-dev/aiai), a site and app that runs on a Google Cloud VM. It gives people a skill file for their everyday AI that walks them from "what do I keep asking my AI" to a tested app: find repeated requests, survey existing apps, gather their problems with sources, write a design document and a user manual, implement, test. Part of the flow runs on Gemini through Vertex AI: multi-step jobs (web research with grounding and citations, design document plus illustrated manual plus a cross-check between them, test procedures), with per-user and global daily limits, prompt-injection rules for fetched content, and no retention of user text. The site repairs itself daily from its own reading log (search-term mapping, next-read links, short articles), within hard limits, with every change published and reversible, and the server counts attacks daily for an AI to annotate. I directed Claude Code sessions as separate agents (design/manual, implementation, analytics) and reviewed their work against the design before deploying. I also built a public weather statistics site that generates 3,132 pages from JMA data every 10 minutes on one home server, with a Flet/Flutter GPU extension (flet-gpufield, MIT) for grid rendering. In the 1990s I led the development of a prefectural financial accounting system as the commissioning side.

Links: https://aiai.aiseed.dev/ ・ https://github.com/aiseed-dev/aiai ・ https://weather.time-j.net/ ・ https://github.com/aiseed-dev/weather

## Claude のハッカソン

- 募集のページの決まり(期間、出す物、審査の観点、使う物)は、aiai の側では読んでいない。発注者が申し込みの途中で、
  2 つの質問に答えている。期間と「期間中に作った物に限るか」を、募集のページで確かめること
- 質問 1「Claude Code で作った物のうち最も自信のある物。誰が使い、どんな影響があったか」: aiai を答えた(Claude Code の
  セッションを設計・実装・解析の係に分け、発注する側として確かめた。天気のサイトは main の 371 コミットのうち 174 件に
  Co-Authored-By: Claude)
- 質問 2「本ハッカソンで作りたい物と、その理由」: 自然農法のアプリ(観察と理論の構築)。理由は、自然農法は畑を見て判断する
  ことが中心で「何を見るかは現場の人が決め、AI の答えは人が確かめて記録する」という aiai の考え方がそのまま要ること、
  福岡正信が同じ四国で、地層の似た所でやったこと、自分の畑で本物の写真と記録で確かめられること。りん酸の資源(日本は
  ほぼ全量輸入、2025 年のりん安の輸入は 89% が中国、1 kg の値段は 2020 年の約 3 倍。土にたまったりん酸は、1965〜2007 年
  のヨーロッパで作物が吸ったのは 3 分の 1 ほど。Sattari ほか 2012 年)を理論の出発点に書いた
- 出す側: 理論の構築

## 出典(2026-10-15 に確かめた)

- りん酸: 農林水産省、財務省貿易統計(2025 年)、Sattari ほか(2012 年)。aiai の `nougyou/keikaku/README.md` のとおり
- 福岡正信: 愛媛大学の研究報告(2021 年、https://ehime-u.repo.nii.ac.jp/record/2001326/files/AA12777305_2021_50_1-20.pdf)、
  福岡正信自然農園の発表(2022 年、https://kyodonewsprwire.jp/prwfile/release/M107022/202211079387/_prw_PR1fl_6M71l417.pdf)。
  1913 年伊予市大平生まれ、1947 年帰農、無耕転・無除草・無肥料・無農薬、『自然農法 わら一本の革命』1975 年、30 か国以上で
  翻訳、1988 年マグサイサイ賞、農園は孫の代が続けている
- 地質: 産総研シームレス地質図(https://gbank.gsj.jp/seamless/ )、徳島大学の研究報告(石井町前山は三波川帯の結晶片岩、
  https://tokushima-u.repo.nii.ac.jp/record/2010478/files/awakk_32_99.pdf)、愛媛大学の研究報告(砥部の中央構造線の露頭、
  https://ehime-u.repo.nii.ac.jp/record/2099/files/AN00024797_1992_12_2-25.pdf)
- aiai で使える手引き: `genba/SKILL.md`(現場で VLM を使う。4 つの道具と、任せてよいこと・いけないこと)、
  `nougyou/keikaku/SKILL.md`(自然農法の経営計画。りん酸から始める)、`rireki/SKILL.md`(アプリを作る 8 つの段)
