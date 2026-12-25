# bvid

bvid plays video through libmpv and puts playback controls in your terminal. It can also make smaller copies for side displays. Build the player, generate sample clips and try playback below.

## Build on Linux

Use Blood 0.0.22, Clang and LLD 19 or newer, libmpv.so.2, X11 and Xfixes development libraries. The fixture generator needs FFmpeg with libx265. The copy command also uses ffprobe. Run from the project root. These examples use fish.

```fish
set -gx PATH "$HOME/.blood/bin" $PATH
set -gx BLOOD_CC "$PWD/scripts/cc"
blood pkg fetch --frozen
blood build bvid.main -o bvid
./bvid --version
```

## Try it

```fish
scripts/fixtures
./bvid fixtures/wide8.mp4
./bvid copies --dry-run fixtures
```

Press Space to pause, use the arrow keys to seek and press q to quit. Normal window playback uses Vulkan and requests NVIDIA hardware decoding. It loads your mpv settings. For a test without a window or personal mpv scripts, run `scripts/smoke play ./bvid`.

Put `copies` first. Omit `--dry-run` to write smaller versions of eligible clips under the bvid cache. Originals stay read-only.

## Continue development

Run the [fixture checks](docs/smoke-tests.md); `scripts/gauntlet` runs all of them in one command. The [project plan](plans/bvid.md) tracks the remaining work and prior measurements. Fullscreen playback can quit unexpectedly or drop frames under load.

A run now exits 0 for normal play, 1 for a file failure, 2 for bad arguments, 3 when mpv cannot start, 4 when mpv stops before the files finish, 5 on a terminal flush failure and 6 on a poll failure. `BVID_EXIT_REASON=1` adds one `bvid: exit N: reason` line without paths. `scripts/smoke-exits ./bvid` forces 4, 5 and 6 on a virtual display, so none of them needs the real screen. For an approved real-screen run, `scripts/diagnose-quit --fullscreen -- <clip>` adds mpv's own log through a throwaway MPV_HOME and keeps clip names and logs private.

The saver, wallpaper, separate GUI and desktop installation are still planned, even where listed in help. `scripts/measure-startup` compares bvid's first-frame time with plain mpv on a virtual display, so bvid's own startup cost can be separated from the output path.

The four workspace packages are the app, shared rules in `core/`, native bindings in `native/` and the six-player benchmark in `bench/`. The optional worker references in `.ref/` are local. Building the player does not require them.
