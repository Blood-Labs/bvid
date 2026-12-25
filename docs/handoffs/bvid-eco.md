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
- DC2 met — normal playback and file errors exit as specified on generated inputs.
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
- Branch `night/2026-12-24-exit-reason`, local commits `9a54eee`, `217860c`, `09db5dc`; tree clean.
- Build and `blood check` green; 160/160 tests fresh in Xvfb; 11/11 smoke; lint has the same 2 pre-existing warnings.

## Evidence and Failed Attempts
- DC1 — met — four serial worker cards, each diff reviewed by the lead.
- DC2 — met — direct and PTY runs exit 0/1; multi-file q exits 0; codes 4-6 unit-tested.
- DC3 — open — no real screen was used; virtual runs bypass Vulkan and the compositor.
- Failure: multi-file q classified as 4 — attempts 1 — fixed with a quit flag and a 3-clip smoke check; no retry needed.
- Constraint slip: one worker check used the ambient `DISPLAY=:1` for a two-second generated fixture; one window opened, nothing changed, and it was not repeated.

## Artifacts
- [Plan progress](../../plans/bvid.md#progress): measurements and the next step.
- [Smoke checks](../smoke-tests.md): 11 checks and the approval-gated diagnostic.
- [Diagnostic wrapper](../../scripts/diagnose-quit): one private-log run.
- [Exit mapping](../../app/play.blood#L42) and [end reasons](../../native/player.blood#L19).

## Blockers
- M1 — approval for one real-screen run is required; everything else is done.
- M2 — exit-code policy is suspected only and blocks nothing.

## Ordered Next Actions
1. Owner: Kevin — Action: `scripts/diagnose-quit --fullscreen -- <private clip>` on the real screen with an idle machine — Expected: the exit code and `bvid: exit N: reason` — Stop if: approval is not given.
2. Owner: Eco lead on resume — Action: reopen with `opencode -s ses_d54e699aaffeBy4TSDD00ytzO8`, take only the code and reason, update DC3 and `plans/bvid.md` — Expected: a named cause or a narrowed suspect — Stop if: evidence stays ambiguous.
3. Owner: Eco lead — Action: `BVID_TEST_X11=1 xvfb-run -a blood test` and `scripts/smoke play ./bvid` on every change — Expected: 160 tests and 11 smoke checks pass — Stop if: any check fails.
