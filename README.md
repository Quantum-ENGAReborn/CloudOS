# CloudOS

A desktop operating system written in Python (PyQt6), built around the CloudOS "C" logo.

It is a full desktop environment (boot screen, first-run setup, window manager, taskbar, apps, network stack) that
runs as a program on Windows, macOS or Linux. It is not a bootable kernel.

## Run it

```bash
pip install -r requirements.txt
python3 main.py                 # windowed
python3 main.py --fullscreen    # take over the screen (F11 toggles)
python3 main.py --reset         # forget first-run setup and show it again
```

Python 3.10+ is required. On Linux, if the first-run keyboard layout should apply to the whole session, `setxkbmap` is used.

## First boot

1. **Boot screen**: logo reveal and progress bar, 4 to 9 seconds (random), while the Lua runtime, storage and network probe start.
2. **Setup** (rounded card over an animated fluid background): region, keyboard layout, **CPU detection** (it reads your processor name and asks
   "Is this your processor?", you can correct it), **network bridge** start-up, **app installation**, done.
3. Every later boot goes straight from the boot screen to the desktop.

## Desktop

* ChromeOS-style taskbar (shelf): launcher button, pinned apps with running indicators, right-click menu; tray with online-device count, clock/date and power menu.
* Windows-style caption buttons (minimise / maximise / close at the top right); drag to the top edge to maximise.
* Launcher: `Ctrl+Space` (or click the logo). Search apps and your `.opa` programs.
* Windows: drag, resize from edges, minimise, maximise (double-click title), animated open and close. `Ctrl+Alt+Q` shuts down.

## Apps

| App | What it does |
|---|---|
| **Files** | Grid/list folder manager, live preview panel, drag-in import, rename, trash. Double-click: **MP3/MP4** open the player, **PDF** opens the viewer, **.opa** runs, images open in the viewer. |
| **Media Player** | MP3, WAV, FLAC, MP4, WEBM, MKV... playlist of the folder, seek, volume, fullscreen, space/arrows. |
| **PDF Viewer** | Multi-page, lazy rendering, zoom. |
| **Browser** | Tabs, search-or-URL bar (falls back to DuckDuckGo), downloads to `Downloads/`, fullscreen web video. |
| **Messages** | Finds every CloudOS device on the network, text chat, send photos, voice calls with ringtone/ringback, history kept on disk. |
| **Settings** | Wallpaper (6 animated fluid presets, your own picture, solid colour), ringtone and message tone (6 built in, import your own MP3/WAV), volume, accent colour, taskbar icon size, 24h clock, device name, network visibility, region, keyboard, About. |
| **Notepad** | Lua syntax highlighting, Ctrl+S, Ctrl+R to run an `.opa`. |
| **OPA Runtime** | Runs `.opa` files and shows their console output. |

## Writing `.opa` apps (Lua)

An `.opa` file is a Lua script. Put it anywhere, double-click it, or drop it in `userdata/Apps/` to see it in the launcher.
Each script runs in its own sandbox: no `io`, `os.execute`, `require`, `debug`, and a runaway loop is stopped after 3 seconds.

```lua
local win = cloud.window("Counter", 320, 220)
local n = 0
local out = win:label("0")
win:button("Add one", function() n = n + 1; out:set(tostring(n)) end)
win:show()
```

| API | Meaning |
|---|---|
| `cloud.window(title, w, h)` | New window. Methods: `label(text)`, `button(text, fn)`, `input(placeholder, fn)`, `checkbox(text, fn)`, `slider(min, max, value, fn)`, `progress(value)`, `image(path)`, `space(px)`, `show()`, `close()` |
| widget methods | `w:set(value)`, `w:get()` |
| `cloud.timer(ms, fn, repeat)` | Returns a timer with `:stop()` |
| `cloud.print(...)`, `cloud.notify(title, text)` | Console output / desktop notification |
| `cloud.fs.read/write/list/exists(path)` | Files, restricted to the `userdata/` drive |
| `cloud.sys.cpu() / name() / ip() / time() / os()` | System info |
| `cloud.net.peers()` / `cloud.net.send(id, text)` | Devices on the network; send them a message |
| `cloud.open(path)` | Open a file in its default app |

Examples are installed in `Apps/`: `hello.opa`, `sysinfo.opa`, `stopwatch.opa`.

## Network and calls

* Devices find each other with a UDP beacon on port **47474** (broadcast plus a sweep of your /24), then talk over TCP on a random port.
  Allow both through your firewall. Devices must be on the same network; Wi-Fi "client isolation" blocks it.
* If discovery is blocked, press **＋** in Messages and enter the other device's `ip:port` (shown in Settings > Network).
* Calls send 16 kHz mono audio and need a microphone and speaker. There is no encryption: use it on networks you trust.

## Known limits

* The built-in browser cannot decode **H.264** (the open-source Chromium inside PyQt6-WebEngine has no proprietary codecs). VP8, VP9, AV1, Opus
  and MSE streaming work. MP4 files play fine in Files, which uses FFmpeg.
* Voice calls are plain audio with no echo cancellation: use headphones.
* PDF text selection/search is not included.

## Layout

```
main.py            entry point (boot -> setup -> desktop)
core/              boot, setup wizard, desktop, window manager, network bridge, calls, Lua runtime, sounds, theme
apps/              files, player, pdfviewer, browser, messenger, settings, editor, opa_console
userdata/          the CloudOS drive (Documents, Music, Videos, Pictures, Apps, Downloads)
tools/             smoke.py and e2e.py headless tests (QT_QPA_PLATFORM=offscreen)
```
