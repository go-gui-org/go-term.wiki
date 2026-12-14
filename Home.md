# go-term

go-term is a terminal emulator widget for the
[go-gui](https://github.com/go-gui-org/go-gui) framework, written in Go. You put
it into an app the same way you put in a text widget. The result is a real
terminal: a shell runs on a PTY, and go-term draws it cell by cell on a
GPU-accelerated `gui.DrawCanvas`.

It runs on macOS (Apple silicon), Linux, and Windows (ConPTY). The public API
was frozen at v0.9.0. One change was made after the freeze, in v0.10.0. What is
documented is what v1.0.0 will keep. See [Embedding](Embedding) for the
contract.

## Terminal support

The escape-sequence parser is the core of the project. Modern TUIs work because
of its coverage. Each push runs CI tests against recorded byte streams, fuzzed
input, and checks that match vttest. The capability matrix is in
`docs/terminal-verification.md` in the repository.

The parser covers:

- The legacy surface: SGR and truecolor, the alternate screen, scroll regions,
  left and right margins (DECLRMM), insert and delete column, rectangular area
  operations, selective erase, and device replies
- Images: the Kitty Graphics Protocol (with Unicode placeholders and zlib
  payloads), sixel, and iTerm2 images
- Input: the Kitty Keyboard Protocol, bracketed paste, focus reports, and mouse
  reports in the SGR, urxvt, and X10 encodings
- Links and output: OSC 8 hyperlinks, OSC 52 clipboard, and synchronized output
- Shell-aware sequences: OSC 7 working-directory reports, OSC 133 semantic shell
  marks, OSC 7501 program status, and mode 2031 color-scheme notifications

One omission is deliberate: xterm's `modifyOtherKeys`. The Kitty Keyboard
Protocol is implemented, and it covers more. It reports key releases and tells
left and right modifiers apart. It also tells `Ctrl+I` from `Tab`, which is the
problem `modifyOtherKeys` level 2 was made for. The repository documents the
decision and its cost.

## Wide characters and bidirectional text

go-term handles the text that many terminals get wrong: East Asian wide
characters, grapheme clusters, emoji with ZWJ joins, variation selectors, flags,
Brahmic syllables, and full UAX#9 bidirectional text for right-to-left scripts.
A CJK character fills its two cells exactly. The grid records which cells are
wide, so reflow, selection, and copy stay correct on wrapped and right-to-left
lines.

## Falcon

Falcon is the example app that comes with go-term. It is a full terminal
emulator: tabs, split panes, workspace save and restore, a live browser over 602
color themes, session recording and replay, and a config file that reloads
without a restart. It is the reference embedder for `term/workspace` and a daily
driver on macOS. Its config and workspace are in `~/.config/falcon`.

```bash
cd examples/falcon && go run .
```

See [Falcon](Falcon) for installation, flags, and a comparison with other
terminals.

## Recent changes

The full history is in `CHANGELOG.md`. The main additions since v0.10.0:

- **Next release (on main):** left and right margins (DECLRMM, DECSLRM), insert
  and delete column (DECIC, DECDC), and faster `timg` video. The child
  environment sets `TIMG_PIXELATION=kitty`, so `timg` uses the Kitty protocol. A
  selection now stays on its text when output scrolls.
- **0.21:** drag a tab to reorder it, drag a split divider to resize panes, and
  `[font] disable-ligatures`. The help page shows mouse gestures and session
  facts.
- **0.20:** the shortcut help is a full-window page. Falcon's version lines are
  on it, below the shortcut columns. IME input shows the selected clause, and
  CJK characters fill their two cells.
- **0.16 to 0.18:** OSC 7501 program status with tab markers, smart double-click
  selection, a red box around a failed command (`term.jump-failure`,
  `term.jump-failure-next`, `Enter` to copy it), and `Cfg.IdentityVersion` in
  `TERM_PROGRAM_VERSION` and XTVERSION.
- **0.13 to 0.15:** `term.select-all` (`Cmd+A`), cheaper scrolling, X10 and
  urxvt mouse reports, right Option types layout characters on macOS, and
  `workspace.Cfg.ExtraCommands`.

## Pages

- [Embedding](Embedding): build a terminal into your own go-gui app
- [Configuration](Configuration): the user config file
- [Usage](Usage): keys, mouse, copy mode, shell integration, recording
- [Falcon](Falcon): the falcon example app, and how it compares with other
  terminals

## Repository

The source is at
[github.com/go-gui-org/go-term](https://github.com/go-gui-org/go-term). The
repository's `docs/` directory is the reference for this wiki: `docs/config.md`
is the complete config reference, and `docs/terminal-verification.md` is the
verified protocol surface.
