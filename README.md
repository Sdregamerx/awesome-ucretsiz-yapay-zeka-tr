# Ücretsiz Yapay Zeka API'leri, Python Kütüphaneleri ve Otomasyon Araçları

![son güncelleme](https://img.shields.io/badge/son%20g%C3%BCncelleme-2026-12-25-brightgreen) ![test edilen api](https://img.shields.io/badge/çal%C4%B1%C5%9Fan%20API-8%2F8-blue)

Kredi kartı istemeyen yapay zeka servisleri, yeni çıkan Python kütüphaneleri ve açık kaynak otomasyon araçları. Türkçe.

**Bu listeyi farklı yapan şey:** her API kaydı otomatik test edilir ve yanında son test tarihi yazar. Haftada iki kez, Salı ve Cuma günleri güncellenir. Çalışmayan servis işaretlenir, listede yalan bilgi kalmaz.

## İçindekiler

- [Ücretsiz ve kartsız API'ler](#ücretsiz-ve-kartsız-apiler)
- [Yeni Python kütüphaneleri](#yeni-python-kütüphaneleri)
- [Açık kaynak otomasyon araçları](#açık-kaynak-otomasyon-araçları)
- [Nasıl katkı verirsin](#nasıl-katkı-verirsin)
- [Değişiklik günlüğü](#değişiklik-günlüğü)

## Ücretsiz ve kartsız API'ler

Kredi kartı istemeden kullanabildiğin servisler. Durum sütunu her güncellemede yeniden test edilir.

| Servis | Ne veriyor | Kart ister mi | Durum | Son test |
|---|---|---|---|---|
| [Groq](https://api.groq.com) | LLM ve Whisper konuşma tanıma | hayır | ✅ çalışıyor | 2026-12-25 |
| [Openverse](https://openverse.org) | telifsiz görsel arama | hayır | ✅ çalışıyor | 2026-12-25 |
| [Pollinations](https://pollinations.ai) | metinden görsel üretme | hayır | ✅ çalışıyor | 2026-12-25 |
| [PyPI JSON](https://pypi.org) | paket bilgisi | hayır | ✅ çalışıyor | 2026-12-25 |
| [Wikimedia REST](https://wikimedia.org) | ansiklopedi ve görsel | hayır | ✅ çalışıyor | 2026-12-25 |
| [Frankfurter](https://frankfurter.dev) | döviz kuru | hayır | ✅ çalışıyor | 2026-12-25 |
| [Open-Meteo](https://open-meteo.com) | hava durumu | hayır | ✅ çalışıyor | 2026-12-25 |
| [CoinGecko](https://coingecko.com) | kripto fiyat | hayır | ✅ çalışıyor | 2026-12-25 |

## Yeni Python kütüphaneleri

PyPI'da yeni yayınlanan, puanlamayı geçen paketler. Puan; sürüm sayısı, kaynak kod deposunun varlığı, lisans ve açıklama kalitesinden hesaplanır.

| Paket | Sürüm | Ne işe yarar | Puan | Eklendi |
|---|---|---|---|---|
| [epw-weather-mcp](https://pypi.org/project/epw-weather-mcp/) | 0.2.1 | Open-source weather data MCP server for AI agents, built for building energy simulation | 75 | 2026-12-25 |
| [nousergon-lib](https://pypi.org/project/nousergon-lib/) | 0.124.439 | Shared Python utilities for scheduled jobs, AWS and GitHub automation, cost control, retri | 80 | 2026-12-25 |
| [orange-gualbe-toolbox](https://pypi.org/project/orange-gualbe-toolbox/) | 0.10.0 | Utilidades visuales de ciencia de datos para Orange Data Mining. | 90 | 2026-12-25 |
| [beaconry](https://pypi.org/project/beaconry/) | 0.0.27 | Monitoring notifications that remember what they said and why: alert evaluation, a scrubbe | 90 | 2026-12-25 |
| [orcalayer-mcp](https://pypi.org/project/orcalayer-mcp/) | 0.5.47 | MCP server for the OrcaLayer Polymarket smart money and whale analytics API: win rate, sma | 95 | 2026-12-25 |
| [facto-rust](https://pypi.org/project/facto-rust/) | 0.3.0 | Factor analysis (PCA, CA, MCA, MFA) in Rust, validated against FactoMineR. | 80 | 2026-12-22 |
| [earnings-anatomy](https://pypi.org/project/earnings-anatomy/) | 0.1.1 | Official Python SDK for the Earnings Anatomy SEC 10-K/10-Q & Income Statement REST API. | 80 | 2026-12-22 |
| [uber-mcp](https://pypi.org/project/uber-mcp/) | 0.10.0 | Unofficial MCP server for Uber rides: places, live fares, ride requests behind a confirm s | 90 | 2026-12-22 |
| [nuv](https://pypi.org/project/nuv/) | 0.8.0 | Scaffold opinionated uv Python projects | 90 | 2026-12-22 |
| [turbine-tech-assist](https://pypi.org/project/turbine-tech-assist/) | 3.0.0 | Website for wind turbine technicians: fault codes, spare parts, task lists, a turbine map  | 90 | 2026-12-22 |
| [plattli](https://pypi.org/project/plattli/) | 0.28.0 | Plättli is an opinionated dataformat for logging a series of metrics | 90 | 2026-12-18 |
| [opik](https://pypi.org/project/opik/) | 2.5.3 | Comet tool for logging and evaluating LLM traces | 90 | 2026-12-18 |
| [loguru-discord](https://pypi.org/project/loguru-discord/) | 2.2.2 | A lightweight sink for Loguru that forward logs to Discord via the Webhook API. | 90 | 2026-12-18 |
| [postext](https://pypi.org/project/postext/) | 1.144.0 | Typeset books from Python with Postext: PDF, HTML, EPUB, page images and Word from a .post | 90 | 2026-12-18 |
| [verimath](https://pypi.org/project/verimath/) | 0.3.0 | Exact mathematical answer verification with domain-aware comparisons and structured diagno | 90 | 2026-12-18 |
| [anchordoc](https://pypi.org/project/anchordoc/) | 0.11.0 | Structured long-PDF retrieval, cross-page evidence localization, quote verification, and a | 75 | 2026-12-15 |
| [botsting](https://pypi.org/project/botsting/) | 0.0.7 | Evidence-first security testing for LLM applications: report what was proven, not what loo | 75 | 2026-12-15 |
| [mcp-sqlite-fm](https://pypi.org/project/mcp-sqlite-fm/) | 0.2.1 | SQLite MCP server for schema inspection, sampling and SQL queries, read-only by default | 75 | 2026-12-15 |
| [scitex-live-paper](https://pypi.org/project/scitex-live-paper/) | 0.5.48 | Interactive, AI-verifiable live rendering of research manuscripts (provider-neutral eviden | 90 | 2026-12-15 |
| [search1api](https://pypi.org/project/search1api/) | 0.11.0 | Official Python client for Search1API | 90 | 2026-12-15 |
| [spatialist](https://pypi.org/project/spatialist/) | 0.20.3 | a Python module for spatial data handling | 90 | 2026-12-11 |
| [picsart-ai-sdk](https://pypi.org/project/picsart-ai-sdk/) | 0.42.0 | Python SDK for 100+ AI models — image, video, audio, and text generation with Picsart (par | 90 | 2026-12-11 |
| [avibe-os](https://pypi.org/project/avibe-os/) | 3.2.12 | The local-first Agent OS: desktop apps for Mac and Windows, an iPhone app, and a command l | 90 | 2026-12-11 |
| [codat-lending](https://pypi.org/project/codat-lending/) | 13.0.0 | Make credit decisions backed by enhanced financials, metrics, reports, and data integrity  | 90 | 2026-12-11 |
| [mayatk](https://pypi.org/project/mayatk/) | 0.39.3 | Python toolkit for Autodesk Maya: modeling, UV, materials, animation, rigging, lighting an | 90 | 2026-12-11 |
| [unisupermimic](https://pypi.org/project/unisupermimic/) | 0.1.4 | SuperMimic as a library: one differentiable world model, trained on any task that provides | 90 | 2026-12-08 |
| [runsealtech](https://pypi.org/project/runsealtech/) | 0.3.1 | Runseal: the receipt native sandbox for AI agents. Every run returns a verifiable AER-1 re | 90 | 2026-12-08 |
| [ptb-sdk](https://pypi.org/project/ptb-sdk/) | 0.2.6 | Official Python SDK for the PTB Public API: Indonesia Stock Exchange (IDX/BEI) data & anal | 90 | 2026-12-08 |
| [datacron](https://pypi.org/project/datacron/) | 2026.1208.0 | Local-first MCP server that exposes a Markdown vault through MCP. | 90 | 2026-12-08 |
| [nekomata](https://pypi.org/project/nekomata/) | 1.10.4 | Package to extract, visualize, convert and study interactions from database into executabl | 95 | 2026-12-08 |
| [korean-docs-mcp](https://pypi.org/project/korean-docs-mcp/) | 0.1.1 | MCP server that lets Claude, Cursor and other agents search local Korean documents (HWP, H | 75 | 2026-12-04 |
| [langchain-numbers-sg](https://pypi.org/project/langchain-numbers-sg/) | 0.1.1 | LangChain tools for Singapore rates, prices and money rules from Numbers.sg: SORA, T-bills | 75 | 2026-12-04 |
| [kicad-skill](https://pypi.org/project/kicad-skill/) | 0.1.1 | KiCad 10 boards as code on kicad-cli, without the SWIG bindings: checks, fab and JLCPCB ou | 80 | 2026-12-04 |
| [ai-change-impact-prototype](https://pypi.org/project/ai-change-impact-prototype/) | 0.4.0 | Local-first change impact analysis and visual reports for RAG applications | 80 | 2026-12-04 |
| [randonneuring-connect-mcp](https://pypi.org/project/randonneuring-connect-mcp/) | 5.0.5 | Universal MCP tools for randonneuring data - 5 tools work across all sources (LRM, Audax I | 95 | 2026-12-04 |
| [scipkit](https://pypi.org/project/scipkit/) | 0.2.1 | Scientific perception for language models: unified evaluation, projector loading, and trai | 75 | 2026-12-01 |
| [mcp-sap-gui](https://pypi.org/project/mcp-sap-gui/) | 0.6.3 | MCP Server for SAP GUI Scripting automation | 85 | 2026-12-01 |
| [agent-learning-kit](https://pypi.org/project/agent-learning-kit/) | 0.3.8 | Unified Future AGI SDK for agent learning workflows. | 90 | 2026-12-01 |
| [odoo-addon-fs-storage](https://pypi.org/project/odoo-addon-fs-storage/) | 19.0.1.1.3.5 | Implement the concept of Storage with amazon S3, sftp... | 90 | 2026-12-01 |
| [axor-backend](https://pypi.org/project/axor-backend/) | 0.7.13 | FastAPI backend: trace ingest, control plane (SSE+POST), replay and provenance API. | 95 | 2026-12-01 |

## Açık kaynak otomasyon araçları

Son 30 günde açılmış, yıldız hızı yüksek depolar. Yıldız hızı günlük kazanılan yıldız demektir, tek seferlik zirveleri değil süregelen ilgiyi ölçer.

| Depo | Ne işe yarar | Yıldız | Yıldız/gün | Eklendi |
|---|---|---|---|---|
| [Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index) | Markdown-first pre-training knowledge base & lite-graph: 354 specs, 1,450 edges, | 1802 | 360.4 | 2026-12-25 |
| [diasartem381/pipedream-mcp](https://github.com/diasartem381/pipedream-mcp) | Pipedream Mcp is a server that connects AI assistants to Pipedream workflows on  | 263 | 131.5 | 2026-12-25 |
| [Mars-CRM-Agent/OpenSkydive](https://github.com/Mars-CRM-Agent/OpenSkydive) | Background MCP computer use for any AI agent on macOS (available) and Windows (a | 347 | 38.6 | 2026-12-25 |
| [bear-craft-node/b-r-automation-studio](https://github.com/bear-craft-node/b-r-automation-studio) | B&R Automation Studio is an engineering environment used to program and configur | 398 | 33.2 | 2026-12-25 |
| [aels/redcat](https://github.com/aels/redcat) | Hypothesis-driven red-team plugin for AI agents, with deterministic routing, evi | 377 | 16.4 | 2026-12-25 |
| [dreamshiftdev/dreamshift](https://github.com/dreamshiftdev/dreamshift) | Background AI agents with your tools, logins and connectors. They work until don | 336 | 18.7 | 2026-12-22 |
| [mehmetdong/prodad-adorage-3](https://github.com/mehmetdong/prodad-adorage-3) | Prodad Adorage 3; video effects and transitions plugin for the Windows desktop;  | 391 | 65.2 | 2026-12-22 |
| [khang99kl/orca](https://github.com/khang99kl/orca) | orca: run a fleet of bots with your own subscription — Claude Code, Codex, Grok  | 392 | 130.7 | 2026-12-22 |
| [chuongmep/bim-skills](https://github.com/chuongmep/bim-skills) | Turned a whole BIM team's know-how into skills for AI agents. Free and open sour | 96 | 19.2 | 2026-12-22 |
| [bharinosha/best-ai-stocks](https://github.com/bharinosha/best-ai-stocks) | Best AI stocks — open-source ranker that scores US AI stocks on growth, profitab | 198 | 39.6 | 2026-12-22 |
| [kyegomez/Open-Neon](https://github.com/kyegomez/Open-Neon) | A single-file PyTorch implementation of an open, research-oriented Gemini 4 Neon | 109 | 36.3 | 2026-12-18 |
| [gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) | Turn any data (text, PDF, Office, HWP, images, audio, video) into a verified, sc | 1211 | 100.9 | 2026-12-18 |
| [codeWithNitish01/OpenUltron](https://github.com/codeWithNitish01/OpenUltron) | Your own voice AI assistant ("Ultron") for your PC, for $0. It knows your voice  | 1318 | 65.9 | 2026-12-18 |
| [Gradiated/grad](https://github.com/Gradiated/grad) | Open-source post-training stack for developers. Train, evaluate and ship task-sp | 1438 | 68.5 | 2026-12-18 |
| [Gradiated/grad](https://github.com/Gradiated/grad) | Open-source post-training stack for developers. Train, evaluate and ship task-sp | 1438 | 68.5 | 2026-12-18 |
| [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse) | AI assistant and MCP bridge for Blender: chat with a local or cloud model that b | 1458 | 182.2 | 2026-12-15 |
| [MassLab-SII/WorldAAKit](https://github.com/MassLab-SII/WorldAAKit) | WorldAA's unified evaluation toolkit for world models, spanning visual understan | 249 | 35.6 | 2026-12-15 |
| [sherwinvishesh/Intelligent-Model-Router](https://github.com/sherwinvishesh/Intelligent-Model-Router) | Stop paying top-model prices for easy prompts. A free, open-source router scores | 802 | 42.2 | 2026-12-15 |
| [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) | Two paths in one repo: learn quant trading from zero, or trade now with a team o | 1091 | 363.7 | 2026-12-15 |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | The #1 open-source alternative to OpenAI Skydive. Talk, it clicks. Voice + scree | 1095 | 1095.0 | 2026-12-15 |
| [d3xvn/pawn](https://github.com/d3xvn/pawn) | A 0.94M-parameter chess transformer that plays without search: 74.6% on DeepMind | 361 | 90.2 | 2026-12-11 |
| [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) | Blender MCP, in Rust. 20x faster tool calls. | 1239 | 177.0 | 2026-12-11 |
| [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) | Your own uncensored AI on your computer or phone. One command checks your device | 2860 | 2860.0 | 2026-12-11 |
| [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) | Spends your leftover AI tokens while you sleep, turning the ideas in your notes  | 770 | 385.0 | 2026-12-11 |
| [Horace-Maxwell/factpack](https://github.com/Horace-Maxwell/factpack) | 📰 Your personal daily news briefing agent. Reads 400+ sources overnight and send | 123 | 12.3 | 2026-12-11 |
| [brainintelli/BioSignal-Guided-LLM-Reinforcement-Learning](https://github.com/brainintelli/BioSignal-Guided-LLM-Reinforcement-Learning) | Biosignal-guided reinforcement learning for LLM agents: offline organoid neural  | 747 | 53.4 | 2026-12-08 |
| [weavon/weavon](https://github.com/weavon/weavon) | Drop-in Pandoc 3.14 replacement in safe Rust. 56 input and 83 output formats, Lu | 906 | 32.4 | 2026-12-08 |
| [theoperatorlogs/operator-clipper](https://github.com/theoperatorlogs/operator-clipper) | Live and past stream clipper: finds the moments, judges them with Claude, posts  | 106 | 11.8 | 2026-12-08 |
| [piomin/ai-software-factory](https://github.com/piomin/ai-software-factory) | AI Software Factory running on Kubernetes / OpenShift with Tekton and vLLM | 283 | 14.9 | 2026-12-08 |
| [haziqahmedqasmi/PeakCut](https://github.com/haziqahmedqasmi/PeakCut) | AI clipping for long videos and live streams: captioned 9:16 clips for Shorts, R | 2267 | 94.5 | 2026-12-08 |
| [brunnojob/reporelief](https://github.com/brunnojob/reporelief) | Turn repository maintenance into an actionable plan. Local-first CLI + browser w | 288 | 10.7 | 2026-12-04 |
| [ysunyang4/Nexus](https://github.com/ysunyang4/Nexus) | A local runtime for AI agents — persistent execution with checkpoints and rollba | 533 | 26.6 | 2026-12-04 |
| [logitcai/tinybrain](https://github.com/logitcai/tinybrain) | A Chinese-first small language model built from scratch: open 60B-token dataset, | 609 | 29.0 | 2026-12-04 |
| [mankidev/antialgorithm](https://github.com/mankidev/antialgorithm) | Agent skill that steers the model away from its first, most average pick in crea | 1206 | 60.3 | 2026-12-04 |
| [sous-labs/songe](https://github.com/sous-labs/songe) | A training engine for your local model, using your idle compute | 1265 | 97.3 | 2026-12-04 |
| [phil-haderer/pxc](https://github.com/phil-haderer/pxc) | Generative AI for PhotoCraft: text to image, expand, fill, remove, edit and upsc | 215 | 16.5 | 2026-12-01 |
| [screedelta61/uvr5-local-ai](https://github.com/screedelta61/uvr5-local-ai) | UVR5, UVR5 Download Free Windows x64, UVR5 Pro Portable Setup Studio Edition, Uv | 226 | 226.0 | 2026-12-01 |
| [Kirkh805/roop-unleashed-local-ai-x64](https://github.com/Kirkh805/roop-unleashed-local-ai-x64) | Roop Unleashed, Roop Unleashed Windows x64 Portable, Roop Unleashed Local AI Web | 245 | 245.0 | 2026-12-01 |
| [herongcc/kohya-ss-gui-local-ai-win64](https://github.com/herongcc/kohya-ss-gui-local-ai-win64) | Kohya SS GUI, Kohya SS GUI Windows x64 Portable, Kohya SS GUI Local AI WebUI FP8 | 254 | 254.0 | 2026-12-01 |
| [drawbridgeoasis19/gpt-sovits-local-ai-x64](https://github.com/drawbridgeoasis19/gpt-sovits-local-ai-x64) | GPT-SoVITS, GPT-SoVITS Download Free Windows x64, GPT-SoVITS Pro Portable Setup  | 297 | 297.0 | 2026-12-01 |

## Nasıl katkı verirsin

Bildiğin ücretsiz bir servis eksikse issue aç, şu üç bilgiyi yaz: servisin adresi, ne verdiği, kredi kartı isteyip istemediği. Test adresini de yazarsan bir sonraki güncellemede otomatik test edilir.

Listeden düşmesi gereken bir kayıt görürsen de issue aç. Zaten her güncellemede test ediliyor ama gözden kaçabilir.

## Değişiklik günlüğü

- **2026-12-25** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor
- **2026-12-22** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor
- **2026-12-18** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor
- **2026-12-15** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor
- **2026-12-11** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor
- **2026-12-08** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor
- **2026-12-04** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor
- **2026-12-01** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor
- **2026-11-27** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor
- **2026-11-24** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor
- **2026-11-20** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor
- **2026-11-17** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor

---

Bu liste bir otomasyon tarafından üretiliyor. Kaynaklar: PyPI akışları, GitHub arama API'si ve canlı servis testleri. Hiçbir kayıt elle uydurulmuyor.