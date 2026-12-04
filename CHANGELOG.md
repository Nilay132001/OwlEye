# Changelog

## 0.2.0

Current state of the app (version from `Info.plist`).

- Menu bar app (no Dock icon) with presets of 1h, 2h, 4h, 8h and "Until I stop", plus a custom time of up to 48h 55m in 5-minute steps.
- The menu bar shows the time left during a session.
- Every session asks for permission with `sudo -k`: Touch ID first, then a password dialog (`askpass.sh`) if Touch ID is cancelled or unavailable. Nothing is added to sudoers.
- A root watchdog shell loop runs `pmset -a disablesleep 1` and restores sleep when the timer ends, Stop is pressed, the app exits or crashes, the charger is unplugged, the battery drops below 20%, or the watchdog receives a signal.
- Stop needs no password: the app creates a stop file the watchdog checks every second.
- When the lid closes, the watchdog turns the display off with `pmset displaysleepnow`.
- On launch, if sleep was left disabled, the app asks for permission and restores it.
- Watchdog events are logged to `/var/log/OwlEye.log`; the root watchdog never writes in the home folder.
