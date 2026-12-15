# Spielraum desktop plugin

Model and furnish a home through chat, then explore it in an interactive 2D/3D
planner. Each signed-in account can save multiple homes on this computer.

## Requirements and setup

- A desktop host supporting local MCP plugins and MCP App UI. The text entrypoint finds Node.js 24+ with `node:sqlite`, preferring the host-provided runtime, then known Codex runtime locations, then PATH. Bun is not required to run the plugin.
- A Spielraum account and an internet connection to sign in and renew access.
- Secure credential storage: macOS Keychain or Windows DPAPI tied to the current Windows user. Windows uses the system-provided Windows PowerShell; no separate helper installation is required. There is no plaintext fallback.

Follow the [marketplace installation instructions](../../README.md), install
`spielraum-chatgpt@am29d-plugins`, and start a new chat. Ask:

> Open Spielraum and help me create my home.

The first launch asks you to sign in. Choose **Sign in**, then **Continue in browser**
and approve the code shown in Spielraum. Use your existing account to reopen your saved homes.
A new signed-in account opens an empty workspace.
No example home or developer data is included. You do not need a source checkout, `node_modules`, an OpenAI API key or
a separately running preview server. ChatGPT provides the model; the plugin runs
planner tools locally. The source code is private; the bundled JavaScript remains
inspectable.

## Walk through your home

In 3D, choose **Walk** and pick a room. Drag to look around. Move with WASD,
the arrow keys or the on-screen controls. Press **Escape** or choose **Exit walk**
to restore your previous view. Walking leaves your layout and undo history intact.

## Saved homes and updates

Homes, their undo histories, and account preferences are stored in
`~/.local/share/spielraum/profiles/<account-hash>/workspace.sqlite`, outside the plugin installation.
Updates replace the plugin files while preserving that directory. Multiple chats
and local plugin processes share the selected home for the signed-in account.

Open the Floor menu and go back to **Saved homes** to switch homes or choose **Create new home**. In the Planner’s **Search**, use **Export layout** to share an unfurnished `.spielraum.json` floor plan or **Import layout** to preview and save one as a separate home. The file contains floor geometry and finishes. A verified pre-upgrade SQLite backup sits alongside an existing database when its saved-home collection is first initialized.

**Sign out** clears the local session and preserves homes; credential deletion is
best effort if the OS credential store fails. Account switching
opens a separate profile. This does not encrypt homes or protect them from the
local OS user.

The old anonymous `~/.local/share/spielraum/workspace.sqlite` remains untouched
and is never assigned to the first login. Importing it needs explicit ownership
selection. `auth.sqlite` holds only device-session coordination; identity and
refresh tokens are stored in the OS credential store.

Quit the desktop host and any Spielraum preview processes before copying the data
directory for a manual backup. Preserve the whole directory, including any SQLite
WAL files. Keep a backup before upgrading; older versions may not be able to open
a database migrated by a newer version. Undo history is not a backup.

## Current limitations

- Clerk currently targets the Spielraum **development** instance. Revalidation
  happens after at most ten minutes of active use or sooner at token expiry.
  Edits do not contact Clerk each time. Outages block access once revalidation is
  due and preserve saved homes. Live revocation timing still needs verification.
- Someone controlling the local executable can modify it to bypass the gate.
  The older `0.7.0-beta.1` release has no login gate.
- Cloud backup, cross-device sync and a hosted ChatGPT web app are not included.
- Outside Walk, R rotates selected editable furniture 45° clockwise, D duplicates it and X removes it. Other embedded keyboard defaults remain disabled; use Search, Undo/Redo and other visible controls. Custom shortcut compatibility still needs real-host validation.
- The desktop app normally supplies Node automatically. If startup reports no runtime, update the desktop app and retry; diagnostics can use `CODEX_MCP_NODE_PATH` to select an existing Node.js 24+ runtime explicitly. Do not paste credentials into chat.
- OS/host coverage is limited to the verification documented for each release;
  the package being JavaScript is not proof of Windows/Linux host compatibility.

`SHA256SUMS` records this package's files. On macOS, run `shasum -a 256 -c
SHA256SUMS` from this directory to check them. Third-party licenses are in
[`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
