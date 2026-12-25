# Check bvid with generated clips

Build bvid using the [README](../README.md), then generate four small clips and exercise the player on a virtual display. Run from the project root with the same Blood environment. These checks need Python 3, Xvfb and xauth.

## Workspace

**Action** — Run `scripts/fixtures`, then `blood check` and `BVID_TEST_X11=1 xvfb-run -a blood test`.

**Expected** — Four fixture names, a successful type check and zero failed tests. The environment flag enables the moving X11 child window test. Run `blood lint` separately. Two [inherited warnings](postmortem/2026-12-24-bvid-verification.md) currently cause exit 1.

## Player

**Action** — Run `./bvid --version` and `scripts/smoke play ./bvid`.

**Expected** — bvid 0.1.0 and eight passing checks covering quit, terminal restoration, title, pause, version, invalid arguments, a missing file and playback to completion.

## Copies

**Action** — Run `./bvid copies --plain --dry-run fixtures`.

**Expected** — For a fresh fixture directory, four clips need no copy and zero fail. No output videos are written.

The measurement scripts use real displays and may change compositor state. Keep them out of these checks.
