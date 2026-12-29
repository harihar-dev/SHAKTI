# SHAKTI 4.5.0 — preparation branch

SHAKTI is a local-first desktop assistant with a Maa Parvati-inspired interface and an Ollama-based local AI backend.

**This branch is a 4.5.0 work in progress, not a final release.** It records the current roadmap, changelog, build-verification status and signing instructions. The default main branch has not been replaced.

The local 4.5.0 build includes:
- Ollama NDJSON streaming and a browser thinking state.
- Strict server-side tool schemas and fail-closed validation.
- Heuristic output-risk screening that suppresses automatic speech when flagged.
- Push-to-talk interruption when the voice feature is explicitly enabled.
- Bounded DOCX extraction and optional bounded PDF text extraction.
- Deterministic release packaging, SHA-256 checksum generation and an optional maintainer-operated minisign script.

See ROADMAP-4.5.0.md, IMPLEMENTATION-STATUS-4.5.0.md, CHANGELOG-4.5.0.md, VERIFICATION-4.5.0.md, RELEASE-SIGNING.md and GITHUB-RELEASE-CHECKLIST.md.

## Important repository limitation
The application source tree has not yet been committed to this repository. The 4.5.0 source archive was built locally from the verified 4.4.5 source package, but this GitHub branch currently contains documentation only. Do not treat this branch as a complete source-code upgrade or installable GitHub release.

The available GitHub connection in this workflow can create text files but does not provide a binary GitHub Release asset upload operation. The release archive must be attached through GitHub's Releases page by the repository maintainer.

## Safety and verification
Automated tests do not prove software is safe on every system. Real Windows/macOS/Linux testing and an independent security review remain outstanding. Prompt-injection filtering is heuristic, not a security boundary. Keep the desktop server loopback-only and never include private keys, credentials or local user data in a release.
