# Hello Stream for Mac: downloads and updates

This repository only publishes Hello Stream builds. It holds no source code.

- **Download the latest version:** https://github.com/oscorexcode/hellostream-releases/releases/latest/download/HelloStream.dmg
- **Update feed (Sparkle):** https://oscorexcode.github.io/hellostream-releases/appcast.xml
- **Release notes:** `notes/<version>-<build>.en.html` and `.es.html`

Every build is signed with Developer ID, notarized by Apple, and every update is signed with Hello Stream's EdDSA key.
Releases are published with `scripts/release/publish-update.sh` from the Hello Stream repository.
