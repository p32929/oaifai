# Changelog

All notable changes to oaifai, newest first, by release.

## [0.2.0] - 2026-08-28

### Added
- Disconnect from the current network: press `d` anywhere outside a text box, or Enter on the connected network. It happens straight away, with no confirmation.
- `--disconnect` command-line option (works with `--dry-run`).
- `--version` shows which build you have installed.
- Each release now comes with a ready-to-run Linux binary, so the installer always gets the latest version.

### Changed
- The connected network can now be selected in the list.

## [0.1.0] - 2026-06-06

### Added
- First release: a full-screen terminal app to scan for WiFi and connect on netplan systems with no NetworkManager.
- Pick a network, type the password, and oaifai writes the netplan config, applies it and checks you are online.
- If the new network fails, the previous one is restored.
- The connected network is shown in green with its IP address.
- `--list`, `--connect`, `--dry-run` and `--snapshot` command-line modes.
- One-line `curl | sh` installer, and the app asks for your `sudo` password by itself.
- MIT license.
