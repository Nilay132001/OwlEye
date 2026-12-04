<p align="center"><img src="Resources/icon.png" width="160" alt="OwlEye icon"></p>

# OwlEye

A tiny macOS menu bar app that keeps your Mac running **with the lid closed** for as long as you choose, so AI coding agents (Claude Code, Codex, …) keep working while you sleep.

Click the eye, pick a time, confirm with **Touch ID** (or your password), close the lid.

## Built to be trusted

- **Lives only on your Mac.** No account, no network calls, no analytics, no updater. About 450 lines of Swift and shell you can read in ten minutes.
- **No passwordless sudo.** OwlEye never edits `/etc/sudoers` and installs no root helper or launch daemon. Every session asks again: Touch ID, or your password if Touch ID is not available or you cancel it.
- **Sleep always comes back.** The root part is a short shell loop (see [`Watchdog.swift`](Sources/OwlEye/Watchdog.swift)) that turns normal sleep back on when:
  - the timer ends
  - you press **Stop**
  - OwlEye quits, crashes or is force-quit
  - the charger is unplugged (on by default)
  - on battery, the charge drops below 20% (on by default; only applies when "Stop if unplugged" is off)
  - the watchdog gets a HUP, INT or TERM signal (a trap restores sleep). A SIGKILL cannot be trapped; in that case OwlEye restores sleep the next time it launches

  If sleep is still off when OwlEye launches, it asks to restore it.
- **Dark when closed.** When the lid closes, the watchdog runs `pmset displaysleepnow`, so the screen and keyboard light go off while the Mac keeps working.

When you open the lid in the morning you will see the lock screen (with the live wallpaper if you use one). That is normal: the display slept and the screen locked, but the Mac itself stayed awake. `/var/log/OwlEye.log` shows when the session started, when the lid closed and opened, and when sleep was restored.

## Use

1. Click the eye in the menu bar.
2. Pick **1h / 2h / 4h / 8h / Until I stop**, or set a custom time.
3. Confirm with Touch ID or your password.
4. The eye fills in and the menu bar shows the time left. Close the lid.

Keep the laptop on a hard, open surface. A closed MacBook doing real work gets warm.

## Turn on Touch ID for sudo (one time, optional)

OwlEye asks for permission through `sudo`. macOS ships with Touch ID for `sudo` switched off; without it you get a password dialog instead. To switch it on, using Apple's own template:

```sh
sed 's/^#auth/auth/' /etc/pam.d/sudo_local.template | sudo tee /etc/pam.d/sudo_local
```

This also lets you use your fingerprint for `sudo` in Terminal. It survives macOS updates. To undo it: `sudo rm /etc/pam.d/sudo_local`.

## How it works

```mermaid
flowchart LR
    A[Menu bar: pick a time] --> B[sudo -k: Touch ID]
    B -- cancelled or unavailable --> C[sudo -k -A: password dialog]
    B --> D[Root watchdog shell loop]
    C --> D
    D --> E[pmset -a disablesleep 1]
    D -- every 1s / 5s checks --> F{Stop condition?}
    F -- timer, Stop file, app gone, unplugged, low battery, signal --> G[pmset -a disablesleep 0]
```

`pmset -a disablesleep 1` is the only macOS setting that keeps a laptop awake with the lid shut (`caffeinate` cannot). When you start a session, OwlEye runs

```
sudo -k /bin/sh -c '<watchdog script>'
```

- `-k` ignores any cached sudo login, so every session asks again.
- The first try is plain `sudo`, which shows the Touch ID prompt.
- If you cancel Touch ID, or it is not available (lid closed, Touch ID for sudo not turned on), OwlEye asks again with `sudo -k -A`. `-A` uses [`askpass.sh`](Resources/askpass.sh) to show a password dialog. The password goes straight to `sudo` and is never stored. (`-A` also disables Touch ID, which is why it is only the fallback.)

The watchdog checks every second (power every 5 seconds) and runs `pmset -a disablesleep 0` the moment any stop condition is met. **Stop** needs no password: OwlEye drops a file in `~/Library/Application Support/OwlEye/` and the watchdog sees it.

The root watchdog never writes to or deletes anything in your home folder. It only checks whether the stop file exists, changes `pmset` settings, and appends to the root-owned `/var/log/OwlEye.log`. That way no program running as you can trick it into writing over a system file.

Check the state yourself at any time:

```sh
pmset -g | grep SleepDisabled   # "1" during a session, absent otherwise
```

## Requirements

- macOS 14 or later (`LSMinimumSystemVersion` in `Info.plist`, `.macOS(.v14)` in `Package.swift`)
- Swift 6 toolchain (`swift-tools-version:6.0`); the Xcode Command Line Tools are enough, full Xcode is not needed
- A Mac with Touch ID is optional; without it you get a password dialog

## Build and install

```sh
./build.sh            # builds build.noindex/OwlEye.app (hidden from Spotlight)
./build.sh --install  # also copies it to ~/Applications
```

Open the copy in `~/Applications`. Diagnostics go to `/var/log/OwlEye.log`.

The app is ad-hoc signed, so the first time you open it macOS may ask you to confirm in **System Settings → Privacy & Security → Open Anyway**.

## Uninstall

1. Stop any running session and quit OwlEye from its menu.
2. Delete `~/Applications/OwlEye.app`.
3. Optionally remove `~/Library/Application Support/OwlEye/` and the log: `sudo rm /var/log/OwlEye.log`.
4. If you turned on Touch ID for sudo only for OwlEye: `sudo rm /etc/pam.d/sudo_local`.

Check that sleep is back to normal with `pmset -g | grep SleepDisabled` (no output means normal).

## Development

The icon is drawn in code: `./tools/make-icon.sh` regenerates `Resources/AppIcon.icns`.

## License

MIT, see [LICENSE](LICENSE). Changes are listed in [CHANGELOG.md](CHANGELOG.md).
