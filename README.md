# bvid

**A native Linux video player that keeps 4K60 on the graphics card, then gives you the controls in your terminal.**

[Day-to-day use](#day-to-day-use) · [Build](#build-from-source) · [Verify](#verify) · [Plan](plans/bvid.md) · [Manual checks](docs/smoke-tests.md)

![bvid playing a fixture on a virtual display: playback controls in xterm, the picture in bvid's own mpv window](assets/bvid-terminal-and-window.png)

*Captured on a virtual X display, so the decoder line reads `processor decoding`; on the real screen
bvid requests Vulkan output and NVDEC. The clip is a generated FFmpeg fixture, not personal media.*

bvid is a video player written in Blood, a compiled systems language, on top of libmpv. It opened its own
GPU window, decodes with NVIDIA's hardware decoder and draws with Vulkan, so 4K60 camera footage
plays without dropping frames. Your terminal shows the title, play state, seek bar, volume, speed,
decoder and dropped-frame count while the picture stays in a real window. It also makes smaller
copies of oversized clips for side screens, and is being extended into a moving wallpaper and a
three-screen screensaver.

It exists because the usual stack fails quietly: plain `mpv.conf` on this machine had no `hwdec`
line, so a 4K60 clip ran at 19 fps on the processor while the graphics card's decoder managed
155 fps on the same file. The GTK screensaver had the opposite problem: it decoded on the card,
then copied every frame back through normal memory to draw it. bvid removes both detours.

Worth a look if you care about native Linux tooling, hand-written language bindings, performance
work backed by numbers, or test discipline that names every way a process can stop.

## Tech Stack And Why Chosen

| Layer | Where it lives | Why this choice |
|---|---|---|
| **Blood 0.0.25** | `workspace.blood`, `app/`, `core/`, `native/` | Typed, compiled, no runtime and no garbage collector. Small native binaries and a package format where every dependency is pinned in `package.lock`. |
| **libmpv** through hand-written bindings | `native/player.blood` | mpv already solves containers, subtitles and audio tracks. Binding only the events and properties bvid uses keeps the player small and puts bvid in charge of the window and the exit path. |
| **Vulkan (`gpu-next`) + NVDEC** | `app/play.blood` | Measured on this machine: the default OpenGL output stalled up to 72 ms per frame at 4K60, Vulkan stayed under 3 ms. `hwdec=nvdec` keeps decoded frames in graphics memory instead of RAM. |
| **X11 / Xlib + Xfixes** | `native/screen.blood` | bvid creates and moves its own windows, one per screen, without a toolkit. Xlib ends the process on an error from *any* window, so the bindings only touch windows bvid made. |
| **Terminal TUI packages** | `app/view.blood`, vendored Blood packages | Controls are painted ten times a second and the terminal is restored on every exit path, including the failure ones. |
| **Python 3 checks** | `scripts/gauntlet`, `scripts/smoke`, `scripts/smoke-exits` | Real end-to-end runs: a pseudo-terminal for the controls, Xvfb for the window. No real screen, no personal media, no mocking of the player. |
| **FFmpeg / FFprobe + `hevc_nvenc`** | `core/copies.blood`, `app/copies.blood` | Deciding which clips need a side-screen copy, and making it with one GPU encode, is plain rules plus one subprocess. |

## What it does today

| Command | Behaviour |
|---|---|
| `bvid FILE...` | Plays in its own window with controls in the terminal. Space pauses, arrows seek, `q` quits. |
| `bvid --kitty FILE` | Plays a smaller picture inside the terminal. |
| `bvid --fullscreen FILE` | Starts fullscreen. |
| `bvid copies DIR...` | Makes smaller copies of oversized 4K clips for side screens; originals are never modified. |

`bvid wall`, `bvid saver` and `bvid --gui` are parsed and refused with exit 3 until their cards
land. The [project plan](plans/bvid.md) lists the remaining work and the measurements behind each
target.

## Exit codes are a contract

A media player that disappears without telling you why is hard to operate. Every stop has a named
reason, so a tracker script or the next bug report says what happened:

| Code | Meaning |
|---|---|
| 0 | normal end |
| 1 | a file failed |
| 2 | bad arguments |
| 3 | mpv could not start |
| 4 | mpv stopped before the files finished |
| 5 | terminal flush failed |
| 6 | terminal poll failed |

Codes 4–6 print `bvid: exit N: reason` without any file path. `BVID_EXIT_REASON=1` prints the same
line for every exit, and `scripts/smoke-exits` forces 4, 5 and 6 on a virtual display with an IPC
socket and closed pseudo-terminals, so the failure paths are tested, not assumed.
`scripts/diagnose-quit --fullscreen -- <clip>` runs one real session with a throwaway `MPV_HOME`
and keeps the clip name and log private.

![A real CLI transcript: version, a copies dry run, a missing file exiting 1, and bvid's help text](assets/bvid-cli-transcript.png)

*Every line above came from running the built binary; nothing in the image is retyped.*

## Build from source

Linux with Clang, LLD 19 or newer, `libmpv.so.2`, X11 and Xfixes development libraries.
`scripts/fixtures` needs FFmpeg with libx265; the copy pipeline needs `ffprobe`. Examples use fish:

```fish
set -gx PATH "$HOME/.blood/bin" $PATH
set -gx BLOOD_CC "$PWD/scripts/cc"
set -gx BLOOD_TOOLCHAIN 0.0.25
blood pkg fetch --frozen
blood build bvid.main -o bvid
./bvid --version
```

The workspace pins Blood 0.0.25. A newer Blood install refuses that pin unless
`BLOOD_TOOLCHAIN=0.0.25` is set, which the lines above do; remove that line only after raising the pin.

## Day-to-day use

```fish
scripts/fixtures
./bvid fixtures/wide8.mp4
./bvid copies --dry-run fixtures
```

`scripts/fixtures` writes four small generated clips; none of your media is read. Normal window
playback loads your mpv settings and requests Vulkan plus NVDEC. `BVID_VO=null` (or any output
name) replaces the output for a run that needs no graphics card and ignores personal config.

| Flag | Effect |
|---|---|
| `--kitty` | Draw a smaller picture inside the terminal instead of a window |
| `--fullscreen` | Start in fullscreen |
| `--gui` | Parsed and refused with exit 3; not built yet |
| `--plain` | Messages without symbols |
| `--` | Stop flag parsing, so every later word is a file |
| `--help`, `--version` | Print usage or the version |
| `copies --dry-run` | Print what would be made, change nothing |
| `copies --limit N` | Cap the number of clips |

Neither command has other options.

## Verify

```fish
scripts/gauntlet
```

Runs build, type check, zero-warning lint, the workspace tests (170, floor 168), the play smoke
suite (11 checks) and the exit-path suite (4 checks) — `gauntlet: 6/6 green` in about 25 seconds.
It unsets `DISPLAY`, `WAYLAND_DISPLAY` and `BVID_VO`, so no step can reach a real screen. It also
inherits `BLOOD_TOOLCHAIN=0.0.25` from the build step; without it a newer Blood refuses the pin.

The [manual checks](docs/smoke-tests.md) list each step and its expected output. The player tests
cover a path with a space, a quote and `#`, a missing file, multi-file quit, terminal restoration
and the X11 window geometry branch. `scripts/measure-startup` compares bvid with plain mpv on a
shared virtual display; bvid added nothing measurable there.

## Measured on this machine

| Claim | Measurement |
|---|---|
| CPU decoding was the bottleneck | plain mpv, 4K60 clip: 19 fps on the processor |
| the card can do the work | same clip on NVDEC: 155 fps |
| OpenGL output stalled | up to 72 ms per frame at 4K60 |
| Vulkan output does not | under 3 ms per frame |
| bvid adds no startup cost | 192 ms mpv vs 193 ms bvid, median of 10 virtual runs |

The fullscreen-quit bug on real hardware is still open; the plan records it as DC3 and lists the
one diagnostic run that has to happen on the real screen.

## Repository layout

| Path | Contents |
|---|---|
| `app/` | The player, terminal controls, copies command, entry point |
| `core/` | Argument parsing, clip rules, side-screen decision logic, shared types |
| `native/` | libmpv, locking and X11 bindings written by hand |
| `bench/` | The six-player memory and drop-rate benchmark |
| `scripts/` | Fixtures, gauntlet, smoke suites, startup measurement, worker cards |
| `plans/` | The decision-complete plan, measurements and open work |
| `docs/` | Manual checks, handoffs and a postmortem |

## License

MIT. See [LICENSE](LICENSE).
