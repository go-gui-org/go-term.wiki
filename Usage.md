# Usage

This page covers day-to-day use of a go-term terminal. Falcon implements all of
it, and so does any other `term/workspace` embedder. Key names are the macOS and
Linux defaults. On Windows, `Cmd` becomes `Ctrl+Shift` and `Cmd+Shift` becomes
`Ctrl+Alt`. See [Configuration](Configuration) for the full Windows table.

## Help page

`Cmd+/` opens the help page. It fills the window, as the theme browser does, and
shows the shortcuts in one or two columns. Two more sections show the mouse
gestures and session facts: the theme, the font size, the shell PID, the
broadcast state, and the config path. The page is made from the live binding
table, so it always agrees with your config. Falcon shows its version lines
below the columns, and a button copies them to the clipboard.

`Escape` or `Cmd+/` closes the page. While the help page or the theme browser is
open, the tab bar is hidden and tab and pane commands do nothing.

## Tabs and panes

| Chord                                  | Action                            |
| -------------------------------------- | --------------------------------- |
| `Cmd+D` / `Cmd+Shift+D`                | Split vertically / horizontally   |
| `Cmd+[` / `Cmd+]`                      | Previous / next pane              |
| `Cmd+Ctrl+←↑↓→`                        | Resize the split                  |
| `Cmd+T` / `Cmd+Shift+W` / `Cmd+Ctrl+W` | New tab / close pane / close tab  |
| `Cmd+1`…`Cmd+9`, `Cmd+Shift+[` / `]`   | Select a tab, previous / next tab |
| `Cmd+Alt+[` / `Cmd+Alt+]`              | Move the tab left / right         |
| `Cmd+S`                                | Save the workspace layout         |

The mouse also works:

- Drag a tab left or right to reorder the tabs. The other tabs move aside to
  make a gap. A click without movement selects the tab.
- Drag a split divider to resize the panes. The pointer changes to a resize
  cursor over the divider. The grab area is 6 px wide.

New tabs and splits start in the focused pane's working directory. This needs
the OSC 7 report that the shell integration hooks send. See below.

## Copy and paste

| Chord                         | Action                                    |
| ----------------------------- | ----------------------------------------- |
| `Cmd+C` / `Cmd+V`             | Copy / paste (`Ctrl+Shift+C/V` also)      |
| `Cmd+A`                       | Select all text, scrollback included      |
| `Cmd+Shift+U` / `Cmd+Shift+Y` | Link hints: open / copy the labelled link |
| `Cmd+Shift+Space`             | Copy mode                                 |

When you release a mouse selection, go-term copies it. There is no separate copy
step for the mouse. On X11 the selection is also published as PRIMARY. A middle
click pastes that buffer. It is independent of the clipboard, so `Cmd+C` and a
mouse selection can hold two different values at the same time.

`Cmd+A` selects all text, the scrollback included. On the alternate screen it
selects only the visible screen. The view does not move.

`term.hints` puts a letter on each link in the pane. Press the letter to open
the link. `term.hints-copy` copies the URL instead. Both OSC 8 hyperlinks and
plain `http`, `https`, and `mailto` text get labels. When a link is both, the
OSC 8 destination wins. go-term opens only those three schemes, so a hostile
link cannot start an arbitrary handler.

## Find

`Cmd+F` opens the search bar. `Ctrl+R` turns regex on and off. `Enter` and
`Shift+Enter` move between matches. The bar stays open while you edit, and the
pane scrolls to each match.

## Copy mode

`Cmd+Shift+Space` starts copy mode. In copy mode you use vim keys to scroll the
buffer and select text without a mouse. No key goes to the shell, and new output
stops, so the text you select cannot scroll away. A click anywhere leaves the
mode.

| Action                      | Default                                          | Does                                       |
| --------------------------- | ------------------------------------------------ | ------------------------------------------ |
| Exit                        | `Escape` / `q`                                   | Leave copy mode                            |
| Left / Down / Up / Right    | `h` / `j` / `k` / `l`                            | Move one cell                              |
| Word forward / back         | `w` / `b`                                        | Move by word                               |
| Line start / end            | `0` / `$`                                        | Move to first column / last non-blank cell |
| Top / bottom                | `g` / `G`                                        | Move to oldest scrollback row / newest row |
| Half page                   | `Ctrl+U` / `Ctrl+D`                              | Move half a screen                         |
| Page                        | `PageUp` / `PageDown` (also `Ctrl+B` / `Ctrl+F`) | Move one screen                            |
| Select char / line          | `v` / `V`                                        | Start or cancel a selection                |
| Yank                        | `y` / `Enter`                                    | Copy the selection and exit                |
| Search forward / back       | `/` / `?`                                        | Open the search bar                        |
| Next / previous match       | `n` / `N`                                        | Move between matches                       |
| Previous / next prompt mark | `[` / `]`                                        | Move between shell prompts                 |

With no selection, `y` copies the cell under the cursor. Press `v` or `V` a
second time to cancel the selection and stay in the mode. In the search bar,
`Enter` moves the cursor onto the match and closes the bar. `Shift+Enter` does
the same backwards. `Escape` closes the bar and stays in copy mode.

The `$` and `?` defaults are US-layout `Shift+4` and `Shift+/`. On a different
layout, bind them to the keys that your keyboard sends.

## Themes

`Cmd+Shift+T` opens the theme browser: a list of every theme that the embedder
registered, with a live preview and a filter. Falcon registers the built-in
`Default` and 602 bundled themes. Type to filter, use `Up`/`Down` to move, and
press `Enter` to apply. The names are also valid for the `theme` key in the
config file. See [Configuration](Configuration).

A light theme changes falcon's window chrome to light. Applications that follow
the terminal's theme, such as neovim and delta, change their own theme.

## Command palette

`Cmd+Shift+P` opens a list of everything that you can run, with a filter. It
shows the `workspace.*` commands, the embedder's own commands (falcon adds
Settings), and the `term.*` actions of the focused pane. Type to filter, use
`Up`/`Down` to move, press `Enter` to run, and press `Escape` to clear the
filter and then to close.

Actions that you unbind are not in the list. The wheel scrolls the list but does
not move the selection, so a small mouse movement cannot change what `Enter`
runs.

## Broadcast input

`Cmd+Shift+I` sends what you type to every live pane in the active tab. While
broadcast is on, the split dividers are amber and a broadcast badge shows at the
bottom of the window. Typed keys and pastes go to all panes. Mouse reports,
selection, copy, and scrolling stay in one pane. Broadcast is never saved: a
restored workspace starts with it off.

## Selection and mouse

| Gesture            | Effect                                                         |
| ------------------ | -------------------------------------------------------------- |
| Drag               | Select by character                                            |
| Double click       | Select the word, URL, path, address, or hash under the pointer |
| Triple click       | Select the whole logical line. Drag to extend line by line     |
| `Alt`+drag         | Rectangular selection                                          |
| `Shift`+click      | Extend the selection to the click point                        |
| Middle click       | Paste, when `middle-click-paste` is on                         |
| `Cmd`/`Ctrl`+click | Open the URL under the pointer                                 |

A word is a run of non-blank characters with no punctuation class. A double
click gets a whole path, URL, or `--flag=value`, and does not stop at each `/`
or `-`.

A double click on a known kind of text selects only that text:

- A URL without its brackets or a final period: `(https://go.dev).` gives
  `https://go.dev`.
- A file path: `--out=/tmp/x` gives `/tmp/x`, and `term/grid.go:42:` gives
  `term/grid.go`. Windows paths and git remotes also work.
- An IPv4 or IPv6 address, with its port or prefix length.
- A hex hash of 7 or more digits that has both letters and numbers.
- A quoted string with its quotes, when you double-click a quote mark.

A logical line continues across soft wraps, so a triple click on one row of a
wrapped paragraph selects all of it. A fourth click goes back to character
selection.

`middle-click-paste` is on by default on Linux, which has PRIMARY and users who
expect it. It is off on macOS and Windows. Where there is no PRIMARY, the
gesture pastes the clipboard. A child that turned on mouse reporting always gets
the middle button itself.

One wheel step scrolls three rows, as in xterm, kitty, and Windows Terminal. On
the alternate screen, pagers such as less and man do not turn on mouse
reporting. There the wheel sends `Up`/`Down` keys, one for each row of scroll
distance. Full-screen applications that do report the mouse, such as vim with
`mouse=a`, get real wheel events.

## Shell integration

Some features must know where commands start and stop. Your shell tells go-term
with OSC 133 marks around each command. Until you install the hooks, these
features do nothing:

- `Cmd+Up` / `Cmd+Down`: go to the previous / next prompt
- `Cmd+Shift+E` / `Cmd+Ctrl+E`: go to the previous / next failed command
- `Cmd+Shift+O`: select the whole output of a command
- Failure ticks in the scrollbar
- `notify-after`
- The `✗` and `✓` tab markers

The hooks also send the OSC 7 report. New panes need it to start in the current
directory.

### Install the hooks

Add one line to your shell's rc file. It points at this repository's copy of the
script:

```bash
# ~/.bashrc
source /path/to/go-term/scripts/shell-integration/goterm.bash
```

```zsh
# ~/.zshrc
source /path/to/go-term/scripts/shell-integration/goterm.zsh
```

```fish
# ~/.config/fish/config.fish
source /path/to/go-term/scripts/shell-integration/goterm.fish
```

Then start a new shell.

You can source the scripts two times without a problem. They add to your
`precmd`/`preexec` chain and do not replace it. Other terminals ignore what they
send, or use it: iTerm2, kitty, and WezTerm read the same marks. One rc file
works in all of them.

Two notes:

- fish 4.0 and newer need nothing. They send all the marks themselves. The fish
  script is only for fish 3.x.
- bash can only keep a `DEBUG` trap that it can see. If you set your own
  `trap … DEBUG`, load bash-preexec before this script. The script finds
  bash-preexec and uses it, so the two do not fight over the trap.

### Failed commands

`Cmd+Shift+E` scrolls to the most recent command that exited with a non-zero
status. go-term draws a red box around that command's prompt and output. Each
failure also gets a red tick in the scrollbar. Press again to go to older
failures. After the oldest, it goes back to the newest. `Cmd+Ctrl+E` goes the
other way, to newer failures.

While the red box shows, press `Enter` to copy the boxed prompt and output to
the clipboard and go back to the prompt. That `Enter` does not go to the shell.
The box goes away when you type, paste, or start a new command.

A command whose shell sent no exit status is never a failure.

`Cmd+Shift+O` selects the output of the command under the cursor. It starts copy
mode with that selection, so `y` or `Cmd+C` copies it. On a new prompt it
selects the output of the previous command.

### Long-command notifications

Set `notify-after` in the config file. Then a desktop notification shows when a
command finishes, if the command ran for at least that long and you were not
looking at its pane. A command that finishes in the pane you look at does not
notify, because you saw it.

```ini
[general]
notify-after = 30
```

The notification gives the command and how long it ran. If the command failed,
it also gives the exit status.

### Tab markers

A tab that you are not looking at shows a marker to the left of its title:

| Marker | Meaning                                                    |
| ------ | ---------------------------------------------------------- |
| `?`    | A program is blocked and waits for you (OSC 7501)          |
| `✗`    | A command finished with a non-zero exit, or reported error |
| `!`    | The pane rang the bell                                     |
| `✓`    | A command finished, or a program reported done             |
| `…`    | A program reports that it is working (OSC 7501)            |

When a tab has more than one, it shows the highest one in the table. When you go
to the tab, the `✗`, `!`, and `✓` markers clear. `?` and `…` show the live
state, so they stay until the program changes its state. The active tab and the
window title also show `?` or `…`, because a window with one tab has no tab bar.

The `✗` and `✓` markers for commands need the shell integration hooks above.
Programs such as Claude Code send OSC 7501 themselves. Plain screen output is
not a marker: an app that redraws on a timer would mark every tab all the time.

## Session recording and replay

Record a session to a `.gtr` file and play it back through the emulator. A
recording keeps the PTY's bytes exactly, so bad output stays bad in the replay.
Keystrokes are recorded only when you turn that on, and falcon keeps it off.

`Cmd+Shift+R` starts and stops recording on the focused pane. Recordings go to
`~/.config/falcon/recordings`. The `gotermrec` CLI shows and converts them:

```bash
go run ./term/gotermrec info        session.gtr
go run ./term/gotermrec cat         session.gtr
go run ./term/gotermrec play        session.gtr
go run ./term/gotermrec export      session.gtr -cast session.cast
go run ./term/gotermrec import-cast session.cast -out session.gtr
```

`info` shows the size, the duration, and the frame counts. `cat` writes the raw
output bytes. `play` plays the recording in any terminal, with its timing.
`export` writes asciicast v2. `import-cast` changes an asciicast v2 file into a
`.gtr`: markers are dropped, resize events are kept, and the frames play one
after the other without the original timing.

Play a recording in falcon:

```bash
falcon --replay session.gtr
```

Space pauses, `+`/`-` change the speed, `.` goes one step, and `0` starts again.
`--replay` is a viewer: one pane, no tabs, no shell, and no workspace save.

A recording is the best way to report a rendering bug. It shows the problem
instead of a description of it.

## Cursor

`cursor-style`, `cursor-blink`, and `cursor-lock` in the config file set the
cursor that a pane starts with and that `reset` goes back to. The command
palette (`Cmd+Shift+P`, type `cursor`) has a row for each shape, for blink on
and off, and for the lock. A choice there applies to every open pane for the
session. The next config reload removes it. See [Configuration](Configuration).

## Font zoom

`Cmd+=` / `Cmd+-` / `Cmd+0` make the font larger, smaller, or the configured
size. The zoom is an absolute point size. A new tab gets the zoom of the pane it
came from.

## PageUp and the alternate screen

While a full-screen app has the alternate screen, plain `PageUp` and `PageDown`
go to the app. Only `Shift+PageUp` and `Shift+PageDown` scroll go-term's
scrollback. Hold Shift to talk to the terminal, not to the app.

If you bind the two scroll actions to a chord without Shift, they cannot scroll
the scrollback while the alternate screen is active. `term.scroll-top` and
`term.scroll-bottom` do not have this limit.

## Images and video

go-term shows images that programs send with the Kitty Graphics Protocol, sixel,
or iTerm2's OSC 1337. yazi, superfile, chafa, and `timg` work.

The child environment sets `TIMG_PIXELATION=kitty`, so `timg` uses the Kitty
protocol in go-term (next release). Without it, `timg` uses sixel, and the
Homebrew build of libsixel prints debug text on each frame, which scrolls a
video. A value that is already in your environment is kept. Use `[env]` to
change it.

## File transfers

Falcon saves OSC 1337 `File=` transfers to `~/Downloads`, as iTerm2 does.
Transfers are a choice of each embedder, so this is falcon's policy, not the
library's. If falcon cannot find the home directory, transfers are off. The
`DownloadDir` field in `term.Cfg` or `workspace.Cfg` sets a different folder.

## Keyboard notes

- On macOS, left Option is Meta (readline's `Alt+f`, `Alt+b`, `Alt+.`). Right
  Option types the character that your keyboard layout gives, such as `@` or `[`
  on a German layout.
- Alt on cursor, editing, and function keys is sent in xterm's modifier form
  (`Alt+Left` is `CSI 1;3D`).
- IME input (CJK and other composing input methods) works. The text after the
  cursor moves right while you compose, and the clause that you convert has a
  thick underline.
