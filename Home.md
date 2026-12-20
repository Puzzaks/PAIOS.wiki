# PAIOS — Personal AI Operating System

Welcome to the official **PAIOS (`page.puzzak.paios`)** Wiki, synced with **`v1.10.0+26122001`**.

**PAIOS** is a 100% offline-by-default, private Android interface and system digital assistant powered locally by Google's **Gemini Nano** via **Android AICore** (`com.google.android.aicore`) and **ML Kit GenAI (`com.google.mlkit:genai-prompt:1.0.0-beta5`)**.

> [!NOTE]
> **100% Offline-by-Default Privacy Guarantee**: Prompts, chats, camera captures, gallery photos, and screen inspection context stay on your device. Inference runs locally on your NPU/TPU with zero mandatory cloud LLM keys or remote model servers. Optional online capabilities (**Remote MCP Servers**, **Self-Hosted SearXNG**, **Wikipedia**, **Open-Meteo Weather**, and user-triggered **Google Gemini Cloud Handoff**) are strictly opt-in and **disabled by default**.

> [!TIP]
> **New to PAIOS or troubleshooting AICore?** Start with the **[[FAQ]]** for offline privacy answers, `ErrorCode 601`/`606`/`-101` fixes, Nano `v3` vs `v4`, `inspect_screen`, and Nightly opt-in steps.

---

## `v1.10.0` Highlights

- **Remote MCP Servers (Streamable HTTP `2025-03-26`) & Sub-Agent Pipeline**: Connect external MCP servers via the full-screen **Add MCP Server** page (with auto-filtered `You.com`, `PromptQuorum`, and `DeepWiki` presets), backed by a 3-stage on-device sub-agent pipeline (**Orchestrator -> Tool Router -> 2-Chunk Map-Reduce Distiller**), 0ms lexical auto-routing, Material 3 `@server` mention autocomplete, 1-shot self-healing argument retry, and live status pills (`Routing…`, `Calling…`, `Retrying…`, `Distilling…`).
- **Android Floating Chat Bubbles (`BubbleMetadata`)**: Pop out any conversation from the AppBar (`Icons.picture_in_picture_alt_rounded`) into a Play-Store-safe Android Notification Bubble powered by a single shared `FlutterEngineCache` rendering the real `ChatPage(isBubble: true)` with full MCP, `@mentions`, tool pills, thinking blocks, TTS, and Gemini handoff.
- **Proactive `"I know a guy…"` Google Gemini Cloud Handoff (`ACTION_SEND`)**: Automatic suggestion pill on refusal, cutoff, or AICore error plus an on-demand sparkle icon under AI bubbles, packaging your prompt, up to 4 prior turns, and Nano's reply excerpt into Google Gemini (with Android Share Sheet / Web UI clipboard fallback).
- **Self-Hosted SearXNG Web Search & Wikipedia Fallback**: Configurable self-hosted SearXNG (`formats: [html, json]`) with a live connection tester, URL-required toggle guard, and instant Wikipedia fallback.
- **Local AI Server (`:11435`), Self-Hosted Web UI & Speech Services Companion**: OpenAI-compatible on-device HTTP server with embedded offline Flutter Web UI, OLED Ambient Lockscreen Dashboard, and `page.puzzak.speech` STT/TTS companion integration alongside ML Kit GenAI `1.0.0-beta5` and 6-language localization (`en`, `uk`, `zh`, `zh-Hans`, `de`, `tr`).

---

## Join Beta & Nightly Releases

Want early access to upcoming Gemini Nano v4, M3x Mesh, and UI updates?

1. **Google Group Tester Opt-In (Required for Play Nightlies)**: Join the [PAIOS Nightlies Google Group](https://groups.google.com/g/paios-nightlies).
2. **Google Play Testing Program**: After joining the group, opt in via [Google Play Testing (`page.puzzak.paios`)](https://play.google.com/apps/testing/page.puzzak.paios) or view the [Google Play Store listing](https://play.google.com/store/apps/details?id=page.puzzak.paios).
3. **GitHub Nightly Prereleases**: Download signed APKs directly from [Puzzaks/PAIOS Releases](https://github.com/Puzzaks/PAIOS/releases).

---

## Wiki Guides

| Guide | What You Will Find |
| :--- | :--- |
| [Frequently Asked Questions (FAQ)](FAQ) | Offline privacy, `601`/`606`/`-101` AICore fixes, Nano `v3` vs `v4`, `inspect_screen`, `M3x Mesh` (`PTK`, `Speech Services`), `zh-Hans`, `.md` prompts, and Nightlies |
| [Architecture & Model Variants](Architecture-and-Model-Variants) | Flutter (`AIEngine`) + Hive `'paios_storage'` + `SharedPreferences` bridge vs native Kotlin Overlay, Nano `v3`/`v4`, `beta5` features, and reliability pipeline |
| [Supported Devices & AICore Error Taxonomy](Supported-Devices-and-AICore-Errors) | Verified hardware matrix (`Pixel 8/9/10`, `Galaxy S24/Z6/S25`, `Dimensity 9300+`), Developer Options setup, and `GenAiException.ErrorCode` recovery guide |
| [System Assistant Overlay & Screen Inspection](System-Assistant-Overlay) | `PaiosVoiceInteractionService`, `MeshOverlayActivity` Mode A & Mode B, lazy `inspect_screen` (`3`-turn TTL), camera/gallery vision, auto-archiving, and Android Floating Chat Bubbles (`BubbleMetadata`) |
| [M3x Mesh Ecosystem & Extensions](M3x-Mesh-and-Extensions) | Inter-app `ContentProvider` (`content://page.puzzak.paios.mesh`), PTK (`page.puzzak.ptk`), Alerts, `Speech Services` (`page.puzzak.speech`), `16s` IPC timeout, and built-in offline/online modules |
| [Remote MCP & Cloud Handoff](Remote-MCP-and-Cloud-Handoff) | Streamable HTTP (`2025-03-26`) Remote MCP servers, 3-stage on-device sub-agent pipeline, `@server` mentions, self-hosted SearXNG web search, and `"I know a guy…"` Google Gemini Cloud Handoff |
| [Building M3x Mesh Extensions](Building-M3x-Mesh-Extensions) | Developer guide for third-party M3x Mesh extensions using [`m3x_mesh`](https://pub.dev/packages/m3x_mesh), Android manifest visibility, JSON-RPC 2.0 IPC, headless handlers, and trust gating |
| [Local AI Server & Eval Suite](Local-AI-Server-and-Eval-Suite) | Embedded OpenAI-compatible HTTP server (`11435`), self-hosted Flutter Web UI, OLED Ambient Lockscreen Dashboard, VS Code Continue pass-through vs `paios-local` agent mode, and `scripts/paios_eval_runner.py` |
| [Offline Tooling & Built-in Documentation](Offline-Tooling-and-Documentation) | 23-page Docs Explorer, 3-tier SWR sync, `query_aicore_documentation` RAG, and built-in offline/online extension modules |
| [Localization & Prompts](Localization-and-Prompts) | 6 bundled locales, script-aware Chinese resolution, mojibake-immune `Dictionary`, slim `system_default.md`, and SAF UTF-8 `.md` prompt sync |
| [Building from Source](Building-from-Source) | Prerequisites, `flutter pub get`, Dart & Kotlin unit test suites, and `flutter build apk --release` debug-signing fallback |
| [Roadmap & Changelog](Roadmap-and-Changelog) | Full `v1.8.0`–`v1.10.0` release history and Phase 1–4.7 roadmap |

---

## Disclaimer

PAIOS is an independent, third-party open-source client and is not officially affiliated with, endorsed by, or sponsored by Google. "Gemini" is a trademark of Google, LLC. Versions prior to `1.1.2` used a legacy package ID and are no longer supported (see the [[FAQ]]).
