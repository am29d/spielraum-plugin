# Spielraum desktop plugin

Spielraum lets you model and furnish your home through chat and explore it in
an interactive 2D and 3D planner. This repository distributes the installable
desktop beta. You need a local Codex session in a supported desktop app and an
invited Spielraum account.

## Install

Run the installer for your platform from a checkout of this repository.

- macOS — `bash install-spielraum.sh`
- Windows — `powershell.exe -NoProfile -File .\install-spielraum.ps1`

The installers register the marketplace, install Spielraum and verify the
installed version. You can also use the Codex CLI directly.

```sh
codex plugin marketplace add https://github.com/am29d/spielraum-plugin.git --ref main
codex plugin add spielraum-chatgpt@am29d-plugins
```

Start a new local Codex chat, ask to open Spielraum and sign in with your
invited account. See the [plugin guide](plugins/spielraum-chatgpt/README.md)
for runtime requirements, account setup and where saved homes are stored.

## Switch from the previous repository

If you installed from `am29d/chatgpt-plugins`, remove that marketplace
registration once before running the installation above.

```sh
codex plugin marketplace remove am29d-plugins
```

The marketplace and plugin IDs are the same. Use the same Spielraum account
to open your existing home from its local data directory.

## Update

Run the platform installer again, or use the CLI.

```sh
codex plugin marketplace upgrade am29d-plugins
codex plugin add spielraum-chatgpt@am29d-plugins
```

Restart the desktop app and open a new chat to load the updated package.

## Releases

[GitHub releases](https://github.com/am29d/spielraum-plugin/releases) list each
version and its changes. The [plugin manifest](plugins/spielraum-chatgpt/plugin.json)
shows the version on `main`. The packaged files ship with
[SHA-256 checksums](plugins/spielraum-chatgpt/SHA256SUMS) and
[third-party notices](plugins/spielraum-chatgpt/THIRD_PARTY_NOTICES.md).
