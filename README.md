# Spielraum desktop plugin

Spielraum lets you model and furnish your home through chat and explore it in
an interactive 2D and 3D planner. This repository distributes the installable
desktop beta. You need a local Codex session in a supported desktop app and an
invited Spielraum account.

## Quick install on macOS or Windows

Paste this into a **local Codex chat** in your desktop app:

```text
Install or update Spielraum on this computer. Use your local shell to get the
installer from https://github.com/am29d/spielraum-plugin (main) in a temporary
folder. If the am29d-plugins marketplace is registered from am29d/chatgpt-plugins,
remove that old registration first.

On macOS, run install-spielraum.sh with Bash. On Windows, run install-spielraum.ps1
with Windows PowerShell. Let the installer register the marketplace and install
the plugin. Tell me which version it confirms is installed and enabled, or what
failed.
```

After Codex confirms installation, start a new local chat and ask **“Open
Spielraum.”** Choose **Sign in** and continue in your browser with your invited
account. If you used Spielraum before, sign in with the same account to open
your saved home on this computer.

To update later, paste the same prompt again, then restart the desktop app and
open a new chat. See the [plugin guide](plugins/spielraum-chatgpt/README.md) for
runtime requirements and saved home locations.

## Releases

[GitHub releases](https://github.com/am29d/spielraum-plugin/releases) list each
version and its changes. The [plugin manifest](plugins/spielraum-chatgpt/plugin.json)
shows the version on `main`. The packaged files ship with
[SHA-256 checksums](plugins/spielraum-chatgpt/SHA256SUMS) and
[third-party notices](plugins/spielraum-chatgpt/THIRD_PARTY_NOTICES.md).
