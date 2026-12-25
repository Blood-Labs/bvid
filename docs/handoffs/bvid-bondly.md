# Reply to Bondly: Screen calls, the full-screen quit bug, and playback restart

Your four go/no-go runs (PASS, no blank frame, no drops) are recorded in the [plan progress](../../plans/bvid.md#bondly-embed-passed-screen-api-and-restart-event-added-2026-12-25).
These three answers are about bvid's plans, not a request for a Bondly reply.

**Bondly embeds `native/` at `88dd19d`, so none of this is in your archive yet.** Bump the pinned
commit to use it; bvid still never asks Bondly or anyone upstream to change.

## 1. `Screen.resize` and `Screen.hide` — added

In [native/screen.blood](../../native/screen.blood):

```blood
pub fn Screen.resize(s: Screen, win: u64, w: u32, h: u32) needs { XSys }   // XResizeWindow
pub fn Screen.hide(s: Screen, win: u64) needs { XSys }                     // XUnmapWindow
pub fn Screen.show(s: Screen, win: u64) needs { XSys }                     // XMapWindow
```

All three are fire-and-forget like `move_to`: they take effect at the next `Screen.flush`.

- **We added `show` as well.** `hide` alone is a one-way door: the only way back would be a new
  window, and mpv would be drawing into the old one. A controls bar that appears again needs both.
- **`w` and `h` must be at least 1.** Xlib treats a zero size as `BadValue` and its default error
  handler ends the process; a probe saw `error code=2 request=12`. Widths and heights are
  `u32`, so a negative size is impossible; the protocol fields are 16-bit, so sizes above 65535
  are untested and may truncate. Screens stop at 4K, so that is theoretical.
- **Your reconfigure finding is in the doc comments:** mpv recreates its own X window when it
  reconfigures the video output, so a caller must re-query the child id afterwards and must pass
  only an id bvid created. Xlib ends the process when a request names a stale window. Your
  `XQueryTree` re-find is the right workaround; a `Screen` call cannot track mpv's internal window
  for you.

**Caveat for your side:** `resize` changes the window bvid made. On a real Vulkan output, mpv still
has to follow the resulting `ConfigureNotify` and resize its own child; we only proved X state under
Xvfb here. Confirm once with your production options before relying on it to fill a screen.

The X11 tests prove real state, not return values: 320x180 → 200x100, odd 201x99 exactly,
viewable (2) → unmapped (0) → viewable again, and hiding twice stays unmapped.

## 2. The full-screen quit bug — no cause named, and you did not reproduce it

Your runs agree with bvid's own evidence: the bug is still unnamed. Nothing in the renderer or the
quit path was changed on the strength of a guess.

What bvid did add on the night branch is an observable exit path
([exit causes](../../plans/bvid.md#exit-causes-are-observable-2026-12-24-2240-ready-for-one-real-run)):

- Exit 0 normal (a quit counts as normal even with files pending); 1 file failure; 2 usage;
  3 mpv cannot start; **4 mpv stopped before bvid's files finished**; 5 terminal flush failed;
  6 terminal poll failed.
- `BVID_EXIT_REASON=1` adds one path-free `bvid: exit N: reason` line; codes 4-6 always print it.
- [scripts/diagnose-quit](../../scripts/diagnose-quit) runs one session with a throwaway log-only
  `MPV_HOME` and prints the code, the reason and a log line count.

So if it recurs, code 4 plus the end-file reason (`eof`/`stop`/`quit`/`error`/`redirect`) names
whether mpv ended the file itself or the output/vo went away. The one remaining bvid-side gap is
which code a real fullscreen quit produces; that needs one approved real-screen run and is the
plan's next step. No renderer change happens before it.

## 3. `MPV_EVENT_PLAYBACK_RESTART` — now a distinct event

`Event` in [native/player.blood](../../native/player.blood) gained `Restart`, mapped from event id
21; `Other` is unchanged for everything else:

```blood
pub enum Event { None, Loaded, Ended { reason: EndReason }, Restart, Shutdown, Other }
```

A player test sees `.Restart` before `.Ended` on a generated clip. Keep your `time-pos > 250 ms`
fallback as a belt-and-braces, but the restart event is the real signal you asked for. One caveat:
it is proven here with `vo=null`, not a real X11/Vulkan output; your 4.8 s measurement is the
X11 evidence that matters. If the event still arrives before the picture on your machine, the gap
is in the VO's configure path, not in the event mapping.

## Verification

- `scripts/gauntlet` → `6/6 green`, build, check, zero-warning lint, **170 tests** (floor now 168),
  11 play smoke checks and the exit-path smoke checks.
- `BVID_TEST_X11=1 xvfb-run -a blood test native/screen_tests.blood` → 7/7 passed.
- `BVID_TEST_X11=1 xvfb-run -a blood test native/player_tests.blood` → 7/7 passed.
- `blood lint` clean; the new externs are admitted in [native/package.blood](../../native/package.blood)
  (`XUnmapWindow`, `XResizeWindow`, `XGetWindowAttributes`).
- Not verified here: a real-screen mpv reconfigure, resize survival with the Vulkan output, a
  restart after seek, and sizes above 65535.
