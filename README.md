# cbdaemon

Bidirectional clipboard sharing between a Whonix 18 Workstation guest and a
host machine (macOS, Windows, or Linux) running the VM.

Clipboard sharing is broken in Whonix 18 because the standard guest-tools
mechanism (`spice-vdagent`) only syncs via X11 and cannot reach the wlroots
Wayland compositor. `cbdaemon` works around this by relaying clipboard text
through a plain relay file inside a shared folder that both machines can see.

> **Platform status:** Tested on macOS host (UTM) and Windows host
> (VirtualBox) with Whonix 18 guest. Linux host support is implemented but
> not yet verified end-to-end.

---

## How it works

- A shared folder visible to both machines acts as the relay channel.
- The **clipboard file** carries the clipboard text.
- A hidden **trigger file** (`.cb-daemon-trigger`) next to it holds a SHA-256
  hash of the last written content. When the hash changes, the other side reads
  and applies the new text.
- The same script runs on both machines and syncs in both directions.
- Changes are detected using OS file-system events (inotify on Linux, kqueue on
  macOS), so sync is near-instant rather than polling-based.

---

## Requirements

| Platform | Tool |
|---|---|
| Whonix 18 guest (Wayland) | `wl-clipboard` (`wl-copy` / `wl-paste`) |
| Whonix 18 guest (X11 fallback) | `xclip` |
| macOS host | `pbcopy` / `pbpaste` (built-in) |
| Windows host | `powershell` (built-in), Python 3.11+ from [python.org](https://www.python.org/downloads/) |

Python 3.11 or later is required on all platforms (for `tomllib`). On macOS
and Linux it is typically pre-installed. On Windows it must be installed
manually — use the **python.org installer** and check **"Add Python to PATH"**
during setup. The Microsoft Store version works but is not recommended.

---

## Quick start

### macOS host

```sh
# First run — cbdaemon will prompt for the shared folder path
./cbdaemon

# Or supply it directly with --set (skips the prompt)
./cbdaemon --set ~/Shared
```

### Whonix guest

See the [shared folder permissions](#shared-folder-permissions-utmwhonix) section
below before running on the guest.

```sh
# Copy the script to local storage (required — see below)
cp /mnt/shared/cbdaemon ~/.local/bin/cbdaemon
chmod +x ~/.local/bin/cbdaemon

# First run — cbdaemon will prompt for the shared folder path
cbdaemon

# Or supply it directly with --set (skips the prompt)
cbdaemon --set /mnt/shared
```

### Windows host

**First-time setup — Python**

Python is not pre-installed on Windows. Install it from [python.org](https://www.python.org/downloads/) (3.11 or later):

1. Download the installer from python.org (not the Microsoft Store version).
2. Run it and check **"Add Python to PATH"** before clicking Install.
3. Verify: open a new PowerShell window and run `python --version`.

**First-time setup — UI mode only**

The `--ui` ncurses panel requires an extra package on Windows:

```cmd
pip install windows-curses
```

Skip this if you only use headless mode.

**Running cbdaemon**

```cmd
python cbdaemon

rem Or supply it directly with --set (skips the prompt)
python cbdaemon --set V:\
```

Use `python`, not `python3` — Python on Windows installs as `python` by default.

Both machines must point at the **same folder**. The paths differ per machine
(e.g. `~/Shared` on macOS, `/mnt/shared` on the guest, `V:\` on Windows) but
must refer to the same physical shared folder. cbdaemon creates its relay files
inside automatically — you never need to create or name any files.

---

## Configuration

Config is stored in `~/.config/cbdaemon/config.toml` and is created
automatically on first run. You can edit it directly with any text editor.

```toml
# Path to the shared folder. cbdaemon creates its relay files inside it
# automatically — you never need to create or name any files yourself.
# The path will differ per machine (e.g. /mnt/shared on the guest,
# V:\ on a Windows host) but must point at the same physical folder.
clipboard_dir = "/mnt/shared"

# Show the active config and wait for Enter before starting.
# Set to false for systemd units, LXQt autostart, or any unattended launch.
confirm_on_start = true

# Clipboard content larger than this is skipped and a warning is logged
# (neither sent nor received). Protects against runaway writes to the shared folder.
max_clipboard_mb = 5
```

On first run cbdaemon prompts for the shared folder path and writes the config
automatically. Use `cbdaemon --set <folder>` to change it later. If upgrading
from an older version, cbdaemon migrates your old config automatically.


---

## Shared folder permissions (UTM/Whonix)

VM shared folders can map file ownership and permissions in unexpected ways
between host and guest. Rather than fighting that, the simplest rule is:

**Never run `cbdaemon` directly from the shared folder. Always copy it to local
storage first.**

```sh
cp /mnt/shared/cbdaemon ~/.local/bin/cbdaemon && chmod +x ~/.local/bin/cbdaemon
```

Run this command every time you update the script. `~/.local/bin` is on the
default `PATH` in Whonix, so afterwards `cbdaemon` works from any directory.

The clipboard relay file and trigger file remain in the shared folder — that is
intentional, it is how the two machines communicate. cbdaemon handles those
files itself and is written to tolerate the ownership constraints of a shared
folder mount.

### Checklist for a working shared folder setup

- [ ] UTM shared folder configured and mounted on the guest (e.g. `/mnt/shared`)
      before starting cbdaemon.
- [ ] `cbdaemon` script copied to `~/.local/bin/cbdaemon` on the guest and made
      executable (`chmod +x`).
- [ ] Both sides configured with the shared folder path — either via the
      interactive prompt on first run, or `cbdaemon --set <folder>`.
- [ ] Shared folder is on encrypted or RAM-backed storage (see Security notes).

---

## Usage

```
cbdaemon [--set DIR] [--ui] [--start-paused] [--verbose] [--version]

  --set DIR        Save DIR as the shared folder path in config and start
  --ui             Show an interactive ncurses status/pause panel
  --start-paused   Start with clipboard sync paused
  --verbose, -v    Enable informational log output
  --version        Print version and exit
```

### Headless mode (default)

```sh
cbdaemon
```

Runs silently. Ctrl-C stops the daemon and wipes the clipboard file.

### UI mode

```sh
cbdaemon --ui
```

Shows a live status panel with bytes synced, last sync direction, and error
messages. Keys: `p` pause · `r` resume · `space` toggle · `q` quit.

While **paused**, neither direction syncs. On **resume**, the daemon adopts the
current clipboard as a new baseline without sending it — so anything copied
while paused is never leaked to the other machine.

---

## Security notes

- Clipboard text is written to the shared file in **plaintext**. Use an
  encrypted or RAM-backed shared folder.
- The clipboard file is overwritten with null bytes on clean exit (best-effort;
  most effective on RAM-backed storage).
- Content larger than `max_clipboard_mb` (default 5 MB) is skipped and a
  warning is logged.
- Binary clipboard content (images, etc.) is detected and skipped; only UTF-8
  text is relayed.
- The `--start-paused` flag is recommended on the host side to prevent
  accidental clipboard leakage at startup.

---

## License

GPL v2 or later. Original author: tylereaston, for the Whonix community.
