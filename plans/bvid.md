# bvid: one Blood video player for the terminal, the wallpaper, the screensaver and Fondly

Workers: read `prompts/bvid-card.md` first. Your card ID is in your launch message.

## Context

4K camera recordings lag today, and the graphics card is not the reason.

- **mpv never uses the card's video decoder.** `mpv.conf` has no `hwdec` line, so mpv decodes on the processor: 19 fps on a 4K60 clip. The card's decoder does 155 fps on the same clip.
- **The screensaver decodes on the card, then copies every frame back through normal memory** to draw it with GTK, and shrinks it to 1080p.

`bvid` is one program written in Blood. It drives libmpv, which decodes and draws entirely on the card:

| Command | Does |
|---|---|
| `bvid FILE...` | Plays in a window, with controls in the terminal |
| `bvid --kitty FILE` | Plays a smaller picture inside the terminal |
| `bvid wall FILE` | Moving wallpaper behind the transparent terminals |
| `bvid saver` | Three videos sliding across three screens |
| `bvid copies DIR...` | Makes smaller copies of 4K clips for the side screens |
| `bvid --gui FILE` | Window with Blood's own `ui` controls (last card) |

**Decided by Kevin**
1. Blood app over libmpv.
2. Smaller copies on the side screens, the original on the 4K screen.
3. A real window by default, inside kitty with a flag.
4. The idle screensaver shows three videos. The photo mix stays as the manual command and the fallback.
5. Fondly opens videos in bvid's own window.
6. Real-clip tests use the 4K recordings in `/mnt/usb-8tb/hevin`, opened for reading only.

**Working directory** — `~/coding/bvid`. See the [build instructions](../README.md) and [migration record](bvid-migration.md). The setup steps below describe the original bootstrap. Screen tests and desktop changes require fresh approval.

## Facts checked on this machine (2026-12-24)

| Claim | Result | Effect on the plan |
|---|---|---|
| "My GTX 1080" | It is a GTX **1070**, 8 GiB, about 4.5 GiB already in use | Memory is the tight limit: bvid may add at most 3 GiB |
| Three 4K60 originals at once | 171 fps total, 180 needed | Just out of reach, so side screens use copies |
| 85-90% of the GPU | That limit is the decoder, a separate block. The 3D part Chrome and i3 use stayed near 21% | Budget: 1,200 million pixels per second, 85% of the 1,418 measured |
| Clips that need a copy | About 26% of 1,659 videos, estimated 425 clips, 65 minutes to encode, at most 22 GB | `/home` has 114 GB free. Nobody waits: clips without a copy are skipped |
| 4K test clips in `/mnt/usb-8tb/hevin` | At least 379 (the scan stopped at its 55 s limit). Nearly all are 60 fps HEVC: 325 portrait, 54 landscape, about half 10-bit HDR | Enough real clips of every kind. Portrait copies are only 1152x648, so 22 GB is a high estimate |
| Copy keeps rotation and HDR tags | Yes with `-noautorotate`, tested on a generated 4K60 10-bit clip | No rotation bookkeeping |
| mpv accepts the decoder | `nvdec-copy` works without a window. Plain `nvdec` needs a real window to test | Checked in `measure` |
| libmpv | `libmpv.so.2` installed, headers are not. Every function needed is exported | Blood declares the functions itself. No `apt install` |
| Blood drawing video in its own `ui` | The Linux functions for it are stubs that return 0 | mpv draws into an X11 child window |
| Terminal controls plus kitty video | With `vo-kitty-use-shm=yes` mpv sends each frame in one `write()` | Both can share the terminal. mpv takes over the resize signal, so bvid must poll the size |
| Fondly's open action | Calls the system default app. No default is set for `.mov`, `.mkv` or `.webm`, and they resolve to **Fondly itself** | Fixed by setting defaults. No Fondly code change |
| Screensaver starts after 300 s without screen movement | A moving wallpaper would reset that forever | The wallpaper pauses after 60 s without input |
| mpv blocks the screensaver by default | `stop-screensaver` defaults to `yes` | Set `no` for wallpaper and saver |
| Eco workers on Blood | In today's ranger-blood run most cards needed review fixes | Eco workers get the pure logic. Claude writes the libmpv, X11 and screen code |

See [Progress](#progress) for the original window, compositor and libmpv measurements.

## Prior art

| Project | License | Borrow | Avoid |
|---|---|---|---|
| mpv / libmpv 0.37 | GPL/LGPL, linked as the system library | All decoding, timing, colour and HDR work | Copying its source |
| `Zolyn/i3-video-wallpaper` | MIT | Idea: window under everything on i3 | Shell wrappers |
| `r00tdaemon/xwinwrap` | None stated | Idea only: unmanaged, click-through window | Its code |
| `ranger-blood` | MIT, Kevin's | `scripts/{card,cc,check,merge-card}`, workspace layout, `blood-tui` lessons | - |
| `linux-config/scripts/media_screensaver` | Kevin's | `Conveyor` timing, `IdleClock`, `gate`, `OrientationStore` | The GTK drawing path |

No Blood video player turned up in a GitHub search.

## Design

**Player.** libmpv opens its own window with class `bvid`. i3 tiles it beside the terminal and `f` makes it fullscreen. It loads your `mpv.conf`, which keeps the `audio-buffer=1.0` static fix. mpv's on-screen controls give you a mouse interface from day one. With no terminal (Fondly, a file manager) only the window opens.

**Screensaver.** One black window covers all three screens and holds one box per screen. Each box holds two video windows, for six players that are created once and reused.
- A clip leaves the right edge of one screen exactly as it enters the left edge of the next, so it seems to cross the gap. Windows only move and never resize, because resizing is what stutters.
- Side boxes play the copy and the middle box plays the original. The next clip is loaded and paused 1.5 s before each slide, at the position it will have when the slide starts.
- Outgoing clips keep playing during the 0.75 s slide if all six fit the pixel budget. Otherwise they freeze as they leave.
- Python keeps everything it does well: idle timing, Chrome checks, dismissal, locks and reports.

**Wallpaper.** An unmanaged, click-through window at the bottom of the stack on the main screen. feh's picture stays underneath and shows if bvid stops. It pauses when you have been idle 60 s, when a fullscreen window covers that screen, and while the player or saver runs. **The idle screensaver therefore starts after about 6 minutes, not 5, while the wallpaper is on.**

**Fondly.** `bvid.desktop` becomes the default for video files. Every other app gets it too.

### Targets

| Measure | Limit |
|---|---|
| One 4K60 clip, dropped frames | at most 1% |
| Saver, 3 screens, 60 s with slides, dropped frames on the middle screen | at most 1% |
| Extra GPU memory, saver running | 3,000 MiB |
| 3D load with the saver running | under 50% |
| Processor use, saver running | under 1 core |
| `bvid FILE` start to first frame | 500 ms |

## Contract

Bootstrap commits these as `core/types.blood`, plus a stub for every signature in the cards. **The committed files win over this plan.** This syntax is unverified until `blood check` passes on it.

```blood
namespace bvcore

@derive(Copy, Eq, Show) pub struct Rect { x: i32, y: i32, w: i32, h: i32 }
@derive(Copy, Eq, Show) pub struct Size { w: u32, h: u32 }

/// `size` is as stored. `turned` means it is shown rotated by 90 or 270 degrees. 59.94 fps is 59940.
@derive(Eq, Show) pub struct Probe { size: Size, turned: bool = false, fps_milli: u32 = 0, duration_ms: u64 = 0, ten_bit: bool = false }

@derive(Eq, Show) pub enum Mode {
    Play { files: Vec<str>, kitty: bool, fullscreen: bool, gui: bool }
    Copies { roots: Vec<str>, dry_run: bool, limit: u64 }
    Saver { monitors: Vec<Rect>, seconds: u64 }
    Wall { file: str, monitor: str }
    Help, Version, Bad { message: str }
}
@derive(Eq, Show) pub struct Args { mode: Mode, plain: bool = false }

@derive(Eq, Show) pub enum Action {
    None, Quit, TogglePause, Seek { ms: i64 }, Volume { by: i32 }, Mute, Speed { tenths: i32 }
    Next, Prev, Fullscreen, NextSub, NextAudio, ToggleHelp
}
@derive(Eq, Show) pub struct PlayerState {
    title: str = "", pos_ms: u64 = 0, len_ms: u64 = 0, paused: bool = false, muted: bool = false
    volume: u32 = 100, speed_milli: u32 = 1000, index: u64 = 0, count: u64 = 1, decoder: str = ""
    dropped: u64 = 0, size: Size = Size { w: 0, h: 0 }, fps_milli: u32 = 0, help: bool = false
}

/// `clockwise` is the saved extra rotation: 0, 90, 180 or 270.
@derive(Eq, Show) pub struct Clip { path: str, clockwise: u32 = 0 }
@derive(Eq, Show) pub struct Shown { id: u64, clip: Clip, screen: u32 }
pub struct Conveyor { clips: Vec<Clip>, shown: Vec<Shown>, last: str, sequence: u64, slide_start_ms: u64, rng: std.rand.Rng }
```

Packages: `core/` (`bvcore`, no system access), `native/` (`bvnative`: libmpv, X11, `flock`; the only package with `ffi`), `app/` (`bvid`), `gui/` (`bvgui`). `bvid` never links the GPU libraries of Blood `ui`; `bvid --gui` starts `bvid-gui`.

`native/` offers this, and nothing else touches a raw pointer:

```blood
pub enum Event { None, Loaded, Ended { reason: EndReason }, Restart, Shutdown, Other }
pub fn Player.open(options: [(str, str)]) -> Player fails { MpvError }
pub fn Player.command(p: Player, args: [str]) fails { MpvError }   // mpv_command_async with an argument array
pub fn Player.get(p: Player, name: str) -> Option<str>
pub fn Player.set(p: Player, name: str, value: str) fails { MpvError }
pub fn Player.next_event(p: Player) -> Event                       // never waits
pub fn Player.close(move p: Player)
pub fn Screen.open() -> Screen fails { XError }
pub fn Screen.cover(s: Screen, r: Rect, bottom: bool) -> u64       // unmanaged window; bottom = lowered and click-through
pub fn Screen.child(s: Screen, parent: u64, r: Rect) -> u64
pub fn Screen.move_to(s: Screen, win: u64, x: i32, y: i32)
pub fn Screen.resize(s: Screen, win: u64, w: u32, h: u32)              // effect at next flush; w,h >= 1
pub fn Screen.hide(s: Screen, win: u64)                                // effect at next flush
pub fn Screen.show(s: Screen, win: u64)                                // effect at next flush
pub fn Screen.flush(s: Screen)
pub fn Screen.close(move s: Screen)
pub fn Lock.shared(path: str) -> Lock fails { std.os.Errno }
pub fn Lock.is_free(path: str) -> bool
```

**Fixed values and formats**
- Exit codes: 0 done, 1 playback failed, 2 bad usage, 3 cannot start (no display, libmpv or decoder).
- Messages go to stderr, starting with `✅`, `⚠️` or `❌`. `--plain` drops the symbols.
- Copies: `~/.cache/bvid/copies/<16 hex>.mp4`. Written as `.part`, then renamed.
- Lock: `$XDG_RUNTIME_DIR/bvid/playing.lock`. Player and saver hold it shared. Wallpaper and `copies` test it.
- Saver input on stdin: `PATH NUL CLOCKWISE NUL`, repeated. Output on stdout: one JSON object per line with `event`, `item`, `format`. **Never a path or file name.**
- Test switch: `BVID_VO=null` or `BVID_VO=x11` sets that output and `hwdec=no`, so tests need no GPU.
- File names always go to mpv as separate arguments, never inside a command string.
- Originals are only ever opened for reading.

## Steps before the worker cards (Claude)

**`measure`: quick win and compositor test.** It plays video on the main screen and restarts picom, for about one minute. Confirm access to the displays before running it.
1. In linux-config, add `hwdec=nvdec` to `dot_config/mpv/mpv.conf`, then a scoped `chezmoi apply ~/.config/mpv/mpv.conf`. **4K playback in plain mpv should improve right away.** Commit only that file: `perf(mpv): decode video on the graphics card`. The other uncommitted files there are not mine and stay untouched.
2. Write `scripts/measure [DIR]`, default `/mnt/usb-8tb/hevin`. It picks its own clips: the first 4K60 10-bit HDR **landscape** clip and the first **portrait** one, each at least 10 s long. It shows them as `landscape` and `portrait`, never by name.
   - The landscape clip is the harder test, because it fills the 4K screen. It plays 8 s per combination of `gpu-next`/Vulkan or `gpu`/OpenGL with picom `xrender`, `glx`, and `glx` plus `unredir-if-possible`. The portrait clip then plays once with the winner, to check that it is upright.
   - Each row prints `hwdec-current`, dropped frames, GPU memory, decoder and 3D load, and load average. The computer has 12 threads and was at load 24 while this was planned, so a row that fails above load 12 is repeated once when it is quieter, and both results are kept.
   - Each clip is read once into the file cache first, so the USB drive is not what gets measured. On exit picom is always restored as it was (`picom`, default config).
3. Pass: at least one combination reports `nvdec` with at most 1% drops. The best becomes the fixed option set in `native/`. A permanent picom change is a separate question to Kevin.
4. Fail: stop and report. No Blood code is written on top of a path that drops frames.

**`bootstrap`**
1. `git init -b main`; copy the plan and prompt; commit `docs(plan): add bvid`. Commits stay local. **Ask user** before creating a remote or pushing.
2. Copy `scripts/{card,cc,check,merge-card}` and `LICENSE` from ranger-blood. In `card` and `merge-card` change `ranger-blood` to `bvid`.
3. Link `.ref/blood` to `~/coding/ranger-blood/.ref/blood` (Blood v0.0.22) and `.ref/blood-tui` to that repository's `.agents/skills/blood-tui`. `.ref` stays ignored by Git.
4. Write `workspace.blood` (toolchain `0.0.22`), packages, types, stubs and `.gitignore`. Write `scripts/fixtures`, which generates test clips with ffmpeg: 8-bit and 10-bit, landscape and rotated. Automated tests and eco workers use only these. Real clips are for `scripts/measure` and the final checks, which Claude runs. No name, path or frame of a real clip goes into Git, logs or a worker's prompt.

**`native`: go or no-go**
1. RED: `native/player_tests.blood` opens a fixture with `BVID_VO=null` and expects `Loaded`, a rising `time-pos`, then `Ended { failed: false }`. A path with a space, a quote and `#` must load. A missing file must give `Ended { failed: true }`.
2. GREEN: write `native/{player,screen,lock}.blood`. Link with `-l:libmpv.so.2`, `-lX11` and `-lXfixes`.
3. Under `xvfb-run` with `BVID_VO=x11`: a child window shows a frame, moves, and closes without an X error. bvid touches only windows it made, because Xlib ends the program on an error from any other.
4. On the real screens (**ask user**, 20 s): six players, one 4K original from `/mnt/usb-8tb/hevin` and two side-size copies made from that library. Record GPU memory and drops.
5. Go: memory within 3,000 MiB. No-go: after 3 failed attempts at one step, stop and ask.

`scripts/check FILE MIN` runs `blood check`, `blood lint FILE` and `blood test`, and fails if fewer than MIN tests ran.

## Worker cards

**Rules for every eco card:** edit only its file and the sibling `_tests.blood`. Write the listed tests first and see them fail against the stub (RED), then make them pass (GREEN). Done-check is `scripts/check FILE MIN`, expecting `PASS`. Report status, files, commands with exit codes, and risks. Launch: `scripts/card CARD`.

### Wave 1: five eco workers in parallel, no dependencies

**`cli-args`**: every command line becomes one `Args`. File `core/cli.blood`, MIN 12. Commit `feat(core): read the command line`.
- `pub fn parse_args(argv: [str]) -> Args`, `pub fn help_text() -> str`, `pub fn parse_rect(s: str) -> Option<Rect>` (`3840x2160+2048+0`; offsets may be negative, as in `1920x1080+-1920+0`).
- `wall`, `saver` and `copies` are commands only as the first word. `./wall` plays a file. After `--` everything is a file.
- Flags: `--kitty`, `--fullscreen`, `--gui`, `--plain`, `--help`, `--version`; `copies --dry-run --limit N`; `saver --monitors A,B,C --seconds N`; `wall --monitor NAME`. `limit` and `seconds` default to 0, meaning no limit.
- `Bad` for: unknown flag, no file, `--kitty` with `--gui`, a monitor count other than 3, a number that does not parse.

**`copy-rules`**: decides which clips need a copy, and how to make it. File `core/copies.blood`, MIN 14. Commit `feat(core): decide how to make copies`.
- `pub fn parse_probe(json: str) -> Probe fails { std.json.Bad }` reads `ffprobe -v error -select_streams v:0 -show_entries stream=width,height,pix_fmt,avg_frame_rate:stream_side_data=rotation:format=duration -of json`. Rotation may be absent or negative. `60000/1001` gives 59940, and `0/0` gives 0.
- `pub fn needs_copy(p: Probe) -> bool`: true when width times height is above 3,686,400.
- `pub fn copy_size(p: Probe) -> Size`: stored size, scaled so the **shown** picture fits 2048x1152, never enlarged, both sides rounded down to even. 3840x2160 turned gives 1152x648. Not turned gives 2048x1152.
- `pub fn copy_bitrate(s: Size, fps_milli: u32) -> u64`: 0.1 bit per pixel per frame, held between 2,000,000 and 20,000,000. An fps of 0 counts as 30.
- `pub fn copy_args(src: str, dst: str, p: Probe) -> Vec<str>` returns exactly: `-v error -nostdin -y -hwaccel cuda -hwaccel_output_format cuda -noautorotate -i SRC -map 0:v:0 -an -vf scale_cuda=W:H -c:v hevc_nvenc -profile:v main10 -b:v N -tag:v hvc1 -movflags +faststart -f mp4 DST`. The profile is `main` when `ten_bit` is false.
- `pub fn copy_name(path: str, bytes: u64, mtime_ns: i64) -> str`: 16 hex digits plus `.mp4`. A change in any input changes the name.
- `pub fn pixel_rate(p: Probe) -> u64` and `pub fn fits_budget(rates: [u64]) -> bool` (sum at most 1,200,000,000).

**`conveyor`**: which clip is on which screen, and where each window sits. File `core/conveyor.blood`, MIN 11. Commit `feat(core): add the clip conveyor`.
- `Conveyor.new(move clips: Vec<Clip>, seed: u64)`, `.pick() -> Option<Clip>`, `.enter(clip, screen: u32) -> u64`, `.slide(now_ms)`, `.drop_clip(path)`.
- `pick` is random, never repeats `last` or a clip on screen while another exists, and returns `.None` only when no clips remain. `slide` moves each clip one screen right and removes those past screen 2.
- `pub fn slide_progress(now_ms: u64, start_ms: u64) -> f64`: 0 to 1 over 750 ms.
- `pub fn window_x(width: i32, progress: f64, incoming: bool) -> i32`: incoming runs from `-width` to 0, outgoing from 0 to `width`. The two never overlap or leave a gap: `window_x(w, p, false) - window_x(w, p, true) == w` for every `p`.
- `pub fn start_position(pos_ms: u64, ahead_ms: u64, len_ms: u64) -> u64`: wraps at the end, and returns 0 when `len_ms` is 0.

**`wall-rules`**: when the wallpaper must pause. File `core/wallrules.blood`, MIN 10. Commit `feat(core): decide when the wallpaper pauses`.
- `pub fn idle_pause(status_json: str, now_s: f64) -> bool` reads the screensaver's `status.json`: `{"updated": 1798156786.44, "idle_seconds": 0, "preview_pid": null}` plus other keys to ignore. True when `idle_seconds` is 60 or more or `preview_pid` is a number. False when `updated` is over 3 s old, or the text is empty or broken.
- `pub fn fullscreen_on(tree_json: str, workspaces_json: str, output: str) -> bool` reads `i3-msg -t get_tree` and `get_workspaces`. True when a **visible** workspace on `output` holds a node with `fullscreen_mode` 1, or any node has `fullscreen_mode` 2. A fullscreen window on a hidden workspace is false. Broken JSON is false.

**`controls-view`**: the terminal controls and their keys. File `app/view.blood`, MIN 13. Commit `feat(app): draw the terminal controls`.
- `pub fn key_action(code: u32, mods: u8) -> Action`, with mpv's keys: space or `p` pause, Left/Right 5 s, Down/Up 60 s, `9`/`0` volume by 2, `m` mute, `[`/`]` speed by one tenth, `<`/`>` previous and next file, `f` fullscreen, `j` subtitle, `#` audio track, `?` help, `q` quit. Escape does nothing.
- `pub fn draw(s: PlayerState, mut v: tui.View<u32>)`: line 1 title and `2/5`; line 2 play state, `0:12 / 3:40` and a bar filling the width; line 3 volume, speed, size, fps, decoder and dropped frames. Hours show as `1:02:03`. Help adds the key list. At 40 columns nothing wraps; the title is cut with `…`.
- Uses the terminal's own colours and background: `tui.Color.ansi(n)`. File names go through `v.text_untrusted`.
- Decoder `no` is drawn in red as `processor decoding`, because that is the lag this project removes.

### Wave 2: after wave 1 is merged

| Card | Who | File | Outcome | Commit |
|---|---|---|---|---|
| `copies-app` | Eco | `app/copies.blood`, MIN 7 | `bvid copies` works | `feat(app): make copies` |
| `play-app` | Claude | `app/play.blood`, `app/main.blood` | `bvid FILE` and `--kitty` work | `feat(app): play videos` |
| `saver-app` | Claude | `app/saver.blood` | `bvid saver` works | `feat(app): play three screens` |
| `wall-app` | Claude | `app/wall.blood` | `bvid wall` works | `feat(app): play the wallpaper` |

**`copies-app`** contract: `pub fn run_copies(roots: [str], dry_run: bool, limit: u64, plain: bool) -> i32`.
- Walk the roots for `.mp4`, `.mov` and `.mkv` in any letter case. Skip links. Probe each file, and skip fresh copies.
- One ffmpeg at a time, started with `nice -n 19 ionice -c 3`. Before each clip, wait until `playing.lock` is free, checking every 2 s.
- A failed clip prints its reason and the run goes on. Exit 1 if any clip failed. Stop with a message when under 20 GB is free. `--dry-run` prints counts and the estimated size, and writes nothing.
- Tests use fake `ffmpeg` and `ffprobe` scripts in a `TempDir`: fresh copy skipped, failure leaves no `.mp4`, source bytes and date unchanged, limit obeyed.

**`play-app`** steps
1. Options: `config=yes`, `terminal=no`, `hwdec=nvdec`, `x11-name=bvid`, `osc=yes`, `input-default-bindings=yes`, `input-vo-keyboard=yes`, plus the set chosen in `measure`. Load the first file, append the rest.
2. If stdin is a terminal, show the controls and refresh them 10 times a second. Otherwise only wait for the window to close.
3. `--kitty`: `vo=kitty`, `hwdec=nvdec-copy`, `vo-kitty-use-shm=yes`, `vo-kitty-alt-screen=no`, `vo-kitty-config-clear=no`, `vo-kitty-rows` = terminal rows minus 3. Poll the terminal size, because mpv replaces the resize signal handler.
4. Done-check: `scripts/smoke play` under `xvfb-run` with kitty. It plays a fixture, presses space, Right and `q`, then expects exit 0, `stty -a` with `icanon` and `echo`, and no leftover process.

**`saver-app`** steps
1. Build the windows and six players: `config=no`, `aid=no`, `sid=no`, `loop-file=inf`, `keepaspect=yes`, `hr-seek=yes`, `stop-screensaver=no`, `cursor-autohide=always`, `osc=no`, no key bindings.
2. Pick a clip, probe it, and take it if it needs no copy or has a fresh one. After 20 rejected picks, take the next one that fits the pixel budget. Drop clips that fail to load.
3. Settle for 10 s and slide for 0.75 s, as today. Never call `Player.get` during a slide, because it can wait on mpv.
4. `video-rotate` applies the saved extra rotation on top of the file's own.
5. SIGTERM closes everything within 1 s. Done-check: `scripts/smoke saver` under `xvfb-run` with three fake screens and 12 fixtures for 25 s expects 2 slides, no `decode-error`, and no path in the output.

**`wall-app`** steps
1. Bottom window on `--monitor`, or the primary one. `panscan=1.0`, `loop-file=inf`, no sound, `stop-screensaver=no`. A `.gif` is converted once into the copies folder at its own size.
2. Once a second, check `wall-rules`, `playing.lock` and i3, then pause or resume. A second `bvid wall` replaces the first.
3. Done-check: `scripts/smoke wall` under `xvfb-run` with i3. The window is lowest, a click reaches the root window, a fake `status.json` with `idle_seconds` 60 pauses it, and 0 resumes it.

### Wave 3: connect it (Claude, in linux-config)

**`saver-bridge`**. Files: `scripts/media_screensaver/bvid_renderer.py` (new), `scripts/media_screensaver/main.py`, `tests/test_media_screensaver_bvid.py` (new), `docs/media-screensaver.md`. Commit `feat(screensaver): play three videos with bvid`.
- `run(paths, monitors, *, seconds, gate, automatic, emit, report=None)`, the same signature as `renderer.run`. It starts `bvid saver`, feeds paths with `OrientationStore` rotations, and loops every 0.25 s over `IdleClock`, `gate` and the child. It ends the child with SIGTERM, then SIGKILL after 2 s.
- If `bvid` is missing or exits 3, warn once and use the GTK `renderer.run` with the same videos.
- `_preview` uses bvid for `_auto` and for `--video-only`. `_auto` now selects videos only. Plain `preview` (Mod+Shift+s) and the daily timer keep the photo mix.
- RED first with a fake `bvid`: input dismisses within 1 s, exit 3 falls back, crash reports an error, no path reaches the report.
- Done-check: `SCREENSAVER_MOTION_X11_TEST=1 xvfb-run -a python3 -B -m unittest discover -s tests -p 'test_media_screensaver*.py'` is green.

**`install`**. `scripts/install [--uninstall]` in bvid builds a release into `~/.local/bin` and adds `bvid.desktop`. In linux-config: `dot_config/mimeapps.list` gets `bvid.desktop` for `video/mp4`, `video/quicktime`, `video/x-matroska` and `video/webm`; `dot_config/i3/config.tmpl` gets `exec --no-startup-id bvid wall ~/Backgrounds/live/current.mp4`. **Ask user** which video that file should be: there is no GIF or video in `~/Backgrounds` now. Commit `feat(desktop): use bvid for videos and wallpaper`.

### Wave 4: the Blood `ui` window (Claude)

**`gui-app`**. File `gui/main.blood`. Commit `feat(gui): add a window with controls`.
- Go or no-go first: a Blood `ui` window with an mpv child window above it, moved and resized for 30 s. i3's tree gives the window id by title. If the video flickers or hides the controls after 3 attempts, stop: mpv's on-screen controls remain the mouse interface.
- Then a bottom bar with play, seek, time, volume, previous, next and fullscreen, using the same `Action` values.

### Shards

| Shard | Owns | Depends on | Done-check |
|---|---|---|---|
| `cli-args` | `core/cli*` | bootstrap | `scripts/check core/cli.blood 12` |
| `copy-rules` | `core/copies*` | bootstrap | `scripts/check core/copies.blood 14` |
| `conveyor` | `core/conveyor*` | bootstrap | `scripts/check core/conveyor.blood 11` |
| `wall-rules` | `core/wallrules*` | bootstrap | `scripts/check core/wallrules.blood 10` |
| `controls-view` | `app/view*` | bootstrap | `scripts/check app/view.blood 13` |
| `copies-app` | `app/copies*` | `copy-rules`, `native` | `scripts/check app/copies.blood 7` |

Each shard uses branch `bvid-CARD` in `.worktrees/bvid-CARD`. Claude reruns each done-check, reads each diff, and merges with `scripts/merge-card CARD FILE MIN`. One retry per card, then Claude finishes it.

## Worker prompt

**Target:** `opendesign/deepseek-v4.1-flash-eco` through `handoff-sa`, one fresh process per card.
Expert gap: test edge values (rotation, 0 fps, odd sizes), not only the normal case. Raw material: real `ffprobe`, `i3-msg` and `status.json` output. Methods: test first, compiler after each function. Outside judge: `scripts/check`, rerun by Claude.
**Success criteria:** the card's done-check. **External context:** the card's files.

**Optimized prompt** (saved as `prompts/bvid-card.md`)

```prompt
Do card {{CARD}} from plans/bvid.md, and nothing else.

1. In the plan, read: Design, Contract, the "Worker cards" rules, and card {{CARD}}. Then read core/types.blood and your stub file. Then read .ref/blood-tui/SKILL.md and .ref/blood-tui/references/traps.md.
2. Edit only the card's file and its sibling _tests.blood. The signatures are fixed. If one cannot work, stop and report why.
3. Blood is newer than your training. Do not guess syntax or APIs. Look them up with `blood guide TOPIC`, `blood map --sig 'NAME.*'`, or grep in .ref/blood/pkg. Open only the parts you need.
4. Write the card's tests first, with every value the card names. Add the edge cases: zero, empty, missing, negative, odd, and broken input. Run them and confirm they fail because the stub is empty. Then write the least code that passes. Run `blood check` after each function.
5. Run the card's done-check. Never weaken or delete a test to pass. After three failed attempts at one step, stop and report.
6. Commit only your files, with the card's commit subject. Do not push, fetch, rebase or merge. This overrides any general instruction to push.

Safety: tests write only in TempDir. Never open, name or copy the user's real videos. Never open a window, start mpv, or restart anything on the desktop. Install nothing.

Report: status, files changed, each command with its exit code, the PASS line, and risks.
```

**Adapter notes:** `CARD` is the only variable. The launch command supplies it, and every eco card has a value.
**Eval set (prepared, not run):** `copy-rules` is the trial card and runs alone first. If its done-check fails because of the prompt, fix the prompt before launching the other four.
**Optimization log:** adapted from ranger-blood's prompt. Added the edge-case list, because that run's review fixes were mostly edge cases. Added the desktop rule, because five workers must not open windows on Kevin's screens. Rejected: one prompt per card.
**Residual risks:** eco workers may still miss edge cases, so Claude reads every diff.

## Verification (end to end)

1. `blood check && blood lint && blood test` at the root: all pass.
2. `scripts/measure --player bvid`, on the same two real clips: every row of the Targets table passes, or is reported as missed with its number.
3. A portrait 4K60 HDR clip plays upright with normal colours, in the window, in kitty and in the saver.
4. `media-screensaver preview --video-only --seconds 60` on the real screens with Chrome open: scroll a page before and after, and check that i3 workspace switching stays smooth.
5. Leave the computer alone with the wallpaper on. The saver starts at about 6 minutes and any key ends it.
6. In Fondly, open one `.mp4`, `.mov` and `.mkv`: each opens in bvid.
7. `bvid copies --limit 5 /mnt/usb-8tb/hevin`: five copies play, and the originals keep their size and date.

**Rollback:** `scripts/install --uninstall`, then revert the linux-config commits and apply. feh, mpv, picom and the GTK saver are never removed. Copies are a cache and can be deleted.

## Risks

- **GPU memory** is the likeliest failure: 4.5 GiB is already used. If six players do not fit, the saver uses four and loads the incoming clips in turn.
- **picom** may add stutter to the wallpaper, which always goes through it. `measure` shows this before any Blood code exists.
- **Blood is pre-alpha.** The version is pinned, and all unsafe code sits in one small package.
- `linux-config` is edited by other sessions. Each commit there stages only the named files.

**Not in version 1:** photos in bvid, playing inside Fondly's own viewer, next-file-in-folder, Wayland, and the screensaver monitor's own processor use (about 22% of a core on average, worth its own fix).

## Vocabulary

**frame pacing**: how evenly frames reach the screen, separate from the average fps.
Usage: "It averages 60 fps, but the frame pacing is bad during the slide."
Your prompt: "Play 4K camera recordings with steady frame pacing: at most 1% dropped frames at 60 fps."

**zero-copy**: decoded frames stay in graphics memory until they are shown.
Usage: "Keep the path zero-copy; the trip through RAM is what costs us."
Your prompt: "Build a zero-copy video player for my terminal, wallpaper and three-screen screensaver."

**headroom**: the part of a resource you deliberately leave free for other programs.
Usage: "Cap decoding at 85% and leave the 3D engine as headroom for Chrome."
Your prompt: "Use up to 85-90% of the decoder, with enough 3D and memory headroom for Chrome and i3."

Adopt **zero-copy** first: it names the exact fault in both of today's players.

## Progress

- [x] [Eco handoff](../docs/handoffs/bvid-eco.md) — One lead delegated the exit review to one worker. Virtual fullscreen exited 0. The hardware cause remains open.

The app builds as `bvid`. File playback and `copies` work. The saver, wallpaper, GUI and desktop integration are pending. Earlier measurements below came from the original checkout.

**Next step** — The first approved real-screen diagnostic ran four fullscreen sessions on one 4K10-bit 59.95 fps clip: three exited 0 with `bvid: exit 0: normal`; the fourth died with exit -11 (SIGSEGV) and no reason line after `VK_ERROR_OUT_OF_DEVICE_MEMORY` in libplacebo ([postmortem](../docs/postmortem/2026-12-25-bvid-fullscreen-vram-crash.md)). DC3 therefore has a named candidate: Vulkan VRAM exhaustion on a machine already holding 6137 of 8192 MiB. The renderer stays frozen until Kevin chooses a fallback or a named failure. Codes 4, 5 and 6 remain forced end to end on a virtual display (`scripts/smoke-exits`). Keep real clip names, paths, frames and logs out of Git and worker prompts. Check the 1% drop and 500 ms startup targets separately. Prior window appearance took 0.8–3.7 s.

- [x] `measure`, `bootstrap`
- [x] `native` bindings for libmpv, locking and X11 windows. Six-player measurements are below.
- [ ] Meet the fullscreen and six-player performance targets consistently.

### Fullscreen quit is Vulkan VRAM exhaustion (2026-12-25, 20:55)

The first real-screen diagnostic (M1) ran four fullscreen sessions on one 3840x2160 10-bit
59.95 fps clip with a throwaway `MPV_HOME`:

| Run | Exit | Reason line | Log lines |
|---|---|---|---|
| 1 | 0 | `bvid: exit 0: normal` | 2077 |
| 2 | 0 | `bvid: exit 0: normal` | 1940 |
| 3 | 0 | `bvid: exit 0: normal` | 1940 |
| 4 | -11 | none (SIGSEGV) | 870 |

Run 4 ends in `Allocation of size 63M failed: VK_ERROR_OUT_OF_DEVICE_MEMORY`, then
`cuda_ext_vk_init failed`, with a libplacebo/libmpv backtrace through `pl_queue_update`. The GPU
held 6137 of 8192 MiB at check time. bvid never regains control, so no exit reason is printed.
Full write-up: [postmortem](../docs/postmortem/2026-12-25-bvid-fullscreen-vram-crash.md).

- [x] Real-screen diagnostic run (M1) — cause candidate named.
- [ ] Decide the mitigations: OpenGL fallback on Vulkan OOM, a pre-flight VRAM check with a named
      exit code, or report only. Renderer changed only after that decision.
- [ ] Reproduce with the machine idle to confirm free VRAM is the variable.

### Bondly embed passed; Screen API and restart event added (2026-12-25)

Bondly (a Blood port of Fondly) embeds `native/` at `88dd19d` and ran the go/no-go four times with
mpv's Vulkan output in its own child window, moved, resized and full-screened for 30 s in i3:
4/4 PASS, 28 samples each, no blank frame, `dropped=0`, `decoder_dropped=0`, 4 keys reached Bondly,
the controls bar visible and gone 2 s after full screen, GPU 6269/6780/6272 MiB. The full-screen
quit bug did not reproduce. Reply with answers and caveats:
[bvid-bondly.md](../docs/handoffs/bvid-bondly.md).

- [x] `Screen.resize(win, w, h)`, `Screen.hide(win)` and `Screen.show(win)`; X11 tests prove the
  geometry and map state (320x180 → 200x100, odd 201x99, viewable → unmapped → viewable).
- [x] `Event.Restart` for `MPV_EVENT_PLAYBACK_RESTART` (id 21), so a placeholder picture can be
  cleared at the real signal instead of guessing from `time-pos`. The player test sees it before
  `Ended`.
- [ ] Bondly's X11 reconfigure finding (mpv recreates its own window, so the id changes) is
  documented on the Screen calls but not reproduced here; no real-screen mpv reconfigure run.

### Exit causes are observable (2026-12-24, 22:40): ready for one real run

`bvid` carries mpv's end-file reason (eof, stop, quit, error, redirect) and returns why playback stopped:
0 normal, 1 file failure, 2 usage, 3 mpv start, 4 mpv stopped before files finished, 5 terminal flush
failure, 6 terminal poll failure. A quit counts as normal even with files pending. `BVID_EXIT_REASON=1`
adds one path-free `bvid: exit N: reason` line; codes 4–6 print it without the flag.

- Verified on generated clips: 160 tests in Xvfb, 11 smoke checks, normal and PTY exits 0, missing file
  1, multi-file q 0. Codes 4, 5 and 6 are unit-tested but not forced end to end.
- `scripts/diagnose-quit` runs one bvid session with a throwaway `MPV_HOME` (log file only, no personal
  config or scripts) and prints exit code, reason and log line count. Verified under Xvfb: no-BVID_VO
  logs about 1,250 lines, `BVID_VO` logs none because bvid disables its config, missing clip is exit 2,
  bad binary 3, SIGINT 130. One worker check accidentally ran with the ambient real `DISPLAY` and a
  two-second virtual fixture before the lead's constraint was applied; it opened one window and changed
  nothing.
- Unproven: which code a real fullscreen quit produces, and whether it is a shutdown, a flush or an
  X11 error. That is the point of the next run.

### One-command gauntlet (2026-12-25, 00:36)

- `scripts/gauntlet` runs build, type check, zero-warning lint, the workspace tests (floor 160),
  `scripts/smoke play` (11) and `scripts/smoke-exits` (4): `gauntlet: 6/6 green` in about 20 s.
  It unsets `DISPLAY`, `WAYLAND_DISPLAY` and `BVID_VO`, so no step can reach a real screen.
- Two exit-precedence tests were added: a flush failure outranks a quit, a poll failure outranks an
  early stop, and a file failure outranks both. Tests are now 162.

### Lint is clean (2026-12-25, 00:33)

The two inherited warnings are fixed, which also repairs the worker done-check:

- `Player.get` returns `.None` for malformed property text instead of an empty string; the mpv string is
  released first. Callers already fall back with `?? ""`, so the shown title is unchanged.
- The X11 window test in `native/screen_tests.blood` asserts the branch it takes, so a run without
  `BVID_TEST_X11` also checks something.
- `blood lint` → exit 0, zero warnings (advice lines remain in vendored packages). `scripts/check
  native/player.blood 2` → PASS with 5 tests; before this, lint's exit 1 failed every worker card.
- 160/160 tests, 11/11 play smoke and 4/4 exit smoke unchanged.

### The failure exits are forced end to end (2026-12-25, 00:27)

`scripts/smoke-exits` forces the three stops that had unit tests only. It runs without the real screen:
one case uses an isolated `MPV_HOME` plus an IPC socket under Xvfb, the other two a pseudo-terminal.

| Code | Forced by | Observed |
|---|---|---|
| 4, mpv stopped before files finished | playback starts, then the playlist is emptied with three files queued | `exit 4`, reason line, no clip path |
| 5, terminal flush failed | two pseudo-terminals, only the output master closed | exit 5 |
| 6, terminal poll failed | one pseudo-terminal, its master closed | exit 6 |

- 8 repeated runs, 4 checks each, all green. The first version emptied the playlist before bvid had queued
  the files and flaked once with exit 0; it now waits for `time-pos` > 0.1 s before clearing.
- No ambient `DISPLAY` in any run; the config-using case has a throwaway `MPV_HOME`; generated fixture only.
  Codes 0–3 are unchanged.
- A no-display run exits 1 (`file failure`), while the plan lists no display under 3 (`cannot start`).
  Recorded, not changed: 0–3 stay frozen until a cause is named.
- Config precedence, tested headlessly: with an empty `MPV_HOME` and no display, bvid's `gpu-next` output
  fails (exit 1); the same run with `vo=null` in `mpv.conf` exits 0. So `mpv.conf` does override the options
  bvid sets. Kevin's `mpv.conf` has no `vo=` or `profile=` line, so it cannot undo Vulkan; its only
  playback script is `play-count.lua`, which tests never load because they use an isolated `MPV_HOME`.
- Startup overhead, measured headlessly (`scripts/measure-startup --runs 10`, one shared Xvfb, the two
  programs alternating): mpv median 192 ms, bvid median 193 ms, with one load-spike outlier each. On this
  virtual display bvid adds nothing measurable, so the 0.8–3.7 s real startup is the mpv/output path,
  not the bvid terminal loop. Virtual timings are not the 500 ms target.
- Still open: which code a real fullscreen quit produces, the 1% drop target and the 500 ms startup real
  measurement.

### Lag report on a real window (2026-12-24, 20:33): fixed by Vulkan output

Kevin: 4K clips lag in `bvid FILE`. Reproduced on a real 4K60 10-bit HDR clip, load 15-18, big tiled window,
3.6 s per run, alternating. All runs decoded with `nvdec`.

| Output | Dropped frames in four runs | Slowest frame on the GPU |
|---|---|---|
| mpv default (`gpu`, OpenGL) | 8, 53, 45, 0 | 6-53 ms |
| `gpu-next`, Vulkan, `mailbox` | 0, 0, 0, 0 | 1.8-2.5 ms |

- Plain mpv with OpenGL drops too (4, then 114), so the fault is the output, not Blood code.
- Not the cause: waiting for refresh (`opengl-swapinterval=0`), the on-screen controls, or `profile=fast`.
- Open: `mailbox` can replace a frame without counting it, and mpv cannot see frames picom delays. Kevin's eyes
  are the last check. Why OpenGL stalls is not known. The window still takes about 1-2 s to appear (target 0.5 s).
- The saver baseline used OpenGL. Test Vulkan there too, watching memory.
- `scripts/measure` waits for `i3-msg` to report success, which it also does when no window matches. Its earlier
  rows may not have been full screen on the 4K monitor. Fix this before trusting or repeating them.

### Stress test: 4K60 10-bit HDR landscape at 106 Mb/s (2026-12-24)

Real clip, `bvid` with Vulkan, mostly in a 3830x1997 window, because Kevin was using the computer.

| Part | Load | Dropped |
|---|---|---|
| First 20 s, part full screen | 27 | 57 (4.7%), 23 of them in one second |
| 16 s window, second run | 17 | 24 (about 2.4%) |
| 10 s after four jumps | 23 | 0 |
| 6.7 s at 1.5x speed (90 fps) | 22 | 0 |

Decoder about 25%, 3D 15% or less, 3 ms to draw a frame (5.3 ms at worst). The 1% target is **missed** in two of four
parts. There is spare GPU capacity, so the drops are bursts, cause not known. Full screen has under 1 s of
clean data. Repeat on an idle computer.

### Full screen still drops frames (2026-12-24, 21:10): open

The 106 Mb/s clip, verified 3840x2160 for the whole run, `nvdec`, Vulkan, load 11-15.

| Hand-off to the monitor | Dropped |
|---|---|
| `mailbox` (today's setting), 12 s / 6 s | 15.7% / 17.4% |
| `fifo` | 21.6% |
| `immediate` | 8.0% |
| `mailbox` + `display-resample` | 20.9% |
| `fifo` + `display-resample` | 18.0% |

- The Vulkan fix was measured in a tiled window only. It does not cure full screen.
- Not the decoder (0 decoder drops). Processor pressure was about the same with and without drops, so load is
  not the likely cause. The bigger frame buffer is untested: that run quit early.
- Next, one at a time: tiled against full screen on this clip, `x11-bypass-compositor=no`, picom off.
- `mpv.conf` overrides the options `bvid` sets, so a `vo=` line there would undo the Vulkan setting.

### Full screen follow-up (21:20): busy computer is now the main suspect

Same clip, load 4-5, 6 s per run. This corrects the two sections above.

| Run | Dropped |
|---|---|
| Window, picom on | 7 (1.8%) |
| Full screen, picom on | 0 |
| Full screen, picom off | 0 |
| Window, picom off | 0 |

- picom does not explain the 16-22%: with it on, full screen also dropped 0. What differs from the bad runs is load (5
  against 11-15) and a freshly started picom. Neither is proven. Processor pressure did not match the drops.
- `mailbox` is not supported by this card. mpv fell back to `fifo`, so every "mailbox" row above is `fifo`. The setting
  is removed. `fifo` does not replace frames silently.
- **Open bug:** `bvid` quit by itself in three other full screen runs. Kevin touched nothing. Not reproduced in six
  hidden 9 s runs drawn by the processor, so it needs the real graphics path. No crash record. The test discarded
  `bvid`'s error output; keep it, the exit status and mpv's log next time. Suspects, unproven: graphics memory
  running out, or an X11 error, which ends a program without a crash record.
- Tests must not load the user's mpv scripts: `play-count.lua` records real plays.
- Graphics memory reached 7.6 of 8 GB, with 3.5 GB held by Xorg. That is a risk for the six-player saver.

### Quality floor (set by Kevin, 2026-12-24)

Kevin watched the 20:26 run and called it smooth: "make that baseline quality. improve if can but at LEAST
make that perf". The saver must never do worse than this run, and it must look at least as smooth to Kevin.

| Measure, `BVBENCH_EXTRA=1 scripts/measure-pool` at load 11 | Floor |
|---|---|
| Players | six, all on `nvdec` |
| Dropped in the first 8 s, left / middle / right | 49 / 51 / 41 |
| Dropped in about 7 s after the slide | 47 / 42 / 45 |
| Peak extra GPU memory | 2,955 MiB (limit 3,000) |
| 3D load, three playing | 49% |

Fixed option: `hwdec-extra-frames=1`. The counts are about 10% of 60 fps, so the 1% target is still open.
Next try: `BVBENCH_SWAP=0`, below load 12.

### Six-player test on the real screens (OpenGL, picom `xrender`, load 46)

**No-go as built.** Memory peaked at +3,210 MiB on top of 4,816 MiB, over the 3,000 MiB limit. Three
playing took +2,566 MiB. The middle spare reported `no` hardware decoder, and decoder load was 0% after the
slide, so spares decoded on the processor; running out of graphics memory is the likely cause, not proven.
Drop counts (17-31% before the slide) are not usable at load 46. Next try: fewer decoder
surfaces (`hwdec-extra-frames`), then four players. Repeat below load 12.

### First measurement (landscape 4K60 10-bit, 7 s per row, load 14-17)

`nvdec` was used in every row. Dropped: picom `xrender` 2.4-3.8%, `glx` 2.4-2.6%, off 0-0.2%.
One player took 1,450-1,980 MiB, so six players in 3,000 MiB is in doubt. `unredir` was not measured:
it needs a window covering all three screens, so the saver test decides it. The rows with picom on
still need their repeat below load 12.
- [x] Wave 1: `copy-rules`, `cli-args`, `conveyor`, `wall-rules`, `controls-view`
- [ ] Wave 2: `copies-app` and `play-app` merged; next `saver-app`, `wall-app`
- [ ] Wave 3: `saver-bridge`, `install`
- [ ] Wave 4: `gui-app`
