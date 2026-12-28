# GitHub Release Checklist — SHAKTI 4.4.5

- [x] ZIP integrity check completed.
- [x] SHA-256 checksum matched the ZIP.
- [ ] Run `npm run check` and `npm test` in a clean environment.
- [ ] Run Python syntax and safety checks in a clean environment.
- [x] Verify ZIP contains source/docs/scripts only; no .venv, models, node_modules, personal files or credentials were found in the archive listing.
- [ ] Verify model names, tags, checksums and upstream licences on release day.
- [ ] Test Windows launchers on Windows.
- [ ] Test macOS .command launchers and Apple Silicon model selection on a real Mac.
- [ ] Test Linux .sh launchers and app allowlist on a real Linux desktop.
- [ ] Verify setup asks before pulling large models and optional voice packages.
- [ ] Verify localhost-only binding, session token, Origin checks and static-file restrictions.
- [ ] Test Tier 2 confirmation and Tier 3 `CONFIRM EXECUTION`.
- [ ] Verify prompt-injection protections and documented limitations.
- [x] Publish README, security policy, changelog, notices and this checklist to the GitHub repository.
- [ ] Create a Git tag and GitHub Release; attach ZIP and SHA-256 file.
- [ ] Do not state macOS/Linux testing as passed until tested on those systems.

The archive is verified for ZIP integrity and checksum only. Full runtime and cross-platform testing is not claimed.