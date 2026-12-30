# GitHub Release Checklist — SHAKTI 4.5.0 (work in progress)

## Source and provenance
- [ ] Commit the complete application source tree and tag the exact source commit.
- [ ] Build the ZIP from a clean checkout using the deterministic release builder.
- [ ] Build twice in the documented environment and compare byte-for-byte.
- [ ] Verify ZIP integrity and compute SHA-256 independently.
- [ ] Sign with a maintainer-controlled minisign/GPG private key; never commit the private key.
- [ ] Publish the public key and communicate its fingerprint through a second trusted channel.
- [ ] Attach ZIP, checksum and detached signature to the matching GitHub Release.

## Tests and security
- [x] Run the local JavaScript syntax and security/unit test suites.
- [x] Run Python compile checks and bounded DOCX extraction tests.
- [x] Check deterministic packaging and ZIP integrity in this build environment.
- [ ] Test path fuzzing, concurrency, and a broader prompt-injection regression corpus.
- [ ] Obtain an independent security review and document its scope.

## Real platform checks (not yet complete)
- [ ] Windows clean install, start/stop/uninstall, browser UI, microphone and audio.
- [ ] macOS .command launchers, microphone/audio and Apple Silicon model profile.
- [ ] Linux .sh launchers, browser UI, microphone/audio and app allowlist.

Do not call SHAKTI a certified production release or claim a platform is supported until the relevant checks are completed. Automated tests are not a security certification.
