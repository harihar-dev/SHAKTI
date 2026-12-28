# SHAKTI 4.4.5 — 2026-12-29

## Added
- Conservative hardware-aware Ollama profile with total/free RAM, GPU hints, model recommendations and keep-alive settings.
- Cross-platform Windows, macOS and Linux setup/start/stop/uninstall launchers and a narrow OS adapter.
- Passive local System Observatory: resource graph, adapter/model nodes, sampled history, alerts and text query. Inspired by Skydive's topology/event concepts; no packet capture or elevated probes.
- Local embeddings-backed document retrieval with keyword fallback.
- Optional portable Faster-Whisper and Piper Amy (`en_US-amy-medium`) setup with a pinned model checksum, browser TTS fallback and model-card/licence notes.
- GitHub CI, contributor guidance, security documentation and release checklist.
- Maa Parvati asset converted to WebP (300,834 bytes) for a smaller release.

## Security and reliability
- Ollama model pulls are argument-safe and require a typed confirmation.
- Exact HTTPS host validation; no string-prefix URL trust.
- Atomic local JSON writes create nested data folders as needed.
- Local service remains loopback-only with per-session token and request/Origin checks.
- No arbitrary shell execution, no silent account sends/uploads, no UAC/sudo bypass, no destructive self-protection.

## Known limitations
- GPU discovery is best-effort and driver-dependent; Ollama chooses the actual inference backend.
- Windows/Linux master volume and native screenshot capture are not implemented here; use native OS controls or browser screen sharing.
- Network Observatory is passive inventory only, not packet/flow inspection or a full network security monitor.
- macOS/Linux physical GUI and microphone tests must still be completed on those operating systems.
- The release archive was prepared separately; the GitHub repository publication and release-asset upload are separate steps.