# SHAKTI 4.5.0 build verification (work in progress)

Checks run against the local 4.5.0 source tree in this build environment:

- npm run check: passed.
- npm test: passed security smoke, hardware/unit tests, strict tool schema tests and mock-Ollama streaming test.
- Mock Ollama test verified streamed response events, rejection of a tool call with an unexpected command property, and suppression of automatic speech for instruction-like output.
- Python compile checks passed for voice, document extraction and installer scripts.
- DOCX extraction smoke test passed; unsafe internal paths and macro-enabled DOCX files are rejected.
- Shell syntax checks passed for release/signing/document/voice/launcher scripts.
- The deterministic ZIP builder generated the same 84-file archive on two consecutive runs in this environment.
- ZIP integrity passed; the archive excludes credentials, SSH private-key names, node_modules, .venv, __pycache__, model weights and user-data directories.

Not verified:
- Real Windows/macOS/Linux end-to-end GUI, launcher, microphone and audio behaviour.
- Live Ollama model inference; this run used a deterministic mock Ollama endpoint.
- Continuous VAD, streaming Piper TTS, wake-word follow-up commands, Indic neural TTS, session summaries or web research.
- External review or penetration test.
- Maintainer-controlled minisign/GPG signature.
- Binary GitHub Release asset publication.

This is a build verification report, not a security certification. Prompt-injection screening is heuristic. Keep the desktop server on 127.0.0.1.
