# SHAKTI 4.4.5 verification report

Verified archive: `SHAKTI-4.4.5-Universal.zip`
Archive entries: 73
ZIP integrity: passed (no corrupt entries)
SHA-256: `e65572de82deae078f70648ab3fa81e30a8d93cd65f16d7c9b7b6688c2436eed`
Checksum sidecar: matched
Sensitive/commonly excluded path scan: no .env, SSH private key, node_modules, .venv or __pycache__ paths found.

Checks run against the extracted archive:
- `npm run check`: passed
- `npm test`: passed (security smoke tests and unit smoke tests)
- Python source compilation: passed
- Bash launcher syntax checks: passed

Not verified here:
- Real Windows GUI/microphone operation.
- macOS and Linux physical desktop behaviour.
- Live Gmail, WhatsApp, or other account integrations.
- GitHub Release asset publication.

This report is limited to the checks listed above; it is not a security certification.
