# SHAKTI 4.5.0 — streaming, safer tool calls and document import (work in progress)

## Added
- Ollama NDJSON streaming to the dashboard with a visible thinking state and disconnect cancellation.
- Strict server-owned schemas for the fixed tool allowlist.
- Push-to-talk interruption while the voice-recognition master toggle is enabled.
- Bounded DOCX text extraction and optional PDF extraction for user-selected imports.
- Deterministic release ZIP creation, SHA-256 generation and a maintainer-operated minisign signing script.
- DOCX extraction smoke test and CI coverage.

## Improved
- Streamed chat content is rendered as plain text, not HTML.
- Unknown tool names, malformed JSON, unexpected fields and overlong arguments fail closed.
- Instruction-like model output is marked as untrusted; automatic speech is suppressed when flagged.
- Repeat-visit intro is shorter within the current browser session.
- Uninstaller checks the expected project version before deleting the project folder.
- CI checks new Python document tools.

## Not included / not yet verified
- No continuous VAD, incremental Piper streaming TTS, wake-word follow-up command, Indic neural TTS, session auto-summary or user-initiated safe web-fetch tool.
- No real Windows/macOS/Linux GUI and microphone test.
- No independent security review.
- No maintainer signature or GitHub binary Release asset.
- No claim of being unhackable or production-certified.

Output filtering is heuristic. The enforcement boundary remains server-side schema validation, explicit allowlists and user confirmations.
