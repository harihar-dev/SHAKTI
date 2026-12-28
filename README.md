# SHAKTI 4.4.5 — Universal Local AI Assistant

SHAKTI is a local-first desktop assistant with a Maa Parvati-inspired lotus interface, Ollama chat, optional offline voice, offline document retrieval, and a passive local System Observatory. Windows, macOS and Linux launchers are included. It is designed around explicit permissions rather than unrestricted computer control.

> **Security truth:** no application is unhackable or impossible to reverse-engineer. SHAKTI uses loopback binding, per-run session authentication, origin checks, static-file allowlists, input limits, a narrow tool allowlist and confirmation gates. Read [SECURITY.md](SECURITY.md), [SECURITY-POLICY.md](SECURITY-POLICY.md) and [PRIVACY.md](PRIVACY.md) before use.

## Quick start

1. Install Node.js 20+ and [Ollama](https://ollama.com/download).
2. Extract the release ZIP.
3. Windows: run `QUICK-SETUP.bat`, review the model plan and type `CONFIRM EXECUTION` to approve downloads.
4. Run `START-SHAKTI.bat`, then enter `START SHAKTI` when prompted.
5. Open http://127.0.0.1:3000.

macOS/Linux launchers are also included. See `FIRST-START-GUIDE.txt` for platform-specific steps.

## Features

- Cosmic purple/gold interface, Maa Parvati artwork and lotus intro.
- Local Ollama chat with study, coding, research and productivity modes.
- Conservative hardware-aware model recommendations; optional on-demand vision.
- Passive System Observatory with local host/process/model/network-adapter topology, resource history and read-only relationship queries. No packet capture or full network IDS.
- Offline Notes RAG for user-imported TXT, MD, CSV and JSON files, using local embeddings when available.
- Optional Faster-Whisper transcription and Piper neural speech; browser speech fallback.
- Optional wake phrase listener, off by default, with microphone indicator and kill switch.
- Approved app/site shortcuts, draft-first communications, user-selected screen sharing, notes, reminders, Pomodoro, study tools and games.

## Security and privacy

- Tier 1 read-only actions; Tier 2 confirmed ordinary actions; Tier 3 actions require a preview and exact `CONFIRM EXECUTION`.
- No arbitrary shell execution, silent message sending, inbox scraping or automatic uploads.
- File access is restricted to approved user folders; sensitive paths are blocked.
- Imported content and webpages are untrusted data. Prompt-injection detection is heuristic, not perfect.
- Local service binds to `127.0.0.1`, uses a random per-run session token, validates origin/host, rate-limits requests and limits payload size.
- Safe lockout pauses state-changing routes and stops voice workers without deleting user files.

## Development

Requires Node.js 20+. Run `npm run check` and `npm test`. Optional Python voice checks are listed in the project documentation. Cross-platform scripts are included, but physical macOS/Linux GUI and voice testing has not been performed in the build environment.

## Release contents

The complete 4.4.5 source package and platform launchers are distributed in the release ZIP. Do not commit downloaded model weights, virtual environments, node_modules, logs, session tokens, private documents or credentials. See `GITHUB-RELEASE-CHECKLIST.md` and `THIRD-PARTY-NOTICES.txt`.

SHAKTI is local-first and privacy-minded, not a claim of perfect security or unlimited intelligence.
