# Ücretsiz Yapay Zeka API'leri, Python Kütüphaneleri ve Otomasyon Araçları

![son güncelleme](https://img.shields.io/badge/son%20g%C3%BCncelleme-2026-12-15-brightgreen) ![test edilen api](https://img.shields.io/badge/çal%C4%B1%C5%9Fan%20API-8%2F8-blue)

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
| [Groq](https://api.groq.com) | LLM ve Whisper konuşma tanıma | hayır | ✅ çalışıyor | 2026-12-15 |
| [Openverse](https://openverse.org) | telifsiz görsel arama | hayır | ✅ çalışıyor | 2026-12-15 |
| [Pollinations](https://pollinations.ai) | metinden görsel üretme | hayır | ✅ çalışıyor | 2026-12-15 |
| [PyPI JSON](https://pypi.org) | paket bilgisi | hayır | ✅ çalışıyor | 2026-12-15 |
| [Wikimedia REST](https://wikimedia.org) | ansiklopedi ve görsel | hayır | ✅ çalışıyor | 2026-12-15 |
| [Frankfurter](https://frankfurter.dev) | döviz kuru | hayır | ✅ çalışıyor | 2026-12-15 |
| [Open-Meteo](https://open-meteo.com) | hava durumu | hayır | ✅ çalışıyor | 2026-12-15 |
| [CoinGecko](https://coingecko.com) | kripto fiyat | hayır | ✅ çalışıyor | 2026-12-15 |

## Yeni Python kütüphaneleri

PyPI'da yeni yayınlanan, puanlamayı geçen paketler. Puan; sürüm sayısı, kaynak kod deposunun varlığı, lisans ve açıklama kalitesinden hesaplanır.

| Paket | Sürüm | Ne işe yarar | Puan | Eklendi |
|---|---|---|---|---|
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
| [gridding-py](https://pypi.org/project/gridding-py/) | 1.1.1 | Build geographical grids | 70 | 2026-11-27 |
| [naturgy-cli](https://pypi.org/project/naturgy-cli/) | 0.1.1 | JSON-first CLI for your own Naturgy España (Omega) account | 70 | 2026-11-27 |
| [jetstan-ev-software](https://pypi.org/project/jetstan-ev-software/) | 0.1.22 | The vehicle software payload for Jetstan electric vehicles - independently versioned from  | 75 | 2026-11-27 |
| [headline-antidote](https://pypi.org/project/headline-antidote/) | 0.1.1 | Checks that the news headline an LLM reads is the text a human reader sees: homoglyphs, hi | 75 | 2026-11-27 |
| [easyship-mcp](https://pypi.org/project/easyship-mcp/) | 0.6.9 | MCP server for Easyship — get shipping rates and track shipments | 90 | 2026-11-27 |
| [nanoware-photon](https://pypi.org/project/nanoware-photon/) | 0.1.0b1 | Photon by Nanoware AI — ~49 MB offline Python & TypeScript patch engine & MCP server. | 65 | 2026-11-24 |
| [uzmorph-segtok](https://pypi.org/project/uzmorph-segtok/) | 0.1.0 | Ending-Constrained Neural Morphological Segmentation and Tokenization for Uzbek | 65 | 2026-11-24 |
| [xarray-behave](https://pypi.org/project/xarray-behave/) | 0.37.8 | xarray tools for behavioral data. | 85 | 2026-11-24 |
| [worktrust](https://pypi.org/project/worktrust/) | 0.11.21 | The WorkTrust CLI, using the same measurement engine as npm | 85 | 2026-11-24 |
| [finanfut-billing-sdk](https://pypi.org/project/finanfut-billing-sdk/) | 2.29.0 | Python SDK for Finanfut Billing External API | 90 | 2026-11-24 |
| [ragpick](https://pypi.org/project/ragpick/) | 0.5.0 | Choose, build, evaluate, and run the right RAG architecture — architecture as code. | 90 | 2026-11-20 |
| [pyjuiz](https://pypi.org/project/pyjuiz/) | 0.3.0 | Python binding interface for JUIZ robot middleware components | 95 | 2026-11-20 |
| [juiz-cli](https://pypi.org/project/juiz-cli/) | 0.3.0 | JUIZ robot middleware: the juiz command for Python users (no Rust toolchain needed) | 95 | 2026-11-20 |
| [drawlib](https://pypi.org/project/drawlib/) | 0.3.15 | Pure-Python library for Illustration, Diagrams, Documentation, and Slides as Code (HTML/PD | 95 | 2026-11-20 |
| [django-queryable-properties](https://pypi.org/project/django-queryable-properties/) | 1.14.0 | Write Django model properties that can be used in database queries. | 95 | 2026-11-20 |

## Açık kaynak otomasyon araçları

Son 30 günde açılmış, yıldız hızı yüksek depolar. Yıldız hızı günlük kazanılan yıldız demektir, tek seferlik zirveleri değil süregelen ilgiyi ölçer.

| Depo | Ne işe yarar | Yıldız | Yıldız/gün | Eklendi |
|---|---|---|---|---|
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
| [swipt-automation/swipt](https://github.com/swipt-automation/swipt) | The universal iOS automation platform | 595 | 20.5 | 2026-11-27 |
| [Dodaios/ste80-humanizer](https://github.com/Dodaios/ste80-humanizer) | STE80 Humanizer: agent skill that removes AI tells and rewrites text 80% of the  | 1163 | 68.4 | 2026-11-27 |
| [opensetlabs/openset-llm](https://github.com/opensetlabs/openset-llm) | Fast local LLM inference on plain CPUs. No GPU, 8 GB of RAM. OpenAI-compatible s | 1946 | 149.7 | 2026-11-27 |
| [Basil0879/steam-game-idler](https://github.com/Basil0879/steam-game-idler) | Free Steam idler for trading card farming, achievement management, playtime boos | 681 | 227.0 | 2026-11-27 |
| [opensetlabs/openset-llm](https://github.com/opensetlabs/openset-llm) | Fast local LLM inference on plain CPUs. No GPU, 8 GB of RAM. OpenAI-compatible s | 1946 | 149.7 | 2026-11-27 |
| [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) | 20 AI testers on 20 different phones, in parallel, on GitHub's free runners: Cla | 1620 | 231.4 | 2026-11-24 |
| [sybil-solutions/inference-optimisation-skill](https://github.com/sybil-solutions/inference-optimisation-skill) | Agent skill for hill-climbing local LLM serving speed (decode, speculative decod | 2368 | 338.3 | 2026-11-24 |
| [mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork) | The AI-native engine for teams and their agents. Multi-harness, multi-agent, sel | 7450 | 286.5 | 2026-11-24 |
| [Fanqi89/dsh-craft-anything](https://github.com/Fanqi89/dsh-craft-anything) | Craft Anything for DeepSeek Harness: mcp__craft__* MCP bridge to the local craft | 444 | 24.7 | 2026-11-24 |
| [w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot) | Open-source, local-first AI agent team for your desktop: multi-agent group chats | 531 | 177.0 | 2026-11-24 |
| [osarhiemenaiyevbosa-cloud/ai-manus](https://github.com/osarhiemenaiyevbosa-cloud/ai-manus) | AI Manus is a general-purpose AI Agent system that supports running various tool | 152 | 11.7 | 2026-11-20 |
| [Gigachad-byte/ai-manus](https://github.com/Gigachad-byte/ai-manus) | AI Manus is a general-purpose AI Agent system that supports running various tool | 152 | 11.7 | 2026-11-20 |
| [willsmanuel123-creator/ai-manus](https://github.com/willsmanuel123-creator/ai-manus) | AI Manus is a general-purpose AI Agent system that supports running various tool | 152 | 11.7 | 2026-11-20 |
| [thecoderrrer/ai-manus](https://github.com/thecoderrrer/ai-manus) | AI Manus is a general-purpose AI Agent system that supports running various tool | 152 | 11.7 | 2026-11-20 |
| [google-deepmind/robotics-antigravity-plugin](https://github.com/google-deepmind/robotics-antigravity-plugin) | GDM Robotics Skills for agentic robotics workflows across simulation and real ro | 158 | 52.7 | 2026-11-20 |

## Nasıl katkı verirsin

Bildiğin ücretsiz bir servis eksikse issue aç, şu üç bilgiyi yaz: servisin adresi, ne verdiği, kredi kartı isteyip istemediği. Test adresini de yazarsan bir sonraki güncellemede otomatik test edilir.

Listeden düşmesi gereken bir kayıt görürsen de issue aç. Zaten her güncellemede test ediliyor ama gözden kaçabilir.

## Değişiklik günlüğü

- **2026-12-15** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor
- **2026-12-11** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor
- **2026-12-08** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor
- **2026-12-04** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor
- **2026-12-01** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor
- **2026-11-27** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor
- **2026-11-24** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor
- **2026-11-20** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor
- **2026-11-17** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor
- **2026-11-13** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor
- **2026-11-10** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor
- **2026-11-06** — 5 kütüphane, 5 araç eklendi; 8/8 API çalışıyor

---

Bu liste bir otomasyon tarafından üretiliyor. Kaynaklar: PyPI akışları, GitHub arama API'si ve canlı servis testleri. Hiçbir kayıt elle uydurulmuyor.