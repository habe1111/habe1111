<h1 align="center">Hiroshi Abe</h1>

<p align="center">
  Full-Stack Engineer &nbsp;·&nbsp; AI &amp; WebGIS Specialist &nbsp;·&nbsp; Technical Advisor<br>
  <sub>フルスタックエンジニア ／ AI・WebGIS スペシャリスト ／ 技術顧問</sub>
</p>

<p align="center">
  <em>Engineering since 1985 — from assembler to AI agents.</em><br>
  <sub>1985年からのエンジニアリング。アセンブラから AI エージェントまで。</sub>
</p>

---

## About / 自己紹介

I build production-quality systems where **satellite data, WebGIS, and modern AI** intersect — carrying an idea from market research through requirements, UI/UX, implementation, and cloud architecture. Usually solo, usually fast.

Four decades of low-level work in C/C++ and assembler shaped how I design: systems that hold up. That foundation now runs on TypeScript, Next.js, and Python, with AI agents as a working part of the toolchain rather than a novelty.

> 「宇宙衛星データ × WebGIS × 先端AI」が交わる領域で、市場調査から要件定義・UI/UX・実装・クラウド設計までを単独かつ高速に形にしています。C/C++ やアセンブラで培った低レイヤの設計思想を土台に、現在は TypeScript / Next.js / Python と AI エージェントを組み合わせた開発を実践しています。

## Verification Projects / 技術検証

Working prototypes, each built to answer one practical question: can this technology actually be used in a product? Every repository records what was compared, what was measured, and why each choice was made.<br>
「この技術は実務で使えるか」を、動くものを作って確かめた記録です。各リポジトリに、比べたこと・測った結果・選んだ理由を残しています。

<!-- 新しい検証を公開したら、表の先頭に 1 行足す（新しいものを上に）。
     書き方：1 行目にリポジトリ名と公開年月、2 列目に「何を確かめたか」を英語と日本語で、3 列目に主な技術。 -->

| Project | What it verifies / 確かめたこと | Stack |
| --- | --- | --- |
| **[sat-ai-vision](https://github.com/habe1111/sat-ai-vision)**<br><sub>2026-10</sub> | Draw an area on the map; the local server analyzes that aerial photo and an on-device VLM describes it in Japanese. Commercial imagery terms were checked against primary sources; the land-cover resolution and the VLM were chosen by measuring and blind-scoring six sites. Also tested whether super-resolution trained on 0.2 m open data improves ship detection: image quality rose (+1.6 dB PSNR) but detection did not, so it was not adopted.<br>地図で囲んだ範囲の空中写真を手元のサーバーで解析し、ローカルの AI が日本語で説明する Web アプリ。商用画像の利用規約を一次資料で確かめて国土地理院の写真を採用し、土地被覆を推論する解像度と AI のモデルは 6 地点の実測と盲検採点で決めました。0.2 m のオープンデータで学習した超解像で船の検出が良くなるかも検証し、画質は上がっても検出は改善しないことを確かめて不採用にしました。 | Next.js 16 · MapLibre GL JS · ONNX Runtime (FLAIR-INC) · Ollama (Gemma 4) · PyTorch |

## Services / ご支援できること

- **PoC development, end to end** — market research, requirements, UI/UX, implementation, and cloud architecture, delivered solo and fast<br>
  PoC開発の一気通貫：市場調査・要件定義・UI/UXデザイン・実装・クラウド設計までを単独かつ高速に
- **Satellite data × WebGIS × AI** — product development and technical advisory around optical/SAR imagery and map platforms<br>
  衛星データ（光学・SAR）× WebGIS × AI を組み合わせたプロダクト開発・技術顧問
- **Modern web with AI built in** — Next.js / TypeScript applications, and AI features retrofitted into existing systems<br>
  Next.js／TypeScript によるモダンWebアプリケーション開発、既存システムへのAI機能実装
- **AI-agent development process** — designing and installing agent-driven workflows; consulting on developer productivity<br>
  AIエージェントを活用した開発プロセス構築・生産性改善コンサルティング
- **Applied ML prototyping** — object detection, source separation, zero-shot voice, local LLMs<br>
  応用MLのプロトタイピング（物体検出・音源分離・ゼロショット音声生成・ローカルLLM）
- **Video production, end to end** — scenario, animation, generative-AI video, original BGM, and editing, all by one person<br>
  動画制作の一貫対応：シナリオ作成・アニメーション・生成AI動画・BGM作成・動画編集を1人で（顧客への説明動画、イベントでのPR動画など）
- **Cloud design and migration** — Google Cloud Run and AWS, with cost and dependency planning<br>
  クラウドインフラの設計・移行（Google Cloud Run／AWS）、移行コストと依存関係の棚卸しを含む

## Strengths / 強み

**A rare combination, built to product quality**<br>
Satellite data (optical and SAR), multi-provider WebGIS, and applied AI — a combination in growing demand across smart cities, disaster prevention, and agriculture. I take it from an abstract business idea through frontend, backend, AI model, and cloud infrastructure on my own.<br>
スマートシティ・防災・農業などで需要が高まる「衛星データ（光学・SAR）」「マルチWebGIS」「先端AI」の組み合わせに深い知見を持ちます。抽象的なビジネスアイデアから、フロントエンド・バックエンド・AIモデルの実装・クラウドインフラ設計までを1人で高速に成立させられます。

**Development productivity with AI agents**<br>
Coding agents such as Claude Code are part of my everyday setup, not an experiment. Automating the mechanical work — code, documentation, test evidence — buys back the time that actually matters: deciding what is worth building.<br>
Claude Code や Antigravity などのコーディングエージェントを実務の右腕として組み込んでいます。細かなコーディングや手作業、ドキュメント生成を自動化・抽象化することで、「何をつくるべきか」という本質的な価値設計に時間を割く開発プロセスを実践しています。

**Engineering that speaks business**<br>
Years spent across design, product planning, R&D, and marketing mean I work backwards from "will the market want this" and "can this become a business", not only "is it technically possible". Specs written that way keep rework during requirements definition to a minimum.<br>
デザイン・製品企画・研究開発・マーケティングの各部門を横断してきたため、「技術的に可能か」だけでなく「市場に求められるか」「事業化できるか」の視点から仕様を逆算できます。ビジネスゴールを見据えた仕様策定により、要件定義段階での手戻りを最小限に抑えます。

## Tech Stack / 技術スタック

|  |  |
| --- | --- |
| **Languages** | TypeScript · JavaScript · Python · C / C++ · Java |
| **Frontend** | Next.js 16 (App Router) · React 18 · Tailwind CSS v4 · Recharts |
| **WebGIS** | MapLibre GL JS · MapTiler · Mapbox · 3D terrain · time-series visualization |
| **AI / ML** | YOLOv8 · PyTorch (Apple Silicon / mps) · ONNX Runtime · Seed-VC · Local LLM / VLM (Ollama) · Claude Code / MCP |
| **Cloud** | Google Cloud Run · AWS (ECS Fargate, EC2) · Neon (PostgreSQL) · GitHub Actions |
| **Security** | WebAuthn / Passkey · HTTPOnly Cookie authorization · TLS |
| **Business** | Market research · Product planning · Marketing strategy · Technical writing and evangelism |
| **Roots** | Assembler · COBOL · Fortran — 18 years on control and mission-critical systems |

## Writing / 執筆記事

Hands-on verifications of emerging AI, written up for a general audience on the DiXiM Style blog.<br>
最先端 AI を自ら検証し、一般向けに読める形で発信しています。

- [AIサイバーセキュリティ最前線 〜AIに攻撃させてみたら、ちょっと怖かった話〜](https://support.digion.com/blog/2026/02/aicybersecurity/)<br>
  <sub>Letting an AI run the attack side, and what it revealed about the risk</sub>
- [宇宙からクルマを数えてみたら、"日常"という名の風景が見えてきた](https://support.digion.com/blog/2025/07/yolov8/)<br>
  <sub>Counting vehicles from optical satellite imagery with YOLOv8</sub>
- [ローカルLLMでもここまでできる！最新AIの実力を試してみたら意外な結末に…？](https://support.digion.com/blog/2025/03/new_llm/)<br>
  <sub>Benchmarking current local LLMs, DeepSeek included, on a desktop machine</sub>
- [生成AIボイスチェンジャーで、音声の可能性が爆上がり！](https://support.digion.com/blog/2025/01/ai_voice_changer/)<br>
  <sub>Zero-shot voice generation with Seed-VC, tuned for local Apple Silicon</sub>
- [音楽生成AIだけじゃない、AIで音楽がもっと面白くなる！](https://support.digion.com/blog/2024/10/digionsound_u/)<br>
  <sub>Multi-track source separation in the browser via spectral learning — exhibited at CEATEC</sub>

## Video Production / 動画制作

From scenario writing through animation, generative-AI video, original BGM, and editing — I can produce a video on my own, end to end. Suited to explainer videos for customers and promotional videos for events.<br>
動画のシナリオ作成から、アニメーション、生成AI動画、BGMの作成、動画編集までを1人で行えます。顧客への説明動画や、イベントでのPR動画などに活用できます。

Produced at DigiOn and published on the DiXiM Official Channel (click to play on YouTube):<br>
前職（株式会社デジオン）で制作し、公式 YouTube チャンネルで公開された動画です（画像を押すと YouTube で再生します）。

| | |
| --- | --- |
| [![録画番組をクラウド保存！「DiXiM U Cloud」紹介](https://img.youtube.com/vi/FmXFjabYkH8/hqdefault.jpg)](https://youtu.be/FmXFjabYkH8) | [![イナリス™️ Powered by DiXiM Imaging AI](https://img.youtube.com/vi/d4BqGYgpZco/hqdefault.jpg)](https://youtu.be/d4BqGYgpZco) |
| **[録画番組をクラウド保存！「DiXiM U Cloud」紹介](https://youtu.be/FmXFjabYkH8)**<br><sub>Product introduction for a cloud recording service</sub> | **[イナリス™️ Powered by DiXiM Imaging AI](https://youtu.be/d4BqGYgpZco)**<br><sub>Product video</sub> |

## Background / 経歴

|  |  |  |
| --- | --- | --- |
| **2003–2026** | **DigiOn,&nbsp;Inc.** | Product planning, R&D, and marketing. Led solo PoC work across AI, audio/image analysis, satellite data, and WebGIS.<br>株式会社デジオン — 製品企画・研究開発・マーケティングを歴任。AI・音響／画像解析・衛星データ・WebGIS を横断する PoC を単独で主導。 |
| **1985–2003** | **NJK&nbsp;Corp.**<br><sub>now&nbsp;NTT&nbsp;DATA&nbsp;NJK</sub> | Telecom and embedded-control system development in assembler, C, COBOL, and Fortran, dispatched to major telecom and electronics makers: team lead on telecom systems at NTT DATA; mobile-phone mail system and disaster-prevention radio system lead at MSE; DTP (electronic editing/printing) system at Kyushu Matsushita Electric; telephone-exchange test system at NEC Communication Systems.<br>株式会社エヌジェーケー（現：株式会社NTTデータNJK）— 大手通信・電機メーカーへ技術者として常駐し、アセンブラ・C・COBOL・Fortranで通信・制御系システムを開発。NTTデータで通信システムの開発リーダー、MSEで携帯電話向けメール通信システムと防災無線通信システムの開発（リーダー）、九州松下電器でDTPシステム、NEC通信システムで電話交換機のテストシステムを担当。 |

<!-- ─────────────────────────────────────────────────────────────
     ニュースリリース後に職務経歴書を公開する場合は、下記の節を有効にしてください。

## Résumé / 職務経歴書

- [職務経歴書 (PDF)](./docs/職務経歴書.pdf)

───────────────────────────────────────────────────────────── -->

## Availability / 稼働について

Going independent in **December 2026**. Open to full-remote engagements, 3–5 days a week: PoC development, AI feature integration, WebGIS platform work, and technical advisory.

> 2026年12月よりフリーランスとして独立します。フルリモート・週3〜5日で、PoC 開発、既存プロダクトへの AI 機能実装、WebGIS 基盤構築、技術顧問などのご相談を承ります。

## Contact / お問い合わせ

<!-- 公開用の連絡先（個人メール・X・LinkedIn など）をここに追加してください。
     会社のメールアドレスは退職後に使えなくなるため、掲載は避けることをおすすめします。 -->

Feel free to reach out through GitHub.<br>
ご連絡は GitHub 経由でお気軽にどうぞ。
