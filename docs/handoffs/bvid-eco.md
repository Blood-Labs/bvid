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

Local main at the start of review was `57e9b58`. File playback and copies work. The saver, wallpaper, GUI and desktop integration remain pending. Two pre-existing lint warnings remain.

## Evidence and Failed Attempts

- DC1 — met. The worker traced the exits. The lead checked [the event loop](../../app/play.blood#L84) and [native events](../../native/player.blood#L72). A failed terminal flush or negative poll breaks the loop without setting the failure flag. Either can return 0 if no earlier failure occurred. Shutdown preserves prior errors. Exit status alone cannot identify the exit path.
- DC2 — met for fixtures. Virtual fullscreen exited 0 both directly and through a pseudo-terminal. A missing fixture exited 1 both directly and in a pseudo-terminal using `script -e`, which propagates the child status.
- DC3 — open. [Previous measurements](../../plans/bvid.md#progress) include three unexpected quits, high-load drops and slow startup. Both two-second virtual tests bypass Vulkan. Only the pseudo-terminal run exercises the controls loop. It cannot establish the cause.

## Artifacts

[Build](../../README.md) · [Smoke checks](../smoke-tests.md) · [Migration evidence](../../plans/bvid-migration.md)

## Blockers

A real fullscreen reproduction needs display access and private diagnostics. No fresh hardware measurements exist.

## Ordered Next Actions

1. **Owner** — Eco lead. **Action** — Run `timeout 12s xvfb-run -a env BVID_VO=x11 ./bvid --fullscreen fixtures/wide8.mp4 </dev/null`. **Expected** — Exit 0. **Stop if** — The baseline fails or the binary is missing.
2. **Owner** — Same eco worker on the next implementation request. **Action** — Start with a failing diagnostic test in `scripts/smoke` for the terminal path. Distinguish mpv shutdown, flush failure and poll failure in `app/play.blood` without logging paths. **Expected** — An opt-in reason for each exit with normal playback unchanged. **Stop if** — Reproduction requires a real display or additional scope.
3. **Owner** — Eco lead. **Action** — Inspect the changes and repeat `scripts/smoke play ./bvid` with a fresh build. **Expected** — Existing checks and new diagnostic cases pass. **Stop if** — A check fails or evidence is inconclusive.
