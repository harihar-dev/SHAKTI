# SHAKTI release signing

SHA-256 detects accidental corruption but does not authenticate the publisher. A detached signature can provide publisher authentication when users already trust the public-key fingerprint.

## Maintainer key setup
1. Install minisign from its official distribution.
2. Generate a key pair on a trusted system:
   minisign -G -s shakti-release.key -p shakti-release.pub
3. Keep the private key offline or in a protected secret store. Never commit it or put it in the release archive.
4. Publish the public key and communicate its fingerprint through a second trusted channel.

## Sign
MINISIGN_SECRET_KEY=/secure/path/shakti-release.key scripts/sign-release.sh SHAKTI-4.5.0-Universal.zip

This creates SHAKTI-4.5.0-Universal.zip.minisig. Upload the ZIP, checksum and signature to the matching GitHub Release.

## Verify
sha256sum -c SHAKTI-4.5.0-Universal.zip.sha256

minisign -Vm SHAKTI-4.5.0-Universal.zip -p shakti-release.pub

Do not trust a key solely because it is hosted beside the file it signs. The private key is maintainer-controlled and is never generated or stored by the SHAKTI build script.
