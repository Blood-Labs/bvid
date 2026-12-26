# Check bvid with generated clips

Build bvid using the [README](../README.md), then generate four small clips and exercise the player on a virtual display. Run from the project root with the same Blood environment. These checks need Python 3, Xvfb and xauth.

## Gauntlet

**Action** — Run `scripts/gauntlet`.

**Expected** — `gauntlet: 6/6 green` in about 20 s: build, type check, zero-warning lint, 170 tests (floor 168), the play smoke checks and the exit-path smoke checks. It unsets `DISPLAY` and `BVID_VO`, so no step reaches a real screen, and it exits 0 only when every step passes.

## Workspace

**Action** — Run `scripts/fixtures`, then `blood check` and `BVID_TEST_X11=1 xvfb-run -a blood test`.

**Expected** — Four fixture names, a successful type check and zero failed tests. The environment flag enables the moving X11 child window test. Run `blood lint` separately; it exits 0, and the two [inherited warnings](postmortem/2026-12-24-bvid-verification.md) are fixed.

## Player

**Action** — Run `./bvid --version` and `scripts/smoke play ./bvid`.

**Expected** — bvid 0.1.0 and eleven passing checks covering quit (single and multi-file), terminal restoration, title, pause, version, invalid arguments, a missing file, playback to completion and two `BVID_EXIT_REASON=1` lines: one `bvid: exit 0:` for a normal run and one `bvid: exit 1:` without the clip path.

## Fullscreen diagnostic (needs approval)

**Action** — With Kevin's explicit approval, run `scripts/diagnose-quit --fullscreen -- <private clip>` on the real screen. It runs bvid once with a throwaway `MPV_HOME` (a log file only, no personal config or scripts) and prints the exit code, the `bvid: exit N:` reason and the log line count. Add `--keep` to keep the log. `BVID_VO` makes bvid disable its config, so expect `logLines=0` in virtual runs and a populated log only on the real run.

**Expected** — `exit=0` and `reason=bvid: exit 0: normal` for a complete run; 4, 5 or 6 name an early stop. `exit=-11` with an empty `reason` is the known Vulkan out-of-memory crash ([postmortem](postmortem/2026-12-25-bvid-fullscreen-vram-crash.md)); the kept log ends in `VK_ERROR_OUT_OF_DEVICE_MEMORY`. Keep the clip name and the log private; never paste either.

## Exit paths (virtual display)

**Action** — Run `scripts/smoke-exits ./bvid`.

**Expected** — Four passing checks, about 5 s. Exit 4 when an isolated `MPV_HOME` under Xvfb opens an IPC socket, playback starts and the playlist is emptied with files still queued; exit 5 when only the output terminal closes; exit 6 when one closed terminal makes the next poll fail; and no clip path in the exit-4 output. Codes 4–6 print their reason line without `BVID_EXIT_REASON`.

## Copies

**Action** — Run `./bvid copies --plain --dry-run fixtures`.

**Expected** — For a fresh fixture directory, four clips need no copy and zero fail. No output videos are written.

The real-display measurement scripts (`scripts/measure`, `scripts/measure-pool`) use real displays and may change compositor state. Keep them out of these checks. `scripts/measure-startup` is virtual-only: it starts its own Xvfb, compares bvid with plain mpv and writes nothing.
