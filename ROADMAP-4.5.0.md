# SHAKTI 4.5.0 roadmap and delivery status

This is a work-in-progress branch. Checkmarks refer to the local 4.5.0 build and automated tests, not to a final public GitHub release.

## P0 — provenance and release integrity
- [x] Add a deterministic ZIP builder with normalized ordering, timestamps, permissions and exclusion rules.
- [x] Generate a SHA-256 sidecar and verify ZIP integrity.
- [ ] Commit the complete application source tree into this repository; the current GitHub default branch contains documentation only.
- [ ] Sign the archive with a maintainer-controlled minisign/GPG key and publish the public key. The private key must remain with the maintainer.
- [ ] Publish the ZIP, checksum and signature as a GitHub Release asset.
- [ ] Complete real Windows/macOS/Linux GUI, microphone and launcher testing.
- [ ] Obtain an independent security review.

## P1 — chat responsiveness and trust boundaries
- [x] Stream Ollama NDJSON responses to the UI, including visible thinking state and disconnect cancellation.
- [x] Render partial output using textContent, not HTML.
- [x] Validate model-proposed tool names and arguments against strict server-owned schemas; reject unknown tools, extra keys and malformed arguments.
- [x] Mark instruction-like model output as untrusted and suppress automatic speech when flagged.
- [ ] Add a broader fuzz/regression corpus and adversarial testing. Output screening is heuristic and is not a security boundary.

## P2 — voice
- [x] Add Space-key push-to-talk barge-in while the explicit voice-recognition master toggle is enabled.
- [ ] Add optional VAD continuous mode.
- [ ] Route a bounded follow-up command after a wake phrase.
- [ ] Add Hindi/Telugu neural TTS only after model licence and checksum verification.
- [ ] Add mode-aware Piper speed presets.

## P3 — local tools
- [x] Add bounded DOCX text extraction and optional PDF extraction, with import-size, page-count, archive-expansion and timeout limits.
- [ ] Add opt-in session summaries with purge controls.
- [ ] Add safe, user-initiated read-only web fetch with SSRF/redirect controls.
- [ ] Extend on-demand local vision only after verifying supported local models and resource behaviour.

## P4 — polish and verification
- [x] Shorten repeat-visit intro within the current browser tab session.
- [x] Add reduced-motion-aware thinking/streaming presentation.
- [x] Add a DOCX extraction smoke test to CI.
- [ ] Split the large server module into reviewable units.
- [ ] Expand rate-limit concurrency, path fuzzing and prompt-injection regression tests.
- [ ] Add a Hindi UI language toggle.

## Build facts
- The local 4.5.0 archive was generated twice and compared byte-for-byte in this build environment.
- Automated Node and Python checks pass; mock-Ollama streaming and strict tool-call rejection are covered.
- Real cross-platform runtime testing, independent review and maintainer signing remain outstanding.
- The GitHub repository currently lacks the application source tree. This branch is not a release-ready replacement for main.
