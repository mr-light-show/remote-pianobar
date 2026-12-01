# Remote Pianobar Development Guide

This guide covers setting up your development environment for contributing to Remote Pianobar.

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Installing Dependencies](#installing-dependencies)
3. [Building Pianobar](#building-pianobar)
4. [Running Tests](#running-tests)
5. [Development Workflow](#development-workflow)
6. [Project Structure](#project-structure)
7. [Debugging](#debugging)

---

## System Requirements

### Operating System
- macOS 12+ or Linux (release packages are built for Ubuntu 24.04, Debian Bookworm and Debian Trixie)
- Windows via WSL2

### Required Tools
- C compiler (gcc or clang)
- Make
- pkg-config
- Git
- Node.js 18+ and npm 9+

### Required Libraries
- libavcodec, libavformat, libavutil, libavfilter (ffmpeg)
- libjson-c
- libgcrypt
- libcurl
- libwebsockets (4.0+) and OpenSSL
- Linux only: ALSA (`libasound`), BLAS and LAPACK; PulseAudio (`libpulse`) is optional
- Python 3 with PyYAML (for `make locale-codegen`, which every build runs)
- Check (only for running the C unit tests)

Audio output uses [miniaudio](https://miniaud.io/), which is included in the source tree (`src/miniaudio.h`), so there is no audio library to install.

---

## Installing Dependencies

### macOS

```bash
# Install Homebrew if not already installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install C development tools and libraries
brew install \
  ffmpeg \
  json-c \
  libgcrypt \
  curl \
  libwebsockets \
  openssl \
  pkg-config

# Install Node.js and npm
brew install node

# PyYAML, for make locale-codegen
pip3 install pyyaml


# Verify installations
gcc --version
make --version
node --version
npm --version
pkg-config --version
```

### Ubuntu/Debian

```bash
# Update package list
sudo apt update

# Install build tools
sudo apt install -y \
  build-essential \
  pkg-config \
  git

# Install required libraries
sudo apt install -y \
  libavcodec-dev \
  libavformat-dev \
  libavutil-dev \
  libavfilter-dev \
  libjson-c-dev \
  libgcrypt20-dev \
  libcurl4-openssl-dev \
  libwebsockets-dev \
  libssl-dev \
  libasound2-dev \
  libblas-dev \
  liblapack-dev \
  python3 \
  python3-yaml

# Install Node.js 18+ (Ubuntu/Debian may have older versions)
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Verify installations
gcc --version
make --version
node --version
npm --version
pkg-config --version
```

### Fedora/RHEL

```bash
# Install development tools
sudo dnf groupinstall "Development Tools"
sudo dnf install -y pkg-config git

# Install required libraries
sudo dnf install -y \
  ffmpeg-devel \
  json-c-devel \
  libgcrypt-devel \
  libcurl-devel \
  libwebsockets-devel \
  openssl-devel \
  alsa-lib-devel \
  blas-devel \
  lapack-devel \
  python3 \
  python3-pyyaml

# Install Node.js
sudo dnf install -y nodejs npm

# Verify installations
gcc --version
make --version
node --version
npm --version
pkg-config --version
```

---

## Building Pianobar

### C language mode (ISO C17)

The Makefile defaults to **ISO C17** (`-std=c17`) by appending it to **`CFLAGS`** when you have not already set a dialect there. To use a different standard (for example **GNU11**), pass it explicitly, e.g. `make CFLAGS="-std=gnu11 -O2"` — your **`-std=`** wins and the Makefile will not add `-std=c17`.

### Basic Build

```bash
# Clone the repository
git clone https://github.com/mr-light-show/remote-pianobar.git
cd remote-pianobar

# Build Remote Pianobar
make clean
make

# Run
./pianobar
```

### Remote Pianobar Build

```bash
# Clean previous builds (removes compiled objects and binaries)
make clean

# Remove all build AND coverage artifacts (*.gcda, *.gcno, *.gcov) in one step
make distclean

# Build Remote Pianobar with debug symbols
make CFLAGS="-g -O0"

# The binary is built as build/default/pianobar and copied to ./pianobar
```

#### Build directories

Objects, dependency files and binaries are built out of tree, one directory per variant, so the variants never share objects and can be built side by side (or at the same time, see `make gates`):

| Build | Directory |
|---|---|
| `make`, `make test`, `make test-all`, `make test-par` | `build/default` (`BUILD_DIR=...` overrides it) |
| `make minimal` | `build/minimal` |
| `make test-coverage` | `build/coverage` (report `build/coverage/coverage.info`, copied to `./coverage.info`) |
| `make test-asan` | `build/asan` |
| `make test-tsan` | `build/tsan` |

`./pianobar` and `./pianobar_test` are copies of the last default (or minimal) build, so `make install`, packaging, scripts and the `./pianobar_test` one-liners work as before. Each directory records its compiler and flags in `.build-flags`; building with different `CFLAGS`/`LDFLAGS` (for example `make CFLAGS="-g -O0"`) rebuilds that directory instead of mixing objects. `make test-coverage`, `make test-asan` and `make test-tsan` no longer start with `make clean`: they rebuild only what changed, and `make test-coverage` resets the `.gcda` counters before each run. `make clean` removes `build/` (and objects left in `src/` and `test/` by the old in-tree layout); `make distclean` also deletes stray `*.gcda`/`*.gcno`/`*.gcov` files.

### Build variants

| Variant | Command | Notes |
|---------|---------|-------|
| **Default** (recommended) | `make` | Optimized (`-O2`); `debug=N` in config and `PIANOBAR_DEBUG` work at runtime |
| **Minimal** | `make minimal` or `./build.sh minimal` | Same optimization; omits `HAVE_DEBUGLOG` for a slightly smaller binary — `debug=` has no effect |
| **Dev / symbols** | `make CFLAGS="-g -O0"` | Debugging with gdb/lldb |
| **Unified script** | `./build.sh` / `./build.sh minimal` / `./build.sh debug 15` | Builds backend + web UI |

### Enabling Debug Logging

Debug logging is chosen at run time, not compile time. Use a default (`make`) or debug (`./build.sh debug <level>`) build, then set `PIANOBAR_DEBUG` or `debug=` in the config. The flag values are listed in the [Debug Logging](#debug-logging) section below. Minimal builds (`make minimal`) leave logging out.

### Building the Web UI

```bash
# Navigate to web UI directory
cd webui

# Install dependencies (first time only)
npm install

# Development build (with hot reload)
npm run dev
# Opens on http://localhost:3000 with proxy to WebSocket server

# Production build
npm run build
# Outputs to ../dist/webui/
```

### Unified Build Script

Use the provided build script to build both backend and frontend:

```bash
# Build everything
./build.sh

# Minimal build (no runtime debug logging)
./build.sh minimal

# Debug build with crash capture; the level is a PIANOBAR_DEBUG bitmask
./build.sh debug 15

# Clean build (build.sh does not clean first)
make clean && ./build.sh
```

---

## Running Tests

### C Unit Tests

The C codebase uses the Check framework for unit testing.

```bash
# Install Check framework
# macOS:
brew install check

# Ubuntu/Debian:
sudo apt install check

# Fedora:
sudo dnf install check-devel

# Build test binary
make clean
make test

# Run tests
./pianobar_test

# Run with verbose output
./pianobar_test --verbose
```

#### Parallel builds

`make` is serial by default. Add `-jN` to compile in parallel, for example `make -j"$(getconf _NPROCESSORS_ONLN)" test-all` (`getconf` works on macOS and Linux). With `-j`, `make test-all` also runs `make lint` while the tests run, so test and lint output is interleaved; the exit status is still non-zero if either fails. The pre-push hook and `make test-ci-local` use `-j` automatically; set `JOBS=1` (hook) or `PIANOBAR_CI_JOBS=1` (Docker script) for serial, readable output.

`make test-coverage`, `make test-asan` and `make test-tsan` run the test binary through `scripts/test-parallel.sh` (one suite per process, `TEST_JOBS` workers, default `min(4, ncpu/2)`); `make test-par` does the same for the default build. `make test` and `make test-all` still run `./pianobar_test` serially. See [README_TESTING.md](README_TESTING.md#parallel-test-runs).

`make test-ci-local` builds a local image (`pianobar-ci:ubuntu-24.04`, from `.github/docker/Dockerfile.ci-test` and `ci-test-deps.txt`) once and reuses it; Docker's layer cache rebuilds it when the package list changes, and `PIANOBAR_CI_REBUILD=1` forces a fresh `apt-get` against the current base image. The host tree is mounted read-only and copied into the container, so the run never writes objects, `.gcda` files or `coverage.info` into the host tree, and no `make distclean` is needed after it. `PIANOBAR_CI_OUT=<dir>` copies the container's `coverage.info` out.

#### All gates at once

`make gates` (`scripts/gates.sh`) runs the pre-push gates concurrently from one tree: `make test-ci-local` (Docker, CI `c-tests`), `make test-coverage`, `make test-all` (`-O2` tests and lint), `PIANOBAR_CI_TARGET=test-asan make test-ci-local` (Docker, CI `c-asan` with LeakSanitizer), `make test-asan` and `make test-tsan`, all with `PIANOBAR_INTEGRATION=1 PIANOBAR_TEST_NO_DEVICE=1`. Each step builds in its own directory, so none needs `make clean`. At most `GATES_JOBS` (default 3) run at once, each with `make -j(ncpu/3)` and `TEST_JOBS=3` (`GATES_MAKE_JOBS`, `GATES_TEST_JOBS`), because the playback suites use real-time waits and flake on an oversubscribed host. A failed step is rerun alone once and reported as "passed on rerun"; a second failure fails the gate. `GATES_STEPS="coverage test-all asan tsan"` picks steps (for example without Docker). Logs are in `build/gates/<step>.log`, and the summary lists each step's exit status, duration and `Checks:` count. For a patch-coverage number, run `make test-coverage` on its own: under gate load a few timing-dependent lines can differ.

#### Static analysis

`make lint` runs cppcheck and is strict: a suppression that matches nothing fails the run, so stale ones are caught on current cppcheck. cppcheck older than 2.18 (for example Ubuntu 24.04's apt package) reports many existing suppressions as unmatched; run `make lint CPPCHECK_LENIENT=1` there.

### TypeScript/JavaScript Unit Tests

The web UI uses Vitest for unit testing.

```bash
cd webui

# Install dependencies (if not done already)
npm install

# Run unit tests (watch mode)
npm test

# Run tests once
npm test -- --run

# Run with UI
npm run test:ui

# Generate coverage report
npm run coverage
```

### End-to-End Tests

E2E tests use Playwright to test the full application.

```bash
cd webui

# Install Playwright (first time only)
npx playwright install

# Install system dependencies for Playwright browsers
npx playwright install-deps

# Run E2E tests (headless)
npm run test:e2e

# Run with UI (interactive)
npm run test:e2e:ui

# Debug mode (step through tests)
npm run test:e2e:debug

# Run specific test file
npx playwright test test/e2e/connection.spec.ts

# Run tests with pianobar server running
PIANOBAR_RUNNING=1 npm run test:e2e

# ... on a URL other than http://localhost:8080
PIANOBAR_RUNNING=1 PIANOBAR_URL=http://127.0.0.1:9001 npm run test:e2e

# From the repo root: real pianobar + local fake Pandora, no account needed
make test-e2e-fake
```

**Note:** Specs that need a running pianobar instance with Remote API enabled are gated on `PIANOBAR_RUNNING`. `make test-e2e-fake` starts the instance for you; see [TESTING.md](TESTING.md#e2e-without-a-pandora-account-fake-pandora).

### Running All Tests

```bash
# C tests, lint and script tests (what the pre-push hook runs)
make test-all

# Or run the suites by hand:
make test && \
  ./pianobar_test && \
  cd webui && \
  npm test -- --run && \
  npm run test:e2e
```

---

## Development Workflow

### 1. Setting Up Configuration

Create a config file for testing:

```bash
# Copy example config
mkdir -p ~/.config/pianobar
cp contrib/config-example ~/.config/pianobar/config

# Edit with your Pandora credentials
vim ~/.config/pianobar/config
```

Example WebSocket configuration:

```ini
# ~/.config/pianobar/config

# Your Pandora credentials
user = your_email@example.com
password = your_password

# WebSocket settings
ui_mode = both          # Options: cli, web, both (default: both)
websocket_port = 8080
websocket_host = 0.0.0.0
webui_path = ./dist/webui

# Optional: Logging
log_file = /tmp/pianobar.log
```

#### Daemon Mode (Headless)

For running pianobar as a background service:

```ini
# ~/.config/pianobar/config
user = your_email@example.com
password = your_password

# Daemon mode
ui_mode = web
websocket_port = 8080
websocket_host = 0.0.0.0
webui_path = ./dist/webui

# Required for daemon mode
pid_file = /tmp/pianobar.pid
log_file = /tmp/pianobar.log
```

Start as daemon:
```bash
./pianobar
# Returns to command line immediately
# Web interface: http://localhost:8080/
```

Stop daemon:
```bash
kill $(cat /tmp/pianobar.pid)
```

### 2. Development Mode (Hot Reload)

**Terminal 1:** Run Remote Pianobar

```bash
# Build with debug symbols
make clean
make CFLAGS="-g -O0"

# Run pianobar
./pianobar
```

**Terminal 2:** Run Web UI Dev Server

```bash
cd webui
npm run dev
# Opens http://localhost:3000
# Proxies WebSocket to http://localhost:8080
```

The dev server will automatically reload when you make changes to TypeScript/CSS files.

### 3. Making Changes

#### C Code Changes

1. Edit files in `src/` or `src/websocket/`
2. Rebuild: `make`
3. Restart pianobar
4. Add/update tests in `test/unit/`

#### Web UI Changes

1. Edit files in `webui/src/`
2. Changes auto-reload in dev server
3. Add/update tests in `webui/test/unit/` or `webui/test/e2e/`
4. Run tests: `npm test`

### 4. Testing Your Changes

```bash
# Run C tests
make test && ./pianobar_test

# Run web UI tests
cd webui
npm test -- --run
npm run test:e2e

# Manual testing
# Start pianobar and open http://localhost:8080
```

### 5. Building Production Release

```bash
# Clean and build everything
make clean && ./build.sh

# Test the production build
./pianobar

# Web UI is served from dist/webui/
```

**GitHub Releases (immutable releases):** Published releases are immutable — assets cannot be added after publish (`HTTP 422`). The release workflow therefore creates a **draft** release, uploads `.deb` / `.dmg`, then you publish the draft when CI finishes. For manual runs (**Actions → Build and Release → Run workflow**), enter a new tag name; the `prepare` job creates the git tag at the dispatched branch HEAD and a draft release if either is missing (no need to push the tag yourself first).

### ARM64 builder image caching

The three ARM64 release packages (`bookworm`, `trixie`, `noble`) build from prebuilt GHCR images instead of running `apt-get` inside an emulated container on every release.

- **Images:** `ghcr.io/mr-light-show/remote-pianobar-build:<distro>-arm64`, built by `.github/workflows/builder-images.yml` from the shared dependency list `.github/docker/arm64-build-deps.txt`.
- **Adding a build dependency:** edit `.github/docker/arm64-build-deps.txt`. Pushing that change to `main` retriggers `builder-images.yml`, which rebuilds and republishes the images. The image is **not** rebuilt automatically from a `Makefile`/code change alone — if a new `-dev` package is needed, add it to the deps file in the same change.
- **Fallback:** if the GHCR image can't be pulled (e.g. not yet published), `release.yml` builds it locally from the Dockerfile so a release is never blocked (just slower).

**Verify the image-layer cache works:**

```bash
# First dispatch builds all 3 under QEMU (one-time cost)
gh workflow run builder-images.yml
# Dispatch again with no dep changes — should be much faster (GHA layer cache hit)
gh workflow run builder-images.yml
```

**Confirm the images exist and contain the deps:**

```bash
# Use 'noglob' so zsh does not try to "correct" the API path
noglob gh api /user/packages/container/remote-pianobar-build/versions \
  -q '.[].metadata.container.tags'

docker run --rm --platform linux/arm64 \
  ghcr.io/mr-light-show/remote-pianobar-build:bookworm-arm64 \
  bash -c 'node --version && pkg-config --exists json-c && echo json-c-ok'
```

**Confirm a release uses the cache:** dispatch `release.yml` with a new `*.dev.*` tag (the workflow creates the tag and draft release automatically) and check the `build-arm64` logs — the prepare step should print **“Using prebuilt builder image from GHCR.”** and the build step should run only `make` + `npm` (no `apt-get`). Compare job duration against an earlier release to see the speedup.

```bash
gh workflow run release.yml -f tag=v2.6.8.dev.3 --ref main
```

---

## Project Structure

```
pianobar/
├── src/                      # C source code
│   ├── main.c               # Main application
│   ├── player.c             # Audio playback
│   ├── ui*.c                # User interface
│   ├── settings.c           # Configuration
│   ├── log.c                # Logging (errors + PIANOBAR_DEBUG diagnostics)
│   ├── libpiano/            # Pandora API client
│   └── websocket/           # WebSocket implementation
│       ├── core/            # WebSocket server core
│       │   ├── websocket.c  # Transport, connections, command worker
│       │   ├── outbox.c     # Outbound event queues (per client)
│       │   └── commands.c   # Inbound command queue
│       ├── http/            # HTTP static file server
│       │   └── http_server.c
│       ├── protocol/        # Socket.IO protocol
│       │   └── socketio.c
│       └── daemon/          # Daemon mode
│           └── daemon.c
├── webui/                   # Web UI (TypeScript + Lit)
│   ├── src/
│   │   ├── app.ts           # Main application
│   │   ├── components/      # UI components
│   │   │   ├── album-art.ts
│   │   │   ├── playback-controls.ts
│   │   │   ├── progress-bar.ts
│   │   │   ├── volume-control.ts
│   │   │   └── reconnect-button.ts
│   │   ├── services/        # Business logic
│   │   │   └── socket-service.ts
│   │   └── styles/          # CSS
│   ├── test/
│   │   ├── unit/            # Component unit tests
│   │   └── e2e/             # End-to-end tests
│   ├── package.json
│   ├── vite.config.js       # Build config
│   └── playwright.config.ts # E2E test config
├── test/                    # C unit tests
│   ├── unit/
│   │   ├── test_websocket.c
│   │   ├── test_socketio.c
│   │   ├── test_http_server.c
│   │   └── test_daemon.c
│   └── fixtures/            # Test data
├── dist/                    # Build output
│   └── webui/              # Production web UI
├── contrib/                 # Example configs and scripts
├── Makefile                 # Build system
├── build.sh                 # Unified build script
└── README.md               # User documentation
```

---

## Debugging

### Debugging C Code with GDB

```bash
# Build with debug symbols
make clean
make CFLAGS="-g -O0"

# Run with GDB
gdb ./pianobar

# GDB commands:
(gdb) break main
(gdb) run
(gdb) next
(gdb) print variable_name
(gdb) backtrace
```

### Debugging C Code with LLDB (macOS)

```bash
# Build with debug symbols
make clean
make CFLAGS="-g -O0"

# Run with LLDB
lldb ./pianobar

# LLDB commands:
(lldb) breakpoint set --name main
(lldb) run
(lldb) next
(lldb) print variable_name
(lldb) bt
```

### Debug Logging

Enable debug output for specific subsystems using the `PIANOBAR_DEBUG` environment variable. On startup, if the mask is non-zero, pianobar prints one line to stderr listing enabled categories in the same colors as debug log lines (e.g. `PIANOBAR_DEBUG=4: UI` with **UI** in green). The number shown is the value parsed from the environment; the internal mask may additionally include bit `32` (`DEBUG_CLI`) whenever any debug category is enabled (see below).

#### Debug Flags

Debug flags are bitfield values that can be combined:

- `1` - `DEBUG_NETWORK` - Network/API calls (cyan), including Pandora API calls (`tuner.pandora.com` via curl) and CDN audio stream opens (FFmpeg `avformat_open_input` on track `audioUrl`).
- `2` - `DEBUG_AUDIO` - Audio playback (yellow)
- `4` - `DEBUG_UI` - User interface and playback manager (green)
- `8` - `DEBUG_WEBSOCKET` - WebSocket events, excluding progress (bold magenta)
- `16` - `DEBUG_WEBSOCKET_PROGRESS` - Progress updates every second (normal magenta, very noisy)
- `32` - `DEBUG_CLI` - Kind label for **BarUiMsg** lines on stderr (bright blue). You do **not** need to set bit `32` in `PIANOBAR_DEBUG` to enable those lines: `log_init` ORs `DEBUG_CLI` into the internal mask whenever **any** debug bit is non-zero. When `ui_mode` is **web** or **both** and the internal mask includes `DEBUG_CLI`, each `BarUiMsg` (except `MSG_TIME`) is emitted **only** as `[time] CLI: …` on stderr (same prefixes/postfixes as the normal UI line would use: `(i)`, `|>`, …)—not duplicated to stdout.
- `64` - `DEBUG_STATE` - `stateRwlock` / `BarState*` lock tracing (bright white, very noisy)

#### Usage Examples

```bash
# All debugging (including noisy progress updates)
export PIANOBAR_DEBUG=31  # 1+2+4+8+16
./pianobar

# WebSocket debugging WITHOUT progress or state-lock spam (recommended)
export PIANOBAR_DEBUG=15  # 1+2+4+8 (network, audio, UI, websocket)
./pianobar

# WebSocket + state rwlock traces (noisy)
export PIANOBAR_DEBUG=72  # 8+64
./pianobar

# Only WebSocket events (no progress)
export PIANOBAR_DEBUG=8
./pianobar

# Only progress updates (for testing)
export PIANOBAR_DEBUG=16
./pianobar

# Network + WebSocket (no progress)
export PIANOBAR_DEBUG=9  # 1+8
./pianobar

# Disable all debugging
export PIANOBAR_DEBUG=0
./pianobar

# Run and redirect output
PIANOBAR_DEBUG=15 ./pianobar 2>&1 | tee debug.log
```

#### Color-Coded Output

When stderr is a terminal and `HAVE_DEBUGLOG` is enabled, each line has the form **`[hh:mm:ss.mmm] Kind: message`**. The **timestamp** and the **kind label** share the same ANSI color for that `logKind`; the rest of the line uses the default terminal color.

- **Red**: `LOG_ERROR` (always logged)
- **Cyan**: Network (`DEBUG_NETWORK`)
- **Yellow**: Audio (`DEBUG_AUDIO`) — RSS lines use a shared helper: **` 185,536 KB (+ 32 KB) RSS: after decode`** (padded absolute KB, parenthetical delta vs process high-water RSS with commas, `RSS:` label). HWM only rises when RSS increases; first line or missing RSS uses **`(n/a)`** in the parentheses.
- **Green**: UI (`DEBUG_UI`) — playback manager, signals
- **Bright white**: State (`DEBUG_STATE`) — `stateRwlock` acquire/release and getter/setter traces
- **Bold magenta**: WebSocket (`DEBUG_WEBSOCKET`, bit 8)
- **Normal magenta**: WebSocket progress (`DEBUG_WEBSOCKET_PROGRESS`, bit 16)
- **Bright blue**: CLI (`DEBUG_CLI`) — `BarUiMsg` on stderr only (no plain stdout copy) when the internal mask includes `DEBUG_CLI` and `ui_mode` is web or both

Startup banner: when `PIANOBAR_DEBUG` is non-zero, **CLI** is listed whenever the internal mask includes `DEBUG_CLI` (always the case after that OR), and the printed numeric value is still what you set in the environment (not the OR’d sum).

### Debugging TypeScript/Web UI

```bash
# In webui directory
npm run dev

# Open browser DevTools (F12)
# Source maps are enabled automatically

# Or use VS Code debugger:
# 1. Set breakpoints in .ts files
# 2. Press F5 or use Debug panel
# 3. Select "Chrome" or "Firefox" configuration
```

### Browser Developer Tools

1. Open DevTools (F12 or Cmd+Option+I)
2. **Console tab**: View logs, errors
3. **Network tab**: Monitor WebSocket messages
   - Filter by "WS" to see WebSocket traffic
   - Click connection to see frames
4. **Sources tab**: Debug TypeScript with source maps
5. **Application tab**: Inspect storage, cache

### Testing WebSocket Protocol

Use the test HTML page for manual protocol testing:

```bash
# Start Remote Pianobar
./pianobar

# Open test page in browser
open test/socketio_test.html

# Or use curl for raw WebSocket testing
curl -i -N \
  -H "Connection: Upgrade" \
  -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Key: test" \
  -H "Sec-WebSocket-Protocol: socketio" \
  http://localhost:8080/socket.io
```

### Memory Leak Detection (Valgrind)

```bash
# Install valgrind
# macOS: Not officially supported on recent versions
# Linux:
sudo apt install valgrind  # Ubuntu/Debian
sudo dnf install valgrind  # Fedora

# Run with valgrind
valgrind --leak-check=full \
  --show-leak-kinds=all \
  --track-origins=yes \
  --verbose \
  ./pianobar
```

---

## Common Issues

### Issue: `libwebsockets not found`

```bash
# macOS
brew install libwebsockets

# Ubuntu/Debian
sudo apt install libwebsockets-dev

# Verify
pkg-config --modversion libwebsockets
```

### Issue: `npm install` fails

```bash
# Clear npm cache
npm cache clean --force

# Remove node_modules and package-lock.json
rm -rf node_modules package-lock.json

# Reinstall
npm install
```

### Issue: Playwright browsers not installing

```bash
# Install system dependencies
npx playwright install-deps

# Install browsers
npx playwright install
```

### Issue: Port 8080 already in use

```bash
# Find process using port 8080
lsof -i :8080  # macOS/Linux
netstat -ano | findstr :8080  # Windows

# Kill the process or change port in config:
# ~/.config/pianobar/config
websocket_port = 8081
```

### Issue: WebSocket connection fails

1. Check pianobar is running with WebSocket enabled
2. Check firewall settings
3. Verify `ui_mode` in config (should be `web` or `both`)
4. Check logs: `tail -f /tmp/pianobar.log`

---

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes
4. Add/update tests
5. Run the tests: `make test-all` and `cd webui && npm test -- --run`
6. Commit with clear messages
7. Push and create a Pull Request

### Code Style

**C Code:**
- Follow existing style (K&R-inspired)
- Use tabs for indentation
- Keep functions focused and small
- Comment complex logic

**TypeScript/Web UI:**
- Follow existing style (ESLint configuration)
- Use 2 spaces for indentation
- Prefer arrow functions
- Use TypeScript types

---

## Git Hooks Setup

To prevent `package-lock.json` sync issues, install the pre-commit hook:

```bash
cp contrib/git-hooks/pre-commit .git/hooks/pre-commit
chmod +x .git/hooks/pre-commit
```

This hook validates that `webui/package-lock.json` is in sync with `webui/package.json` before allowing commits. When you try to commit changes to `package.json` without the corresponding `package-lock.json` updates, the commit will be blocked with instructions on how to fix it.

**How it works:**
- Runs automatically before each commit
- Checks if `webui/package.json` is being committed
- Verifies `webui/package-lock.json` is also staged
- Validates the lock file is in sync using `npm ls`
- Provides clear error messages if validation fails

**To bypass the hook** (not recommended):
```bash
git commit --no-verify
```

---

## Additional Resources

- [WebSocket Plans](WEBSOCKET_WEB_INTERFACE_PLAN.md)
- [Threading Documentation](WEBSOCKET_THREADING_PLAN.md)
- [Error Handling Conventions](ERROR_HANDLING.md)
- [Debug Flags Reference](WEBSOCKET_DEBUG.md)
- [Home Assistant Integration](WEBSOCKET_HOMEASSISTANT_PLAN.md)
- [Testing Documentation](README_TESTING.md)

---

## Getting Help

- **Issues**: GitHub Issues
- **Discussions**: GitHub Discussions
- **IRC**: #pianobar on Libera.Chat
- **Documentation**: README.md, man page (contrib/pianobar.1)

