# bvid fullscreen run ends in SIGSEGV after Vulkan runs out of memory

The first approved real-screen diagnostic ran four times. Three exited 0 with
`bvid: exit 0: normal` (1,940–2,077 mpv log lines). The fourth died with exit -11,
no `bvid: exit N:` line and an 870-line log that ends in a Vulkan allocation
failure. This is the first named candidate for the fullscreen quit bug (DC3).

## What happened

- Command: `scripts/diagnose-quit --fullscreen -- <4K clip>` on the real screen
  (throwaway `MPV_HOME`, log only, no personal config or scripts).
- Runs 1–3: exit 0, `bvid: exit 0: normal`, 2,077 / 1,940 / 1,940 log lines.
- Run 4 (`--keep`): `exit=-11` (SIGSEGV), `reason=` empty, 870 log lines.
- Clip: 3840x2160, `yuv420p10le`, 59.95 fps, 7.27 s. Generated camera-style MOV.
- GPU at check time: 6137 MiB used of 8192 MiB (Chrome and desktop resident).

## Evidence

The log names the failing owner, not bvid's exit path:

```
[0.828][e][vo/gpu-next/libplacebo] Allocation of size   63M failed: VK_ERROR_OUT_OF_DEVICE_MEMORY!
[0.962][e][vo/gpu-next/libplacebo] No slab to serve request for   15M bytes (with alignment 0x400) in pool 0!
[0.963][e][vo/gpu-next/cuda] cuda_ext_vk_init failed
```

libplacebo prints its own backtrace into the log; the deepest frames are
`libplacebo.so.338` and `libmpv.so.2` during `pl_queue_update`. The process then
receives SIGSEGV inside libmpv/libplacebo instead of returning an error event to
bvid. No `bvid: exit N:` line is printed because bvid never regains control.

Kernel buffer and `coredumpctl` are unavailable here (`dmesg` needs root and
`coredumpctl` is not installed), so there is no core dump to inspect.

## Diagnosis

Vulkan needs a 63 MiB slab that the device cannot supply with about 2 GiB free,
and mpv 0.37.0/libplacebo v6.338.2 crash instead of failing cleanly. bvid is not
the owner of this failure: its option set (Vulkan output, NVDEC, one 4K10-bit
fullscreen window) is within the plan's memory budget, but the machine was
already near the GPU ceiling. Clean vs crash across four runs matches free
VRAM changing between runs.

This is consistent with the plan's earlier risk note that GPU memory is the
likeliest failure, and with the three recorded fullscreen quits before tonight.

## Lookup record

- Queries: "VK_ERROR_OUT_OF_DEVICE_MEMORY libplacebo segfault" and
  "bvid fullscreen quit" against the postmortem index.
- Results: no applicable precedent (audio-codec and browser-visibility entries
  only). No registered permanent fix matched.
- Applicability: fresh incident; reproducer below is the first real-screen
  evidence.

## Current status

Open. DC3 cause is now a named candidate (Vulkan VRAM exhaustion) rather than an
unknown quit. No renderer change is made yet: the plan froze the renderer until a
cause was named, and this run names one.

## Attempt 2 — clean, and the free-VRAM theory weakened (2026-12-25, 22:26)

The same reproducer ran once more on the real screen after the check showed
**6769 of 8192 MiB used** (1423 MiB free — less free memory than at the crash):

- `exit=0`, `bvid: exit 0: normal`, 1939 log lines.
- Log ends in `EOF code: 1`, `Run command: quit, code="0"`, `vo/gpu-next/x11 uninit`.
- Zero `VK_ERROR_OUT_OF_DEVICE_MEMORY` lines.

So low free VRAM by itself does not explain the crash: one SIGSEGV in five runs,
with the crash run holding *more* free memory than the clean run. Transient
allocation pressure, driver heap fragmentation or another process grabbing VRAM
at the wrong moment remain possible. The missing measurement is GPU memory
sampled *during* the run, not after it.

## Next steps (in order, each needs a decision where it changes behaviour)

1. Reproduce with the machine idle and confirm the GPU figure at crash time
   (rerun `--fullscreen --keep` after `nvidia-smi` shows more free VRAM).
2. Test a lower-VRAM output as a fallback (`vo=gpu` / OpenGL) on the same clip
   and screen; it may avoid the 63 MiB slab. Renderer change, needs approval.
3. Make bvid fail with a reason instead of dying silently: pre-flight free-VRAM
   check, or map mpv's allocation failure to a named exit code. Choose the code
   together with the exit-policy decision (M2); codes 0–3 are frozen.
4. Report the libmpv OOM segfault upstream; it affects any Vulkan app near the
   ceiling, not only bvid.

## Reproducer

```fish
nvidia-smi --query-gpu=memory.used,memory.total --format=csv
scripts/diagnose-quit --fullscreen --keep -- <4K10bit clip>
```

A crash shows `exit=-11`, an empty `reason=`, and `VK_ERROR_OUT_OF_DEVICE_MEMORY`
near the end of the kept log. A clean run shows `exit=0` and about 2,000 log
lines. The kept log contains the clip path; do not commit it.
