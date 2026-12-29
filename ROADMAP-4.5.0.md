# SHAKTI 4.5.0 roadmap

Status: planning branch. This document is a delivery plan, not a claim that the features below are implemented.

## Release gates

A 4.5.0 release must not be published until the application source is present in this repository, the changes are reviewed, automated tests pass from a clean checkout, and the release archive is built from the tagged source.

### P0 — provenance and release integrity
- [ ] Import the complete 4.4.5 application source tree into Git, preserving the existing files and history where possible.
- [ ] Add a deterministic release-packaging script. Normalize file ordering, timestamps, permissions and archive metadata; document any platform-specific limits to byte-for-byte reproducibility.
- [ ] Generate SHA-256 checksums from the produced artifact.
- [ ] Sign the archive with minisign or GPG; publish the verification key and verification instructions. Never commit a private signing key.
- [ ] Publish a versioned GitHub Release only after clean-checkout tests pass.
- [ ] Obtain an independent review and record its scope and findings.
- [ ] Test Windows, macOS and Linux launchers on real systems before marking them supported.

### P1 — chat responsiveness and trust boundaries
- [ ] Implement Ollama NDJSON streaming end-to-end, with cancellation, client disconnect handling, bounded response size and safe error handling.
- [ ] Add a visible thinking state and render partial assistant text safely as text, never as untrusted HTML.
- [ ] Ensure partial output is not spoken or acted on until the relevant validation boundary is reached.
- [ ] Treat model output as untrusted. Output screening is only a defence-in-depth signal, not a security boundary.
- [ ] Define tool calls as a strict server-owned schema. Validate tool name, arguments, target, risk tier and confirmation server-side. Invalid or ambiguous calls must fail closed.
- [ ] Do not let model-generated free text execute commands or bypass the existing confirmation system.

### P2 — voice
- [ ] Add push-to-talk interruption with explicit microphone status and immediate stop.
- [ ] Keep continuous VAD and wake-word listening off by default; require an explicit session opt-in and a visible kill switch.
- [ ] After a wake phrase, capture a bounded follow-up utterance and route it through the existing transcription path.
- [ ] Add Indic TTS only after verifying the exact model, licence, redistribution terms and checksum. Do not bundle unverified model files.
- [ ] Add mode-aware speech rate while respecting reduced-motion/accessibility preferences and user settings.

### P3 — useful local tools
- [ ] Add PDF/DOCX extraction using maintained parsers, with file-size, page-count, decompression and timeout limits.
- [ ] Treat extracted document text as untrusted data and keep it out of privileged tool instructions.
- [ ] Add opt-in local session summaries with clear retention, export and purge controls.
- [ ] Add user-initiated read-only URL fetch with HTTPS-only policy, private-network/loopback blocking, redirect revalidation, response-size/time limits and prompt-injection handling.
- [ ] Add image description only when a supported local vision model is installed; make resource use explicit and on-demand.

### P4 — quality and maintainability
- [ ] Add intro replay logic and subtle motion improvements with `prefers-reduced-motion` support.
- [ ] Split the server into focused modules without changing security behaviour.
- [ ] Add path-handler fuzz tests, rate-limit concurrency tests and a documented prompt-injection regression corpus.
- [ ] Add Hindi UI strings and a language selector; test fallback behaviour.
- [ ] Add CI for syntax, unit/security tests and packaging reproducibility.

## Non-negotiable security rules
- Bind the desktop server to loopback by default. Never add public proxy hosts/origins to the normal desktop allowlist.
- Keep Tier 3 actions behind explicit, exact-target confirmation. Model output cannot provide confirmation on the user's behalf.
- Do not add arbitrary shell execution.
- Do not read or transmit credentials, browser password stores, SSH keys or secret files.
- Keep imported web pages, messages, PDFs, images and model output as untrusted content.
- No silent account access, message sending, uploads, startup persistence or privilege elevation.
- Preserve user data and audit logs during stop, reset and uninstall operations.

## Acceptance criteria
A feature is complete only when its implementation, tests, documentation and failure behaviour are committed. A platform is supported only after its launcher and core workflow are tested on that platform. A release is verified only when its archive is reproducibly built from the tagged source, checksum-checked, signature-verified and tested from a clean checkout.

## Current repository limitation
At the time this roadmap was written, the GitHub repository contains project documentation and verification notes but not the 4.4.5 application source tree. The source archive must be imported before source-level 4.5 changes can be safely implemented and reviewed. This branch therefore records the release plan; it does not claim that the 4.5 features are implemented.
