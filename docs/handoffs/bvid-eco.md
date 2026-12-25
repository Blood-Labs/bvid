# bvid fullscreen investigation

## Launch this session

OpenCode CLI in fish, working directory `~/coding/bvid`. The local launch block in `.harness/bvid/progress.md` holds both session IDs and the exact resume commands. Resume **bvid eco lead**. It owns the conversation and delegates to **bvid exit review**. Both use `opendesign/deepseek-v4.1-flash-eco`.

## Goal and Done Criteria

Find out why fullscreen playback sometimes stops early before changing the renderer.

- DC1 — One eco lead delegates to one eco worker and checks the result.
- DC2 — Establish how normal playback and file errors exit on generated inputs.
- DC3 — Identify the cause on the affected hardware and verify stable 4K60 playback, at most 1% dropped frames and a first frame within 500 ms.

## Constraints

Keep originals read-only. Keep real clip names, paths, frames and logs out of Git and worker prompts. Use generated fixtures and Xvfb. Get explicit approval before using real screens or changing the desktop. Disable personal mpv scripts during tests. No remote is configured.

## Decisions

Reuse the same worker serially. The lead scopes each task, checks the diff and repeats the checks. Keep the existing Vulkan and libmpv settings during diagnosis.

## Current State

Review started on local main `57e9b58`; main is unchanged. Tonight's work is on `night/2026-12-24-exit-reason` (local commit `9a54eee`, no remote). File playback and copies work. The saver, wallpaper, GUI and desktop integration remain pending. Two pre-existing lint warnings remain.

## Evidence and Failed Attempts

- DC1 — met. The worker traced the exits. The lead checked [the event loop](../../app/play.blood#L84) and [native events](../../native/player.blood#L72). A failed terminal flush or negative poll breaks the loop without setting the failure flag. Either can return 0 if no earlier failure occurred. Shutdown preserves prior errors. Exit status alone cannot identify the exit path.
- DC2 — met for fixtures, and now extended. Virtual fullscreen exited 0 directly and through a pseudo-terminal; a missing fixture exited 1 both ways using `script -e`. [The event loop](../../app/play.blood#L42) now carries mpv's end-file reason and returns 0 normal, 1 file failure, 2 usage, 3 mpv start, 4 mpv stopped before files finished, 5 terminal flush, 6 terminal poll. Quit counts as normal with files pending. `BVID_EXIT_REASON=1` prints one path-free `bvid: exit N: reason` line.
- Verification — 160 tests in Xvfb (fresh, no cached verdicts), 11 smoke checks, `blood check` and build clean, lint at the same two pre-existing warnings. Direct and PTY runs agree on 0 and 1.
- DC3 — open. [Previous measurements](../../plans/bvid.md#progress) include three unexpected quits, high-load drops and slow startup. Virtual runs bypass Vulkan and the real compositor, so they cannot establish the cause. Codes 4, 5 and 6 are unit-tested but not forced end to end.

## Artifacts

[Build](../../README.md) · [Smoke checks](../smoke-tests.md) · [Migration evidence](../../plans/bvid-migration.md)

## Blockers

A real fullscreen reproduction needs display access and private diagnostics. No fresh hardware measurements exist, and tonight used no real screen.

## Ordered Next Actions

1. **Owner** — Kevin, after explicit approval. **Action** — One real-screen run: `scripts/diagnose-quit --fullscreen -- <private clip>`. It replaces personal mpv config with a log-only `MPV_HOME`; keep the stdout, exit code and log private, and give the lead only code and reason. **Expected** — The exit code and reason the quit produces. **Stop if** — Adding a screen test needs a decision you have not given.
2. **Owner** — Eco lead on resume. **Action** — Read the private code/reason only, update DC3, and check the 1% drop and 500 ms startup targets separately. **Expected** — A named cause or a narrowed suspect. **Stop if** — Evidence stays ambiguous; then instrument further before any renderer change.
3. **Owner** — Eco lead. **Action** — Keep `scripts/smoke play ./bvid` and the 160-test Xvfb run green on every change. **Expected** — Normal play still exits 0 with empty stderr. **Stop if** — A check fails.
