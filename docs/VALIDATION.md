# Validation

Use the [first session](../README.md#first-session) for a single real app and the checks below for changes to the daemon, CLI, viewer or protocol. Run them from the repository root. The [CI workflow](../.github/workflows/ci.yml) separates Linux and Windows.

## Linux checks

Use Go 1.25 or later, Make and a C compiler for the race detector. The integration tests need Unix sockets and loopback TCP. Review [the dependency installer](../scripts/install-deps.sh) first. On Debian or Ubuntu add `libgtk-3-bin` and `x11-utils` for `gtk-builder-tool` and `xmessage`.

```sh
./scripts/install-deps.sh
make build test race vet smoke
```

| Check | What to look for |
| --- | --- |
| `make test` | [Session tests](../internal/server/server_test.go) cover revision gaps, input arbitration and disconnects. [Report tests](../internal/server/report_test.go) exercise the 500-event limit, sequence order, skipped history, rejected actions and omission of sensitive inputs. |
| `make race` and `make vet` | No race reports or diagnostics. Tests that require a disposable desktop have separate opt-in commands below. |
| `make smoke` | A real TigerVNC session exercises GTK controls, Unicode, protected fields, popup menus, opaque X11 fallback, shutdown and guardian cleanup after `SIGKILL`. |
| [MCP workflow](../tests/mcp_test.go) in `make smoke` | A local stdio client calls all 12 tools, checks the GTK result after a guarded click, reads a JPEG and verifies the final report. |
| [First session](../README.md#first-session) | Confirm that GTK reports `checked` after clicking **Comprobación**. Check the report for the matching successful click. |

### Installation

CI installs into a temporary prefix and checks that the installed binary reports the same version as the build. It registers Codex in a disposable home and compares the installed skill with [SKILL.md](../SKILL.md). The [setup tests](../cmd/vassago/setup_test.go) cover preserving existing client options and handling invalid configurations.

### Process and X11 tests

CI runs both packages with the race detector. To run just the two integration tests, use the commands below. `TestSessionProcessLifetime` starts its own Xvnc session. The second test needs Xvfb and `xauth`. It changes window geometry, sends input and exercises clipboard transfer, so use a disposable display exclusively.

```sh
VASSAGO_SESSION_INTEGRATION=1 go test -count=1 -run '^TestSessionProcessLifetime$' ./internal/session
xvfb-run -a sh -c 'VASSAGO_TEST_DISPLAY="$DISPLAY" go test -count=1 -run "^TestVirtualDisplayIntegration$" ./internal/desktop'
```

## Live browser and GTK

Use Node.js 24 and npm as in CI. `npm ci` installs the locked Playwright dependency. The tests use `/usr/bin/chromium` by default. Export `CHROMIUM_EXECUTABLE` with the full path if your browser is elsewhere. Build again with `make build` whenever you change embedded assets.

```sh
npm ci --ignore-scripts
make frontend-test
make build
(
  set -eu
  unset VASSAGO_URL
  state=$(mktemp -d)
  ./bin/vassago start --state-dir "$state" --no-sound --no-notify >/dev/null
  trap './bin/vassago stop --state-dir "$state" >/dev/null' EXIT
  ./bin/vassago launch --state-dir "$state" -- gtk-builder-tool preview "$PWD/tests/fixture.ui"
  VASSAGO_STATE="$state/state.json" node tests/browser.cjs
)
```

The [DOM tests](../tests/frontend.cjs) simulate semantic messages and exercise incremental updates, revision recovery, keyboard input, protected fields and pending edits. The [live browser test](../tests/browser.cjs) opens a fresh browser context with a real daemon. Look for `PASS real browser` after the following checks.

- The viewer connects to noVNC, removes the credential from the address bar and reconnects on reload.
- GTK reports the new Unicode value and checkbox state. Protected values stay out of the tree and typed input stays out of the activity list.
- A stale name rejects a click. A two-frame API capture produces a 2 × 1 JPEG and **Locate** outlines its requested crop.
- Pause blocks actions and survives reload. Manual takeover checks clipboard transfer. Disconnecting the owner keeps the agent paused until control is explicitly returned.

### Check the viewer manually

Use [Watch an agent](USAGE.md#watch-an-agent) with the synthetic GTK fixture. Toggle **Follow latest**, select **Failures**, return to **All events**, inspect a **Locate** outline and confirm that the checkbox stays unchanged while you review history. Test keyboard navigation and a narrow viewport. Open **Report** before stopping the session. Review any screenshot for private data and credentials.

For the other targets, see the [Windows WPF test](WINDOWS.md#native-smoke-test) and [GTK, Qt and Electron workloads](BENCHMARKS.md#toolkit-benchmark). A distribution in the installer has a package recipe. Verify runtime behavior on that distribution separately.

## Keyboard input and motion

Run `node benchmarks/arcade/run.cjs` after `make build` with Chromium available. The [Relay Run fixture](../benchmarks/arcade/) uses synthetic data. The harness launches the app in a temporary desktop and verifies two relays, a blocked move, a dash and the final board position. Set `VASSAGO_ARCADE_FRAMES` to an empty directory to save four viewer screenshots with Playwright.

On the [development build](BENCHMARKS.md#vassago-development-build), the run reached column 9, row 2 with both relays lit. The app timer showed 6.5 seconds. This is a functional check of key presses and holds. The timer includes the game's own delays.
