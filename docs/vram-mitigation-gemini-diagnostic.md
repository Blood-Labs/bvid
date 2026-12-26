# bvid Vulkan OOM mitigation — one decision for the web AI

Paste this file as the prompt and attach the other files in the same directory, in the order listed. Keep the chat focused on the single decision below.

## Question

Which mitigation should **bvid** ship for a reproducible-ish Vulkan out-of-memory crash (SIGSEGV inside libmpv/libplacebo), and at what free-VRAM floor?

The candidate plan under review proposes one of:

- **A — OpenGL fallback:** when `nvidia-smi` free VRAM is below a floor (default 2560 MiB), use `vo=gpu` + `gpu-api=opengl` + `hwdec=nvdec` instead of `vo=gpu-next` + Vulkan.
- **B — named refusal:** exit 7 (`insufficient GPU memory`) before opening mpv.
- **C — instrument first:** add before/after VRAM reporting to `scripts/diagnose-quit`, sample VRAM during 5 real-screen runs, then choose A or B from measurements.

The plan is written for Option A. We question whether a *total free VRAM* threshold is the right predictor at all, because the one crash happened after the machine reported ~2055 MiB free, while a clean run was measured at ~1423 MiB free (both figures taken around, not during, the run).

## Constraints

- Linux, one NVIDIA GTX 1070, 8192 MiB, 3× 4K displays, i3 + Chrome usually resident. 1.4–2.2 GiB free is normal.
- The test clip is 3840×2160, 10-bit, 59.95 fps, 7.27 s. Fullscreen playback only.
- Exit codes 0–3 are frozen and already shipped; 4–6 are new defaults for previously silent failure paths. A new code 7 would extend that contract.
- Renderer changes are frozen until this decision. Autonomous worker cards and CI must never touch a real display or personal media.
- The fix must remain cheap to disable at runtime (`BVID_MIN_VRAM_MIB=0` in the plan).
- Do not redesign the product (no toolkit, no new player windowing model, no six-player saver work here).
- Workers run unit tests only; every real-screen run is manual by the owner.

## Current setup (measured 2026-12-25 22:37 America/New_York)

| Item | Value |
|---|---|
| GPU | GeForce GTX 1070, 8192 MiB total |
| VRAM readings (around, not during, playback) | 22:26: 6769 used / 1423 free; 22:37: 5904 / 2195; 22:39: 6433 / 1665; crash-day check: 6137 / 2055 |
| mpv | 0.37.0 (Ubuntu package) |
| libplacebo | v6.338.2, `libplacebo338` |
| Vulkan heaps reported in a clean log | heap 0 device-local 8192M, heap 1 host 47G, heap 2 device-local 246M |
| App | bvid, Blood 0.0.22; `app/play.blood` 12 tests; workspace 170 tests (floor 168); `scripts/gauntlet` 6/6 green |
| Crash signature | `Allocation of size 63M failed: VK_ERROR_OUT_OF_DEVICE_MEMORY!`, then `No slab to serve request for 15M ...`, then `cuda_ext_vk_init failed`, then SIGSEGV (exit −11), no exit-reason line |
| Clean signature | `EOF code: 1`, `Run command: quit, code="0"`, `vo/gpu-next/x11 uninit` |
| Run history | 4 diagnostic sessions: 3× exit 0 (1940–2077 log lines), 1× exit −11 (870 lines). One later clean run: exit 0, 1939 lines, 0 OOM lines |

## Files to attach for context

Ordered set (copy from the temporary attachment directory):

1. `01-vram-oom-prompt.md` — this prompt (file 01, paste this one)
2. `02-antigravity-vram-oom-plan.md` — the plan under review, Option A written out
3. `03-bvid-vram-crash-postmortem.md` — the incident record, evidence and the five-run history
4. `04-bvid-dc3-excerpt.md` — the project plan's DC3 section and next-step paragraph
5. `05-bvid-play.blood.txt` — current player options and `run_play` (the file a guard edits)
6. `06-bvid-copies.blood.txt` — shared `bvid`-namespace helpers (`say`, `MARK_WARN`, `tool`, `exec`, `first_number`)
7. `07-bvid-diagnose-quit.py.txt` — the Python diagnostic the instrumentation card extends
8. `08-gpu-snapshot-2026-12-25.txt` — dated GPU/version snapshot and accepted checks
9. `09-checks-baseline.txt` — baseline test/gauntlet output

Attachment directory: `/tmp/web-handoff-vram-RPtsMy` (all 9 files, keep them together; nothing outside this set is needed).

## What to calculate

1. Is a free-VRAM threshold defensible as the predictor for a 63 MiB libplacebo slab allocation failure, given a crash at ~2055 MiB free and a clean run at ~1423 MiB free? Cite the mechanism, not vendor memory.
2. The smallest useful measurement set that could falsify the threshold model, with concrete commands and sample counts.
3. If A is chosen: a floor value from the evidence, and whether the runtime override is appropriate.
4. If a new exit code is needed, which code and reason text fit the existing 0–6 contract.
5. Failure modes of each option that the postmortem did not list, especially mid-run VRAM spikes and driver heap fragmentation (heap 2 = 246 MiB is also device-local).

## Ask

1. Pick **A**, **B**, or **C** as the next shipped step, with one sentence of justification.
2. If **A**: name the floor and what the fallback warning must say.
3. If **B**: name the exit code and reason string, or state why the existing codes cannot cover it.
4. If **C**: specify the exact measurements and sample counts that would make A or B decidable.
5. Verify current mpv 0.37 / libplacebo 6.338 Vulkan OOM behavior on the web, citing URLs and the date read; mark anything unverified instead of filling it from memory.
6. Which single measured number would have to be wrong for your recommendation to change?

## Answer format

- One decision, then at most 8 short bullets.
- Quote only the log lines that decide the case.
- No invented numbers, no vendor plan or price claims.
