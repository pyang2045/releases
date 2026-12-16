# Releases

Installers for my apps are published here as GitHub Releases. This repository holds no source code.

- **Downloads:** see [Releases](../../releases). Each installer has a `.sha256` file next to it.
- **Channels:** normal releases are the stable channel (`prod`). Releases marked *Pre-release* are the development channel (`dev`) and may be unstable.
- **Auto-update:** apps check a small update service that only returns update info signed with an Ed25519 key. The app checks that signature, the download's size and SHA-256, and that the file comes from this repository before it installs anything.
