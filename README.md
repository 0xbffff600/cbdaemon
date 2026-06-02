# cbdaemon

Bidirectional clipboard sharing between a macOS host and a Whonix 18 Workstation
guest (LXQt / Wayland) running under UTM.

Clipboard sharing is broken in Whonix 18 because the standard guest-tools
mechanism (`spice-vdagent`) only syncs via X11 and cannot reach the wlroots
Wayland compositor. `cbdaemon` works around this by relaying clipboard text
through a plain file inside a shared folder that both machines can see.

> **Platform status:** Tested on macOS host with UTM only. Testing on Windows
> and Linux hosts with VirtualBox is in progress. Shared folder paths,
> permissions, and mount behaviour will differ — proceed with caution on
> untested configurations.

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

Python 3.11 or later is required (for `tomllib`).

---

## Quick start

### macOS host

```sh
# First run — cbdaemon will prompt for the shared clipboard file path
./cbdaemon

# Or supply it directly with --set (skips the prompt)
# Use the path as the shared folder appears on macOS (set in UTM sharing settings)
./cbdaemon --set ~/Shared/clipboard.txt
```

### Whonix guest

See the [shared folder permissions](#shared-folder-permissions-utmwhonix) section
below before running on the guest.

```sh
# Copy the script to local storage (required — see below)
cp /mnt/shared/cbdaemon ~/.local/bin/cbdaemon
chmod +x ~/.local/bin/cbdaemon

# First run — cbdaemon will prompt for the shared clipboard file path
cbdaemon

# Or supply it directly with --set (skips the prompt)
cbdaemon --set /mnt/shared/clipboard.txt
```

Both machines must point at the **same file**. The paths will differ — on macOS
the shared folder appears wherever UTM maps it (e.g. `~/Shared/`), and on
the guest it is mounted at `/mnt/shared/` — but they must refer to the same
physical location.

---

## Configuration

Config is stored in `~/.config/cbdaemon/config.toml` and is created
automatically on first run. You can edit it directly with any text editor.

```toml
# Path to the shared relay file. Must be the same file as seen from each
# machine (the paths may differ; the file must be the same).
clipboard_file = "/mnt/shared/clipboard.txt"

# Show the active clipboard path and wait for Enter before starting.
# Set to false for systemd units, LXQt autostart, or any unattended launch.
confirm_on_start = true

# Clipboard content larger than this is skipped and a warning is logged
# (neither sent nor received). Protects against runaway writes to the shared file.
max_clipboard_mb = 5
```

On first run cbdaemon prompts for `clipboard_file` and writes the file
automatically. Use `cbdaemon --set <path>` to change it later without
editing the file by hand. If upgrading from an older version that used
`config.txt`, cbdaemon will migrate the path to `config.toml` automatically.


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
- [ ] Both sides configured with the shared clipboard file path — either via the
      interactive prompt on first run, or `cbdaemon --set <path>`.
- [ ] Shared folder is on encrypted or RAM-backed storage (see Security notes).

---

## Usage

```
cbdaemon [--set FILE] [--ui] [--start-paused] [--verbose] [--version]

  --set FILE       Save FILE as the shared clipboard path and start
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
