# <img src="falcon-icon.png" width="32" alt="Falcon icon" style="vertical-align: middle;"> Falcon

Falcon is the example app for go-term, and it is a full terminal emulator in its
own right. It spawns a real shell over a PTY and renders through a
GPU-accelerated canvas. It runs vim, less, htop, tmux, and any modern TUI.

It is the reference embedder for `term/workspace`: multi-tab, multi-pane, save
and restore, config-file driven. It is also a daily driver on macOS. It runs on
macOS (Apple silicon), Linux, and Windows (ConPTY).

Falcon is young, and it does not hide that. It is pre-1.0, ad-hoc signed on
macOS, and its ecosystem is a fraction of the size of a twenty-year-old
terminal. What it does, it does without the things that age a terminal. The
config file reloads live, the layout survives restarts, and the renderer keeps
up with the protocol surface modern tools expect.

## Install

Each [go-term release](https://github.com/go-gui-org/go-term/releases) has
prebuilt files: a macOS DMG (Apple silicon only), and a Linux tarball and a
Windows zip for both amd64 and arm64.

### macOS

```sh
brew install go-gui-org/tap/falcon
```

Until Falcon is Developer ID signed and notarized, Gatekeeper blocks the first
launch. Right-click the app in Finder and choose Open. Releases are ad-hoc
signed.

### Linux

Download `falcon-<version>-linux-amd64.tar.gz` (or `-linux-arm64`) from the
release page. It contains the binary, a `.desktop` entry, the icon, and install
instructions. The Linux build does not use cgo, so it needs no SDL2, FreeType,
HarfBuzz, or Pango. It needs an OpenGL driver and installed fonts.

### Windows

Download `falcon-<version>-windows-amd64.zip` (or `-windows-arm64`) and unzip it
anywhere. It needs only a standard Windows 10 or 11.

Known limit: falcon uses the system ConPTY. Windows builds before Windows 11
24H2 can measure some characters with a different width than falcon's grid. Apps
that redraw an input line can then show the cursor away from the text. A window
resize repaints it.

## Run from the source tree

```bash
cd examples/falcon
go run .
```

Build a versioned binary from the repo root. The build stamps
`git describe --tags` into the version lines on the help page:

```bash
make build-falcon
```

Or install it:

```bash
go install github.com/go-gui-org/go-term/examples/falcon@latest
```

A `go install` build has no linker-stamped tag. The version lines then use the
module version, then the embedded VCS revision, then `dev`.

### macOS app bundle

```bash
make app
```

This produces `Falcon.app` in the repo root. It uses the bundled icon.

## Command-line flags

| Flag                        | Default                              | Meaning                                           |
| --------------------------- | ------------------------------------ | ------------------------------------------------- |
| `--workspace <path>`        | default path, if it exists           | Workspace JSON to restore on startup              |
| `--save-workspace <path>`   | `--workspace`, else the default path | Workspace JSON to write on quit                   |
| `--record <path.gtr>`       | off                                  | Record the starting pane's session                |
| `--replay <path.gtr>`       | off                                  | Play back a recording instead of starting a shell |
| `--replay-speed <n>`        | `1`                                  | Playback speed multiplier                         |
| `--replay-idle-limit <dur>` | `0` (no cap)                         | Cap any single gap between recorded frames        |
| `--replay-loop`             | off                                  | Restart playback at the end of the recording      |

`--replay` is a viewer path, not a multiplexer: one pane, no tabs, no shell, no
workspace persistence.

## Workspace persistence

Falcon saves its tab and pane layout on quit and restores it on the next launch,
with no flags needed. The default file is `~/.config/falcon/workspace.json`,
beside the config file. The file need not exist on first launch.

- Restore falls back to a fresh workspace on a missing, unparseable, or
  version-mismatched file. A bad workspace file never blocks startup.
- `Cmd+S` saves the layout to the same file the quit path writes.
- Saving happens on both quit paths: the close request and the last shell
  exiting.
- With live shells open, quitting asks for confirmation first.
- New tabs and splits inherit the focused pane's working directory.

Point `--workspace` and `--save-workspace` at different files to keep a
read-only template layout that startup restores but quit never overwrites. An
install from before v0.10 kept these files in `~/.config/go-term`. Move `config`
and `workspace.json` to `~/.config/falcon`, or falcon starts fresh.

## Configuration

Falcon reads its own INI file at `~/.config/falcon/config`. `term/workspace`
parses it, not falcon itself. Font, theme, scrollback, bell, scrollbar, cursor,
keybindings, and the child environment are all set there.

- `Cmd+,` (Settings) opens the config file in the OS-default editor. It writes a
  commented stub first when the file does not exist. The stub documents every
  setting with its default. Settings is falcon's own command, added through
  `workspace.Cfg.ExtraCommands`. It is in the command palette, and you can
  rebind it as `falcon.openConfig`.
- `Cmd+Shift+,` reloads the file into every open pane without restarting.

## Help and version

The Help menu has Show / Hide Shortcuts (`Cmd+/`). It opens the help page: the
shortcuts, the mouse gestures, and the session facts, in a full-window page.
Falcon's name, version, build date, and commit are below the columns. A button
copies them to the clipboard. There is no separate About dialog.

Every section, key, default, and rebindable action is on the
[Configuration](Configuration) page.

### Themes

Falcon registers the built-in `Default` plus the whole bundled corpus: 602 color
themes. Press `Cmd+Shift+T` to browse them with a live preview and a filter.
That is the intended way to choose one. Any name is also valid for the `theme`
key in the config file.

![Theme picker](theme-picker.png)

Type to filter the list, and the preview follows the selection. The browser
shares its shortcuts with the command palette: `Up`/`Down` move, `Enter`
applies, `Escape` closes.

### Font

The default is `JetBrainsMono NFM` at 12pt. The family must be spelled as the
font's own name table spells it. If the font is not installed, set
`[font] family` to something that is, for example `Menlo`. Set
`[font] disable-ligatures = on` to draw `->` and `!=` as separate characters.

## The daily-driver argument

The features that carry a working day are here:

- Tabs and split panes, with the layout restored on launch. Drag a tab to
  reorder it, and drag a divider to resize panes
- A reloadable config file, so a change applies without restarting
- A theme browser over 602 themes, with live preview
- Copy mode, find with regex, keyboard link hints, and smart double-click
  selection of URLs, paths, addresses, and hashes
- Broadcast input for driving several hosts in lockstep
- Session recording and playback, for demos and bug reports
- Desktop notifications when a long command finishes in a pane you are not
  looking at (`notify-after`)
- Shell integration: prompt jumping, failure jumping with a red box around the
  failed command, output selection, and tab markers for command success,
  failure, and bell
- OSC 7501 program status: tab and window-title markers when a program such as
  Claude Code is working or waits for you
- Cursor style, blink, and lock as user settings and palette picks
- Kitty Graphics Protocol, sixel, and iTerm2 images, so yazi, superfile, and
  `timg` show images and video at full quality
- Full Unicode: wide characters, emoji, ZWJ joins, IME input, and UAX#9
  bidirectional text for right-to-left scripts
- `minimum-contrast`, which keeps truecolor output readable on a light theme

The rendering is GPU-accelerated, and the parser is verified against recorded
byte streams. Flicker and protocol drift are treated as bugs rather than facts
of life. The shell integration is installed with one line in your rc file. See
[Usage](Usage).

## How it compares

The honest summary: falcon is new, and its feature set is deliberate rather than
maximal. It does not have iTerm2's scripting surface or tmux control mode, and
its plugin ecosystem is nothing next to a decade-old project. What it offers
instead is a small, coherent core that holds up for a full day of work.

| Terminal         | Platforms             | Config                | Tabs / splits          | Save & restore    | Session replay | Theme count              |
| ---------------- | --------------------- | --------------------- | ---------------------- | ----------------- | -------------- | ------------------------ |
| Falcon           | macOS, Linux, Windows | INI file, live reload | Yes                    | Yes               | In-app         | 603                      |
| iTerm2           | macOS                 | Preferences, profiles | Yes                    | Yes               | Timelapse      | 20+ built-in, importable |
| kitty            | macOS, Linux          | kitty.conf            | Yes                    | No                | No             | Few built-in, importable |
| WezTerm          | macOS, Linux, Windows | Lua                   | Yes                    | No                | Yes (replay)   | importable               |
| Alacritty        | macOS, Linux, Windows | YAML/TOML             | No (no tabs or splits) | No                | No             | importable               |
| Windows Terminal | Windows               | JSON                  | Yes                    | Partial (startup) | No             | Built-in                 |
| Ghostty          | macOS, Linux          | config file           | Yes                    | No                | No             | Hundreds built-in        |

A few notes on the rows:

- **iTerm2** is the incumbent on macOS, and the standard against which falcon
  measures itself. It is mature, scriptable, and deeply integrated with macOS.
  Falcon's matching gestures: workspace persistence, iTerm2 file-transfer
  compatibility, session recording, and the same middle-click and wheel
  conventions. What falcon does not try to match is a 20-year feature
  accumulation.
- **kitty** set the bar for GPU rendering and the image protocol that bears its
  name. Falcon implements that protocol, so tools tuned for kitty behave
  identically. kitty's configuration is a full language. falcon's is a plain INI
  file.
- **WezTerm** is the multiplexer-first choice, with a Lua config and its own
  replay story. Falcon matches the pane model with a simpler config and a replay
  viewer built into the emulator itself.
- **Alacritty** is minimal on purpose: no tabs, no splits, one shell per window.
  Falcon is the opposite: the terminal to use when the layout matters and the
  config file stays human-readable.
- **Windows Terminal** owns the Windows default, with a JSON config and deep OS
  integration. Falcon is the option when you want one terminal across all three
  platforms with the same config file.
- **Ghostty** is the newest incumbent, and the closest in spirit: a small, fast,
  native terminal with a plain config file. Falcon adds workspace save and
  restore, in-terminal session replay, and a 600-theme browser with a live
  picker.

The config file is the cleanest point of comparison. `[font] family`,
`[general] theme`, and a `[keybindings]` section cover the changes most people
make, and `Cmd+Shift+,` applies them without a restart. There is no config
language to learn and no profile editor to click through.

## Getting help

The source lives at
[github.com/go-gui-org/go-term](https://github.com/go-gui-org/go-term). Report
rendering bugs with a `.gtr` recording: it reproduces the problem instead of
describing it. See [Usage](Usage) for recording.

Run the tests before you file a patch:

```bash
go test ./...
```
