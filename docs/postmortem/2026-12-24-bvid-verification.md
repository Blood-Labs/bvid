# bvid migration checks stopped at lint

Run the workspace tests separately from lint to verify the imported player. The migration preserved the original runtime and tests.

## What happened

The player and benchmark built. The first validation chain stopped after type checking because Blood 0.0.22 lint returned 1. No tests ran in that invocation. A separate probe placed --plain before copies and exited 2.

## Diagnosis

The incident index searches for “blood lint empty_catch_swallow conditional_assert”, “blood lint” and “bvid copies unknown flag” found no applicable precedent or registered fix. Direct comparison confirmed the native sources match the original checkout.

- `native/player.blood:57` returns an empty string for malformed property text. Blood flags this as `empty_catch_swallow`.
- `native/screen_tests.blood` guards its assertion with BVID_TEST_X11. Blood flags this as `conditional_assert`.
- The first argument selects the command in `core/cli.blood`. Putting --plain first selects playback.

## Resolution and limits

`BVID_TEST_X11=1 xvfb-run -a blood test` passed 153 tests with no skips, including the window test. `scripts/smoke play ./bvid` passed eight checks. `./bvid copies --plain --dry-run fixtures` scanned four clips with zero failures. All three commands exited 0.

The [smoke checks](../smoke-tests.md) now separate test execution from lint and show the required command order. Lint still exits 1. Review malformed property handling and explicit test skipping in a separate change before making lint a prerequisite for playback tests.

## Follow-up (2026-12-25)

Both warnings are fixed in a separate change, as asked:
- `Player.get` returns `.None` for malformed property text instead of an empty string, and releases the mpv string first.
- The X11 window test asserts the branch it takes, so a run without `BVID_TEST_X11` also checks something.

`blood lint` now exits 0, and `scripts/check native/player.blood 2` passes with 5 tests, so the worker done-check is valid again.
