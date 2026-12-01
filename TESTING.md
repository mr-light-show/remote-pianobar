# Remote Pianobar Testing Guide

Comprehensive testing documentation for Remote Pianobar.

## Test Coverage Summary

| Category | Framework | Files | Tests | Status |
|----------|-----------|-------|-------|--------|
| C Unit Tests | Check | 6 | 36+ | ✅ Passing |
| Socket.IO Protocol | Check | 1 | 12 | ✅ Passing |
| Web UI Components | Vitest | 5 | 36 | ✅ Passing |
| E2E Browser Tests | Playwright | 3 | 21* | ✅ 21 passing (`make test-e2e-fake`, CI job `e2e-fake`) |

\* 9 specs need a running pianobar (`PIANOBAR_RUNNING=1`) and are skipped otherwise; `make test-e2e-fake` runs all 21 against a fake Pandora, see [E2E without a Pandora account](#e2e-without-a-pandora-account-fake-pandora).

**Total Test Coverage:** 105+ tests across C and TypeScript codebases

---

## Quick Start

```bash
# Run the C tests, lint and script tests (what the pre-push hook runs)
make test-all

# Or run each suite individually:

# 1. C unit tests
make test && ./pianobar_test

# 2. Web UI unit tests
cd webui && npm test -- --run

# 3. E2E browser tests
cd webui && npm run test:e2e

# 3b. E2E against the real pianobar binary and a local fake Pandora (no account)
make test-e2e-fake
```

---

## C Unit Tests

### Setup

**Install Check framework:**

```bash
# macOS
brew install check

# Ubuntu/Debian
sudo apt install check

# Fedora
sudo dnf install check-devel
```

### Running Tests

```bash
# Build test binary
make clean
make test

# Run all tests
./pianobar_test

# Run with verbose output
CK_VERBOSITY=verbose ./pianobar_test

# Run one suite (Check suite name), or one tcase of a suite
CK_RUN_SUITE="Socket.IO Protocol" ./pianobar_test
CK_RUN_SUITE=playback_integration CK_RUN_CASE=core ./pianobar_test

# Run every suite in its own process, several at a time
make test-par
```

An unknown `CK_RUN_SUITE` or `CK_RUN_CASE` name fails the run instead of
running zero tests. `make test-par` (`scripts/test-parallel.sh`) runs the same
tests as `./pianobar_test`; see [README_TESTING.md](README_TESTING.md#parallel-test-runs).

### Test Files

**`test/unit/test_log.c`** - `DEBUG_STATE` (`PIANOBAR_DEBUG=64`): `log_init` banner and `log_write` paths; `PIANOBAR_DEBUG=8` covers STATE banner false branch

**`test/unit/test_playback_manager.c`** - Post-cleanup mode refresh (`BarPlaybackManagerRefreshCachedModeAfterCleanup`) and `BarPlaybackManagerCompleteSongCleanup` (no full manager thread)

**`test/unit/test_bar_state.c`** - Bar state and lock behavior (17+ tests)
- `BarStateUsesRwlock` true in every ui_mode (CLI included), false for NULL app; `DEBUG_STATE` lock logging in BOTH and WEB (stderr suppressed)
- Init/destroy stateRwlock in BOTH and WEB modes
- Station getters/setters under stateRwlock (NextStation, CurrentStation)
- Station lookup: `BarStateFindStationById` (NULL list, one station), `BarStateGetStationList`
- Playlist get/set, drain, switch station
- Player state getters (mode, time, paused) using `player.lock`
- Lock order: stateRwlock before player.lock (documented invariant)
- `BarStateIsPandoraConnected` (simple read)

**`test/unit/test_player.c`** - Player and decoderLock behavior
- Basic: `BarPlayerIsPaused`, `BarPlayerGetMode`, `BarPlayerReset`
- **decoderLock behavior:** mutual exclusion (one thread holds decoderLock, another’s trylock returns EBUSY); invariant that `player.lock` and `decoderLock` are never held together (allowed order documented). See [src/THREAD_SAFETY.md](src/THREAD_SAFETY.md).

**`test/unit/test_socketio.c`** - Socket.IO protocol tests (12 tests)
- Message formatting (connect, event, disconnect)
- Message parsing (ping/pong, events with data)
- Error handling (malformed JSON, invalid types)
- Buffer management

### Writing C Tests

```c
#include <check.h>
#include "../../src/websocket/protocol/socketio.h"

START_TEST(test_example) {
    // Arrange
    char buffer[256];
    
    // Act
    int result = BarSocketIOFormatMessage(buffer, sizeof(buffer), 
                                         SOCKETIO_EVENT, "test", "{}");
    
    // Assert
    ck_assert_int_gt(result, 0);
    ck_assert_str_eq(buffer, "2[\"test\",{}]");
}
END_TEST

Suite *example_suite(void) {
    Suite *s = suite_create("Example");
    TCase *tc = tcase_create("Core");
    
    tcase_add_test(tc, test_example);
    suite_add_tcase(s, tc);
    
    return s;
}
```

---

## Web UI Unit Tests (Vitest)

### Setup

```bash
cd webui
npm install
```

### Running Tests

```bash
# Watch mode (re-runs on file changes)
npm test

# Run once
npm test -- --run

# With UI
npm run test:ui

# Generate coverage report
npm run coverage
```

### Test Files

**Component Tests (36 tests total):**

1. **`test/unit/playback-controls.test.ts`** (8 tests)
   - Rendering play/pause button states
   - Event emission
   - Accessibility (button titles)
   - Removed previous button verification

2. **`test/unit/progress-bar.test.ts`** (6 tests)
   - Progress percentage calculation
   - Time formatting (MM:SS)
   - Zero state handling

3. **`test/unit/album-art.test.ts`** (5 tests)
   - Image display
   - Fallback disc icon
   - Dynamic src updates

4. **`test/unit/reconnect-button.test.ts`** (4 tests)
   - Button rendering
   - Pulsing animation
   - Event emission
   - Accessibility

5. **`test/unit/socket-service.test.ts`** (13 tests)
   - WebSocket connection lifecycle
   - Connection state notifications
   - Socket.IO message parsing/formatting
   - Event listener management
   - Reconnection logic
   - Error handling

### Writing Component Tests

```typescript
import { describe, it, expect } from 'vitest';
import { fixture, html } from '@open-wc/testing';
import '../src/components/my-component';
import type { MyComponent } from '../src/components/my-component';

describe('MyComponent', () => {
  it('renders correctly', async () => {
    const element: MyComponent = await fixture(html`
      <my-component prop="value"></my-component>
    `);

    expect(element).toBeTruthy();
    const content = element.shadowRoot!.querySelector('.content');
    expect(content).toBeTruthy();
  });

  it('handles events', async () => {
    const element: MyComponent = await fixture(html`
      <my-component></my-component>
    `);

    let eventFired = false;
    element.addEventListener('custom-event', () => {
      eventFired = true;
    });

    const button = element.shadowRoot!.querySelector('button');
    button!.click();

    expect(eventFired).toBe(true);
  });
});
```

---

## End-to-End Browser Tests (Playwright)

### Setup

```bash
cd webui
npm install

# Install Playwright browsers (first time only)
npx playwright install

# Install system dependencies
npx playwright install-deps
```

### Running Tests

```bash
# Run all E2E tests (headless)
npm run test:e2e

# Run with UI (interactive)
npm run test:e2e:ui

# Debug mode (step through tests)
npm run test:e2e:debug

# Run specific test file
npx playwright test test/e2e/connection.spec.ts

# Run specific browser
npx playwright test --project=chromium
npx playwright test --project=firefox
npx playwright test --project=webkit

# Generate HTML report
npx playwright show-report
```

### Test Files

**Connection Tests** (`test/e2e/connection.spec.ts` - 4 tests)
- Disconnected state display
- Reconnect button visibility and interaction
- Connection to live server (skipped without `PIANOBAR_RUNNING=1`)

**Playback Tests** (`test/e2e/playback.spec.ts` - 7 tests)
- Playback controls visibility
- Play/pause toggle
- Next track button
- Progress bar display
- Volume control
- *(Most require running server, skipped by default)*

**UI States Tests** (`test/e2e/ui-states.spec.ts` - 10 tests)
- Disconnected state UI
- Fallback album art
- Responsive design (mobile, tablet, desktop)
- Accessibility checks
- Track change updates *(requires running server)*

### Testing with Live Server

To run tests that require a live pianobar instance:

```bash
# Terminal 1: Start Remote Pianobar
./pianobar

# Terminal 2: Run E2E tests with server flag
cd webui
PIANOBAR_RUNNING=1 npm run test:e2e

# Instance not on http://localhost:8080? Override the URL:
PIANOBAR_RUNNING=1 PIANOBAR_URL=http://127.0.0.1:9001 npm run test:e2e
```

### E2E without a Pandora account (fake Pandora)

`make test-e2e-fake` (or `scripts/e2e-fake.sh [playwright args]`) runs the Playwright suite (Chromium, one worker, `list` reporter) against the **real** `pianobar` binary with no account, network or sound card:

- `test/e2e-fake-pandora/fake_pandora.py` (Python 3, standard library only) implements the Pandora JSON calls pianobar makes (`auth.partnerLogin`, `auth.userLogin`, `user.getStationList`, `station.getPlaylist`, feedback, settings, ...) with three canned stations and 30-second tracks built from `test/fixtures/tone.mp3`. Unknown methods are logged as `UNKNOWN METHOD` and answered with a Pandora-style error.
- The script creates a throw-away `HOME` and config (`ui_mode = web`, free loopback ports, made-up partner credentials and Blowfish keys, `rpc_host = 127.0.0.1`), plus a self-signed certificate generated at run time (needs `openssl`; trusted via `ca_bundle`, never committed).
- Pianobar sends plain-HTTP calls to port 80 only, so the config sets `control_proxy` to the fake; it answers proxy-form requests and `CONNECT` (upgraded to TLS) on one port.
- Audio uses the null backend (`PIANOBAR_TEST_NULL_AUDIO=1`), a production-binary test hook.
- Pianobar waits for a station in web mode, so the script sends `station.change` over the WebSocket before Playwright starts. Pianobar and the fake are stopped on exit; the exit code is Playwright's.

Set `E2E_KEEP=1` to keep the temp directory (logs, config) and `E2E_PROJECT=firefox` to change browser (install it with `npx playwright install firefox`).

CI runs this in the `e2e-fake` job of `.github/workflows/test.yml` on every push and pull request.

**Writing specs that need a server:** declare them with `test(title, fn)` and call `test.skip(!process.env.PIANOBAR_RUNNING, 'requires a running pianobar')` inside the body. The `test.skip(cond, title, fn)` form does not register a test, so it never runs. A file-level `beforeEach` that blocks the WebSocket (used for the disconnected-state specs) must not apply to server specs; keep those in their own `describe`.

### Writing E2E Tests

```typescript
import { test, expect } from '@playwright/test';

test.describe('Feature Name', () => {
  test('does something', async ({ page }) => {
    await page.goto('/');

    // Wait for element
    await expect(page.locator('my-component')).toBeVisible();

    // Interact with element
    await page.locator('button').click();

    // Assert result
    await expect(page.locator('.result')).toContainText('Success');
  });

  test.skip('requires server', async ({ page }) => {
    // This test needs pianobar running
    // Use test.skip to skip by default
    // Run with: PIANOBAR_RUNNING=1 npm run test:e2e
  });
});
```

---

## Continuous Integration

### GitHub Actions Example

```yaml
name: Tests

on: [push, pull_request]

jobs:
  c-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Install dependencies
        run: |
          sudo apt update
          sudo apt install -y libavcodec-dev libavformat-dev libavutil-dev \
            libavfilter-dev libjson-c-dev libgcrypt20-dev \
            libcurl4-openssl-dev libwebsockets-dev libasound2-dev \
            libblas-dev liblapack-dev openssl check python3 python3-yaml
      
      - name: Build and test
        run: |
          make clean
          make test
          ./pianobar_test

  web-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: cd webui && npm ci
      
      - name: Unit tests
        run: cd webui && npm test -- --run
      
      - name: E2E tests
        run: |
          cd webui
          npx playwright install --with-deps chromium
          npm run test:e2e -- --project=chromium
```

---

## Test Coverage Goals

### Current Coverage

- **C Code:**
  - Socket.IO protocol: ✅ Comprehensive
  - WebSocket core: ⚠️ Partial (integration tests needed)
  - HTTP server: ⚠️ Minimal
  - Daemon mode: ⚠️ Minimal

- **TypeScript:**
  - Components: ✅ Comprehensive (100% of components)
  - Services: ✅ Comprehensive (socket service fully tested)
  - Integration: ✅ E2E tests cover main flows

### Future Work

1. **C Integration Tests**
   - Full WebSocket server lifecycle
   - Multi-client scenarios
   - Message queue stress testing
   - HTTP static file serving

2. **Web UI Integration Tests**
   - Full playback flow with mock server
   - Station switching
   - Volume persistence

3. **Performance Tests**
   - WebSocket throughput
   - Browser memory usage
   - Multiple concurrent connections

---

## Debugging Tests

### C Tests

```bash
# Run under GDB
gdb ./pianobar_test
(gdb) run
(gdb) backtrace  # if it crashes

# Run under Valgrind
valgrind --leak-check=full ./pianobar_test
```

### Web UI Tests

```bash
# Vitest with browser debugging
npm test -- --inspect-brk

# Playwright with browser visible
npx playwright test --headed

# Playwright with slow motion
npx playwright test --slow-mo=1000

# Playwright debug mode (step through)
npm run test:e2e:debug
```

### Test Logs

```bash
# C tests with debug output
PIANOBAR_DEBUG=0xFFFFFFFF ./pianobar_test

# Vitest verbose
npm test -- --reporter=verbose

# Playwright with trace
npx playwright test --trace on
npx playwright show-trace trace.zip
```

---

## Best Practices

### Test Organization

1. **Follow AAA pattern:** Arrange, Act, Assert
2. **One assertion per test** (when possible)
3. **Descriptive test names** that explain what's being tested
4. **Use test.skip** for tests requiring external resources
5. **Clean up after tests** (no state leakage)

### Mocking

```typescript
// Mock WebSocket in unit tests
class MockWebSocket {
  // Implement minimal interface for testing
}
global.WebSocket = MockWebSocket as any;

// Use fixtures for consistent test data
const mockTrack = {
  title: 'Test Song',
  artist: 'Test Artist',
  albumArt: 'https://example.com/art.jpg'
};
```

### Async Testing

```typescript
// Wait for conditions
await expect(element).toBeVisible({ timeout: 5000 });

// Use waitFor for complex conditions
await page.waitForFunction(() => {
  return document.querySelector('.loaded') !== null;
});
```

---

## Troubleshooting

### Common Issues

**Issue: C tests fail to build**
```bash
# Check that Check framework is installed
pkg-config --modversion check

# Reinstall if needed
brew install check  # macOS
sudo apt install check  # Ubuntu
```

**Issue: Vitest can't find modules**
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
```

**Issue: Playwright tests timeout**
```bash
# Increase timeout in test
test('my test', async ({ page }) => {
  test.setTimeout(60000);  // 60 seconds
  // ...
});

# Or globally in playwright.config.ts
export default defineConfig({
  timeout: 60000,
});
```

**Issue: E2E tests can't connect**
```bash
# Check if preview server is running
lsof -i :4173

# Try rebuilding the web UI
cd webui && npm run build
```

---

## Resources

- [Check Framework Manual](https://libcheck.github.io/check/)
- [Vitest Documentation](https://vitest.dev/)
- [Playwright Documentation](https://playwright.dev/)
- [Testing Library](https://testing-library.com/)
- [Lit Testing](https://lit.dev/docs/tools/testing/)

---

## Contributing Tests

When adding new features:

1. **Write tests first** (TDD approach)
2. **Add unit tests** for individual functions/components
3. **Add integration tests** for feature workflows
4. **Update this documentation** with new test files
5. **Ensure CI passes** before submitting PR

See [DEVELOPMENT.md](DEVELOPMENT.md) for full development setup.

