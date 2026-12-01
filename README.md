# pianobar

[![GitHub Release](https://img.shields.io/github/release/mr-light-show/remote-pianobar.svg)](https://github.com/mr-light-show/remote-pianobar/releases)
[![Build](https://github.com/mr-light-show/remote-pianobar/actions/workflows/build.yml/badge.svg)](https://github.com/mr-light-show/remote-pianobar/actions/workflows/build.yml)
[![Test](https://github.com/mr-light-show/remote-pianobar/actions/workflows/test.yml/badge.svg)](https://github.com/mr-light-show/remote-pianobar/actions/workflows/test.yml)
[![codecov](https://codecov.io/gh/mr-light-show/remote-pianobar/branch/master/graph/badge.svg)](https://codecov.io/gh/mr-light-show/remote-pianobar)

pianobar is a free/open-source, console-based client for the personalized
online radio [Pandora](http://www.pandora.com).

> **Remote Pianobar** — a fork of the original pianobar with remote control capabilities.
> It adds a remote API and a built-in [web UI](#web-ui).
> Original repository: https://github.com/PromyLOPh/pianobar

[![pianobar screenshot](images/pianobar-screenshot.png)](images/pianobar-screenshot.png)

## Features

- play and manage (create, add more music, delete, rename, …) stations
- rate songs and explain why they have been selected
- upcoming songs/song history
- customize keybindings and text output (see [configuration example](https://github.com/PromyLOPh/pianobar/blob/master/contrib/config-example))
- remote control and eventcmd interface (send tracks to [last.fm](https://www.last.fm), for example)
- Remote API for building custom UIs (web, mobile, desktop)
- included modern web UI built with Lit components
- real-time playback state, song metadata and song actions over the remote API
- proxy support for listeners outside the USA

## Install

Pre-built packages are available on the [Releases](https://github.com/mr-light-show/remote-pianobar/releases) page. If you have the
original pianobar installed, remove it first to avoid conflicts.

**Linux (Debian/Ubuntu .deb)**

1. Remove existing pianobar if installed:

   ```bash
   sudo apt remove pianobar
   # or, if you installed a .deb named pianobar:
   # sudo dpkg --remove pianobar
   ```

2. Open https://github.com/mr-light-show/remote-pianobar/releases and
   download the .deb that matches your system:

   - Ubuntu 24.04 (Noble), amd64: `remote-pianobar_noble_amd64.deb`
   - Debian Bookworm or similar, arm64: `remote-pianobar_bookworm_arm64.deb`
   - Debian Trixie or similar, arm64: `remote-pianobar_trixie_arm64.deb`

3. Install (substitute your file name):

   ```bash
   sudo dpkg -i remote-pianobar_noble_amd64.deb
   # If you see dependency errors:
   sudo apt install -f
   ```

**macOS (.dmg)**

1. Remove existing pianobar if installed via Homebrew:

   ```bash
   brew uninstall pianobar
   ```

2. Open https://github.com/mr-light-show/remote-pianobar/releases and
   download `remote-pianobar_macos12.dmg`. The binary targets macOS 12 or
   later (Apple Silicon) and links Homebrew libraries, so `brew install` them
   first (see the macOS list in [DEVELOPMENT.md](DEVELOPMENT.md#macos)).

3. Open the DMG, then run the included `install.sh` (with sudo) or copy
   the app to your desired location (see INSTALL.txt in the DMG).

## Web UI

A modern, lightweight web interface is included:

- Built with Lit web components (5KB framework)
- Material Design styling with dark mode
- Real-time updates via remote API
- Mobile-responsive design
- Album art display
- Volume control and playback controls
- Station management

Example of the web UI in **web mode** (album art, track info, progress, volume, playback controls, station selector):

[![Web mode UI example](images/web-mode-example.png)](images/web-mode-example.png)

See `webui/README.md` for development and build instructions.

## Configuration

Add these settings to your `~/.config/pianobar/config`:

```ini
ui_mode = both
websocket_port = 8080
webui_path = ./dist/webui
```

UI mode options:

- `cli`: Command-line interface only, no remote API
- `web`: Web-only (daemonizes, runs in background)
- `both`: Both CLI and remote API (default, runs in foreground)

When using `web` mode, pianobar runs as a daemon and you should specify:

```ini
ui_mode = web
websocket_port = 8080
webui_path = ./dist/webui
pid_file = /tmp/pianobar.pid
log_file = /tmp/pianobar.log
```

Then start pianobar and it will run in the background. Open `http://localhost:8080` in your browser.

## Log file rotation

When using `log_file` in daemon mode, the log grows indefinitely. On Linux you
can use logrotate to rotate it by size so the file stays small and rotation is
automatic.

1. **Confirm your log file path.** In your pianobar config
   (`~/.config/pianobar/config` or `~/.pianobar/config`), find the
   `log_file` setting. You need the **absolute** path for logrotate (e.g.
   `/home/pi/.config/pianobar/pianobar.log`). If you use `~`, run
   `echo ~/.config/pianobar/pianobar.log` and use the output.

2. **Install logrotate (if needed).** On Debian/Ubuntu/Raspberry Pi OS it is
   often already installed. Check with `which logrotate`. If missing:

   ```bash
   sudo apt update && sudo apt install logrotate
   ```

3. **Create the logrotate config.** Create
   `/etc/logrotate.d/pianobar`:

   ```bash
   sudo nano /etc/logrotate.d/pianobar
   ```

   Paste the following. Replace `/path/to/pianobar.log` with your absolute
   log path from step 1. Replace `USER` and `GROUP` with the owner of the
   log file. The `su` directive is required when the log is in a
   world-writable directory (e.g. `/tmp`):

   ```
   /path/to/pianobar.log {
       su USER GROUP
       size 5M
       copytruncate
       rotate 3
       missingok
   }
   ```

   To find USER and GROUP: run `ls -l /path/to/pianobar.log` (third and
   fourth columns), or `id -un` and `id -gn`.

4. **Set permissions.** Logrotate ignores configs writable by group/others:

   ```bash
   sudo chmod 644 /etc/logrotate.d/pianobar
   ```

5. **Test (dry-run).** Check for errors without rotating:

   ```bash
   sudo logrotate -d /etc/logrotate.d/pianobar
   ```

   If the log file does not exist yet, that is fine (`missingok` allows that).

6. **Optional: force one rotation.** To confirm it works:

   ```bash
   sudo logrotate -f /etc/logrotate.d/pianobar
   ```

   The pianobar daemon keeps running without restart.

7. **Automatic runs.** logrotate is usually run daily by cron (e.g.
   `/etc/cron.daily/logrotate`). When your log reaches 5 MB (or on the daily
   run), it will be rotated automatically; up to 3 old files are kept.

**Troubleshooting:** If rotation never runs, check that the daily job exists
(`ls /etc/cron.daily/logrotate`) and that the config is not ignored
(permissions 0644; correct `su` when the log is in `/tmp`). Run
`sudo logrotate -f /etc/logrotate.d/pianobar` to force a rotation.

## FAQ

- [How can I have pianobar use port 80 on Ubuntu?](docs/running-on-port-80.md)
- [How can I run pianobar in web mode as a daemon on system startup?](docs/run-as-a-daemon.md)

### The audio output does not work as expected. What can I do?

Remote Pianobar plays audio through [miniaudio](https://miniaud.io/). If there is no sound, check that the right output device is selected in your system settings. Please open an [issue](https://github.com/mr-light-show/remote-pianobar/issues) with the output of `PIANOBAR_DEBUG=2 pianobar` (see [DEVELOPMENT.md](DEVELOPMENT.md#debug-logging)) if it still fails.

### Can I donate money? Do you have a Flattr/Bitcoin/… account?

No, money is not necessary to continue working on pianobar. There are many
other ways to support pianobar: Reporting bugs, creating [cool stuff](#addons)
based on pianobar, blogging about it and the most important one: Keeping
Pandora alive.

## External projects

### Addons

- **[control-pianobar](http://malabarba.github.io/control-pianobar/)** — Scripts that interact with pianobar entirely through notification bubbles and hotkeys
- **[pianobar.el](https://github.com/agrif/pianobar.el)** — Emacs interface for pianobar
- **[pianobar-mediaplayer2](https://github.com/ryanswilson59/pianobar-mediaplayer2)** — Control pianobar like any other media player through DBUS/MPRIS.
- **[PianobarNowPlayable](https://github.com/iDom818/PianobarNowPlayable)** — Integrate pianobar with the Now Playing feature of macOS

### Clients

- **[pithos](http://pithos.github.io/)** — Python/GTK desktop client
- **[pianod](http://deviousfish.com/pianod/)** — Pandora UNIX daemon, based on pianobar
- **[Hermes](http://hermesapp.org/)** — Pandora Client for OS X
- **[Remote pianobar](https://github.com/mr-light-show/remote-pianobar)** — Fork of pianobar, which includes a HTTP server and serves a Websocket-powered frontend for remote control.

### Standalone devices

- **[PandoraBar](https://hackaday.com/2012/09/20/how-to-build-your-own-dedicated-pandora-radio/)** — Beagleboard-based radio device running pianobar
- **[Pandora’s Box](http://www.instructables.com/id/Pandoras-Box-An-Internet-Radio-player-made-with/)** — Raspberry Pi-based standalone devices running pianobar

## Building from source and contributing

- [DEVELOPMENT.md](DEVELOPMENT.md): requirements, building and the development workflow
- [TESTING.md](TESTING.md): running the tests
- [WEBSOCKET_API.md](WEBSOCKET_API.md): the remote API protocol

### Building custom UIs

The Remote API uses Socket.IO and provides events for:

**Client → Server (Commands):**

```
- play, pause, skip
- love_song, ban_song, tired_song
- set_volume
- list_stations, play_station
- create_station, delete_station
```

**Server → Client (Events):**

```
- state_update: Playback state changes
- song_update: New song metadata
- station_update: Station list changes
- volume_update: Volume changes
```

Connect to `ws://localhost:8080` using any Socket.IO client library.
Full protocol documentation available in `WEBSOCKET_API.md`.

For more information, see:

- Web UI development: `webui/README.md`
- API protocol: `WEBSOCKET_API.md`
- Original repository: https://github.com/PromyLOPh/pianobar

### Localization (player and web UI)

User-visible strings for the C player, WebSocket error payloads, daemon, and bundled **web UI** are maintained in **one canonical YAML file per language** under `locale/` (for example `locale/en.yaml`). Nested groups in YAML are flattened to dot-separated keys (for example `web.ui.cancel`, `error.ws.network`).

**Regenerate build artifacts** after editing YAML (requires **Python 3** with **PyYAML**):

```bash
make locale-codegen
```

This updates, from every `locale/<lang>.yaml`:

- `locale/<lang>` — single-line `key = value` files consumed by the C locale loader (`src/l10n.c`)
- `webui/src/locales/<lang>.json` — flat JSON for the Lit app (`webui/src/i18n.ts` via `t()` / `tf()`)
- `src/l10n_defaults_gen.c` — compiled-in fallback table when no external file is found

The root `Makefile` runs `locale-codegen` before linking the binary and tests. For web UI–only work, `npm test` / `npm run build` under `webui/` run `make -C .. locale-codegen` first via `pretest` / `prebuild`.

**Runtime lookup order** for the C player: optional environment `PIANOBAR_LOCALE_DIR/<lang>`; then `locale/<lang>` under `$XDG_CONFIG_HOME/pianobar` or `~/.config/pianobar`; then `$PIANOBAR_INSTALL_PREFIX/share/pianobar/locale/<lang>` (prefix defaults to `/usr/local` if unset); finally the embedded defaults from `l10n_defaults_gen.c`. Set the **`locale`** key in the pianobar config (for example `locale = de`) to choose a language id matching `locale/<id>.yaml`.

**Adding a language:** add `locale/<id>.yaml` (copy `en.yaml` as a template), run `make locale-codegen`, and install the generated `locale/<id>` file with the rest of the locale directory. **Smoke test:** copy `locale/en` to `locale/de`, change one string, set `locale = de`, and confirm that string appears in the CLI or web UI.

Cross-repo note: Home Assistant (`remote-pianobar-ha`) and the Lovelace card (`remote_pianobar_card`) keep their own translation files; when the same user-facing concept appears in more than one repo, align **keys and English** manually (see `.cursor/rules/localization-user-facing.mdc`).
