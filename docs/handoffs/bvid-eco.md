# Handoff: bvid fullscreen exit diagnosis

## Launch this session
- Agent/harness: OpenCode CLI in fish
- Session id: ses_d54e699aaffeBy4TSDD00ytzO8
- Working directory: /home/kevin/coding/bvid
- Resume: `opencode -s ses_d54e699aaffeBy4TSDD00ytzO8`
- Worker (reuse only, pass `-s`): `ses_d54e682daffeLVV0BVVzYJvdZ3`

## Goal and Done Criteria
Goal: find why fullscreen playback sometimes stops early before changing the renderer.
- DC1 met — one eco lead delegates to one eco worker and checks every result.
- DC2 met — normal playback, file errors, usage errors and the three failure stops (4, 5, 6) are all forced end to end on generated inputs.
- DC3 open — the cause on the affected hardware, plus stable 4K60 at ≤1% drops and first frame ≤500 ms.

## Constraints
- No real screens, personal media, compositor changes or publishing without explicit approval.
- Keep clip names, paths, frames and logs out of Git and worker prompts.
- One existing worker session, serial cards; no fresh sessions.
- Work only on `night/2026-12-24-exit-reason`; no remote, never push main.
- Renderer frozen until a cause is named.

## Decisions
- Exit codes 0-3 unchanged; 4-6 are new for previously silent paths.
- Quit counts as normal even with files pending.
- `BVID_EXIT_REASON` adds one path-free line; codes 4-6 print it always.
- `scripts/diagnose-quit` replaces personal config with a log-only `MPV_HOME`.

## Current State
- Branch `night/2026-12-24-exit-reason`, local commits `9a54eee`, `217860c`, `09db5dc`, `7c3353b`, `9c3d771`, `e1cb8f0`, `76991d2`, `26237cf`; tree clean.
- `scripts/gauntlet` → `6/6 green`: build, check, zero-warning lint, 162 tests, 11 play smoke, 4 exit smoke.
- Codes 4, 5 and 6 are forced end to end without a real screen; lint is clean; startup overhead is measured at ~0 ms.

## Evidence and Failed Attempts
- DC1 — met — four serial worker cards, each diff reviewed by the lead; a fresh verifier passed `scripts/smoke-exits` 5/5 and found no safety defect.
- DC2 — met — direct and PTY runs exit 0/1; multi-file q exits 0; `scripts/smoke-exits` forces 4, 5 and 6 under Xvfb and closed pseudo-terminals (8/8 then 10/10 repeated runs).
- DC3 — open — no real screen was used; virtual runs bypass Vulkan and the compositor.
- Failure: multi-file q classified as 4 — attempts 1 — fixed with a quit flag and a 3-clip smoke check; no retry needed.
- Failure: `smoke-exits` cleared the playlist before bvid queued the files (1 flake in 8) — fixed by waiting for `time-pos > 0.1`; 10/10 after.
- Constraint slip: one worker check used the ambient `DISPLAY=:1` for a two-second generated fixture; one window opened, nothing changed, and it was not repeated.
- Config precedence: an empty home with no display exits 1; `vo=null` in `mpv.conf` exits 0, so config overrides bvid's options. Kevin's conf has no `vo=`/`profile=` line, so it cannot undo Vulkan; `play-count.lua` never loads in tests.
- Startup: `scripts/measure-startup --runs 10` on one Xvfb gives mpv 192 ms vs bvid 193 ms median, so bvid adds nothing measurable; the 0.8–3.7 s real startup is the output path.

## Artifacts
- [Plan progress](../../plans/bvid.md#progress): measurements and the next step.
- [Smoke checks](../smoke-tests.md): gauntlet, 11 play checks, 4 exit checks and the approval-gated diagnostic.
- [Diagnostic wrapper](../../scripts/diagnose-quit): one private-log run.
- [Gauntlet](../../scripts/gauntlet), [exit forcing](../../scripts/smoke-exits), [startup comparison](../../scripts/measure-startup).
- [Exit mapping](../../app/play.blood#L42) and [end reasons](../../native/player.blood#L19).

## Blockers
- M1 — approval for one real-screen run is required; everything else is done.
- M2 — exit-code policy is suspected only and blocks nothing.

## Ordered Next Actions
1. Owner: Kevin — Action: `scripts/diagnose-quit --fullscreen -- <private clip>` on the real screen with an idle machine — Expected: the exit code and `bvid: exit N: reason` — Stop if: approval is not given.
2. Owner: Eco lead on resume — Action: reopen with `opencode -s ses_d54e699aaffeBy4TSDD00ytzO8`, take only the code and reason, update DC3 and `plans/bvid.md` — Expected: a named cause or a narrowed suspect — Stop if: evidence stays ambiguous.
3. Owner: Eco lead — Action: `scripts/gauntlet` on every change — Expected: `6/6 green` — Stop if: any check fails.

