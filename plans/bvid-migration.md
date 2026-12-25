# Move development to bvid

The new checkout should build and run bvid from the terminal, preserve the open playback work and leave the source checkout unchanged.

## Scope and decisions

The target directory started empty. Source main at `88dd19de8bbf2667d639fe83a0516b116be6ae99` was clean and had no remote. Start fresh on main so old session records, private clip names and local branches stay behind. The binary and app package already use bvid. Keep the existing CLI, Blood 0.0.22 lock, library names, executable modes and MIT license. Preserve the card plan and benchmark history. No new player features, real clips, display changes, installation or remote creation.

## Steps

- [x] Inspect the original handoff, package definitions and local state.
- [x] Import tracked source, scripts, tests and planning material. Check content and modes against the source.
- [x] Document the current build, continuation point and remaining performance risks.
- [x] Build from the new root and verify generated playback, CLI identity and the test suite.
- [x] Review the staged snapshot and record delivery evidence.

## Checks and rollback

An empty target has no executable. Verify the imported source against the original Git tree, then follow the README from this directory. Expect bvid 0.1.0, passing unit and playback checks and no old checkout dependency. Preserve the original checkout for rollback. Its history remains available there. Keep generated media, local references, compiler state and session records out of version control.

## Evidence and review

Milestone — `chore: import the video player as bvid` on local main. No upstream configured. The original checkout stayed clean. Independent review confirmed six claims and left real-screen performance open.

| Check | Expected and observed |
|---|---|
| Compare `git ls-tree -r 88dd19d` in the source with the staged tree | 40 identical blobs and modes, including all code, tests, scripts and the lockfile. Updated ignore rules and plan. The old session record stayed behind. |
| `blood pkg fetch --frozen`, `blood check`, `blood build bvid.main -o bvid` and `blood build bvbench.main -o .blood/bvbench` | Six dependencies verified, type check and both builds exited 0. Moved the benchmark into .swarm for scripts/measure-pool. |
| `BVID_TEST_X11=1 xvfb-run -a blood test` | Exit 0, 153 passed, zero failures or skips. |
| [Manual checks](../docs/smoke-tests.md) from a fresh archive in fish | Version bvid 0.1.0, 8 smoke checks passed, 4 clips needed no copy. All exited 0 without local .ref links or prebuilt binaries. |
| `blood lint` | Expected 0, observed 1. Two [existing warnings](../docs/postmortem/2026-12-24-bvid-verification.md) remain. |
| `git diff --cached --check` and staged file review | Exit 0. No real media, generated files, session IDs or old project paths staged. |

Next, diagnose the intermittent fullscreen exit on an approved real-display run. Keep the startup and drop-rate targets open until measured. The migration made no change to rendering.
