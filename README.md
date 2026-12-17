# 2026 AI Voice Recorder Specifications & 24-Month TCO Dataset

Open, machine-readable JSON (`data/recorders-2026.json`) and CSV (`data/recorders-2026.csv`) reference dataset + zero-dependency Node.js CLI calculator comparing **hardware price, free monthly transcription allowances, Pro/Unlimited annual plans, local vs. cloud AI processing, raw `.WAV` retention, and MCP/CLI support** across 16+ AI voice recorders & European AI transcription tools.


> **Interactive Web Calculator & Direct CSV/JSON Downloads:** [https://ai-recorder-tco.netlify.app/](https://ai-recorder-tco.netlify.app/) · **CERN Zenodo DOI:** [10.5281/zenodo.24393747](https://doi.org/10.5281/zenodo.24393747)

### Install via Homebrew (macOS & Linux)

```bash
brew tap onemira-space/tap
brew install recorder-tco
```

## Install as an AI Agent Skill (Claude Code, Cursor, Codex, Gemini CLI)

```bash
npx skills add onemira-space/ai-voice-recorder-tco-dataset
# Or in Claude Code: /plugin marketplace add onemira-space/ai-voice-recorder-tco-dataset
```

## Run the 24-Month TCO Calculator (`npx`)

```bash
# Calculate 2-year Total Cost of Ownership at 900 recording minutes/month (~3.5 hrs/week)
npx github:onemira-space/ai-voice-recorder-tco-dataset --minutes 900 --months 24

# Filter to devices with built-in offline Local LLM note generation
npx github:onemira-space/ai-voice-recorder-tco-dataset --minutes 1500 --months 24 --local-only
```

## Reading a result

The CLI compares the included transcription path first. Optional features can change the cost even when the minutes fit. Start with [a local count of your recording minutes](https://onemira-space.github.io/tools/transcription-minutes/). The calculator can round each file separately, and the exported CSV omits filenames.

| US example checked December 18, 2026 | Device with included transcription | Device plus two full years of Pro |
| --- | ---: | ---: |
| [Pocket](https://heypocket.com/pages/home4-pricing) | $99 | $99 + 2 × $239.88 = $578.76 |
| [Omi](https://www.omi.me/pages/pendant) | $129 | $129 + 2 × $269.91 = $668.82 |

Pocket Free keeps summaries for 30 days. Omi includes unlimited on-phone transcription and 300 premium minutes per month. The Omi example uses its [annual FAQ price](https://www.omi.me/pages/learn-omi-faq). The [help center](https://help.omi.me/en/articles/12058411-understanding-omi-subscriptions) points to the app for the current offer. The two examples exclude trial offsets and taxes. Other rows retain the December 6 snapshot.

A blank or null battery duration means the maker quotes typical days of use. Converting those days to continuous recording hours would be misleading.

## Covered Recorders & Official Comparison Guides

- **[OneMira C1](https://onemira.com/products/c1)** (`$0/mo` Local AI, Works Standalone, Speaker ID, Zero Cloud) — [Full Comparison Matrix](https://onemira.com/compare)
- **[Plaud Note](https://onemira.com/compare/plaud-note)** · **[Plaud Note Pro](https://onemira.com/compare/plaud-note-pro)** · **[Plaud NotePin S](https://onemira.com/compare/plaud-notepin)** · **[All Plaud Alternatives](https://onemira.com/blogs/plaud-alternatives)**
- **[HeyPocket (Pocket AI)](https://onemira.com/compare/heypocket)** · **[Plaud vs Pocket vs Notta Memo](https://onemira.com/blogs/plaud-vs-pocket-ai-vs-notta-memo-vs-onemira-c1-head-to-head)**
- **[Omi AI Wearable](https://onemira.com/compare/omi)** · **[Fieldy 3](https://onemira.com/compare/fieldy)** · **[Amazon Bee Frontier](https://onemira.com/compare/bee-frontier)** · **[Limitless Pendant Status & Alternatives](https://onemira.com/compare/limitless)**
- **[HiDock P1 & HiNotes AI](https://onemira.com/compare/hidock-p1)** · **[Mobvoi TicNote](https://onemira.com/compare/ticnote)** · **[SwitchBot AI MindClip](https://onemira.com/compare/switchbot-mindclip)** · **[Anker soundcore Work](https://onemira.com/compare/soundcore-work)**
- **[UMEVO Note Plus](https://onemira.com/compare/umevo)** · **[Philips VoiceTracer](https://onemira.com/compare/philips-voicetracer)** · **[Dicte.ai (FR RGPD Cloud)](https://onemira.com/compare/dicte-ai)** · **[Noota (FR Meeting AI)](https://onemira.com/compare/noota)**
- **[AI Voice Recorders Without Subscription](https://onemira.com/ai-voice-recorder-without-subscription)** · **[Voice Recorder for Note-Taking](https://onemira.com/voice-recorder-for-note-taking)**

### International No-Subscription Buyer Guides
- [United Kingdom (£0/mo Dictaphones)](https://onemira.com/ai-voice-recorder-without-subscription) · [Deutschland (KI-Diktiergerät ohne Abo)](https://onemira.com/de/ai-voice-recorder-without-subscription) · [France (Dictaphone IA sans abonnement)](https://onemira.com/fr/ai-voice-recorder-without-subscription) · [Italia (Registratore vocale AI senza abbonamento)](https://onemira.com/it/ai-voice-recorder-without-subscription) · [España (Grabadora de voz IA sin suscripción)](https://onemira.com/es/ai-voice-recorder-without-subscription)

*Plans and prices change; verify each maker's linked official page before ordering.*

- **[transcript-to-okf](https://github.com/onemira-space/transcript-to-okf)** (`v1.0.0`, [Docs](https://onemira-space.github.io/transcript-to-okf/)): Offline multi-vendor transcript migrator (`Otter.ai`, `Plaud`, `HiNotes`, `Notta`, `WebVTT`, `SRT`) to [Google OKF v0.2 Markdown & Obsidian](https://onemira.com/blogs/ai-voice-recorder-for-obsidian-and-local-markdown) (`brew install onemira-space/tap/transcript-to-okf`).
