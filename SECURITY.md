# Security Policy

## Supported release

The current project version in this source tree is SHAKTI 4.4.5. Check the tagged GitHub release for later security fixes.

## Reporting a vulnerability

Do not publish exploitable details, credentials, private screenshots, personal data or proof-of-concept malware in a public issue. Contact the repository maintainer privately using the contact method listed on the repository profile. Until a private contact is configured, do not include secrets in issue reports.

## Security design

- Node server binds to `127.0.0.1` only. Normal startup passes through `start_server.js`, which removes unrelated parent environment variables before loading the server; spawned browser/app/voice workers receive only an allowlisted environment.
- Local API routes require a random per-process 256-bit session token held in memory and sent by the same-origin dashboard.
- Host and Origin checks, Fetch Metadata checks, request-size caps, per-route rate limits and browser security headers are enabled.
- Static serving is restricted to `index.html` and approved visual assets; inline JavaScript is authorised by SHA-256 CSP hashes rather than a general `unsafe-inline` script policy; server source, Python scripts, local data, virtual environments and model folders are not web-served.
- An optional safety lock stops microphone workers and pauses state-changing routes. Prefilled Gmail/WhatsApp draft handoffs require the exact Tier 3 phrase `CONFIRM EXECUTION`; this only opens a draft and never presses Send.
- Agent tool calls are restricted to a fixed allowlist. No arbitrary shell, eval, script, whole-drive file or account-send tools are exposed.
- Deletion requires a typed `CONFIRM EXECUTION` phrase.

## Limitations

SHAKTI is a personal project, not a certified security product. Loopback binding and a session token do not protect against malware already running as the same Windows user, a compromised browser extension, a local administrator, or a malicious dependency/update. The open-source source can be inspected and reverse-engineered by design. Never call the project unhackable. Review dependencies and changes before running them.

## 4.4.5 implementation notes

- Service binds to `127.0.0.1`; API session tokens are random per process and not persisted.
- Origins and hosts are checked, JSON/audio body sizes are capped, and static delivery is restricted to UI assets.
- The app/site adapter uses fixed executable/app and exact HTTPS host allowlists. Do not add arbitrary command strings or accept redirect URLs without validating their final destination.
- The System Observatory only reads basic OS counters, interface names/families and local Ollama model names. It intentionally omits raw IP addresses, packet payloads, packet capture, privileged probes and remote telemetry.
- Model downloads are optional and require a typed confirmation. Verify upstream model licences, tags and checksums before redistributing weights.
- Voice models are not bundled; their installers require explicit Tier 3 confirmation and verify the selected Piper model checksum.
- Prompt-injection detection is heuristic and cannot identify every malicious instruction. Treat all imported or retrieved content as untrusted regardless of whether a scanner flags it.
- No application can promise absolute hack-proofing or resistance to reverse engineering. Keep the OS updated, use standard OS account protections, and review changes before running scripts.