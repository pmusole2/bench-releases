# Bench releases

Public update feed for the Bench macOS app. This repository holds only:

- `appcast.xml`: the Sparkle update feed. Each GitHub release also carries a copy as an asset, and the app reads
  `https://github.com/pmusole2/bench-releases/releases/latest/download/appcast.xml`.
- Release notes, as the body of each GitHub release.
- Signed update zips, as GitHub release assets. Each appcast entry carries the zip's EdDSA signature.

There is no source code and there are no secrets here. Releases are published by `desktop/Packaging/publish-update.sh`
in the Bench source repository.
