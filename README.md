# runeterm

A terminal for Linux built on [Rune](https://github.com/anomalyco/rune) for the window, layout
and animation, and [libghostty-vt](https://github.com/ghostty-org/ghostty) 1.0 for the terminal
itself. Each window is a [spooky](spooky/) session: the daemon owns every pty, so splits and tabs
outlive the window and come back after a reboot.

![runeterm with three splits: helix, a git log and the test suite, and the session sidebar](assets/screenshots/splits.png)

## Features

- **Sessions that survive.** spooky keeps every shell running when the window closes; open the
  session again (or after a reboot) and the tabs and splits come back as they were. Each session
  gets a two-word name, its own animal and its own accent colour.
- **Splits as surfaces.** Every split is a rounded, shadowed Rune surface, with the grid drawn
  into it by its own wgpu pipeline. Splits can be zoomed, minimized to a pill, or floated above
  the others, and a floating split can be pinned so it stays in view on every tab. The focused
  split carries the session's animal in its title bar, and it stands off the window on a
  deeper shadow with a light of the accent under it that flares when focus moves. The title
  bar's height and colours are yours to set (`split-header-height`,
  `split-header-background`, `split-header-foreground`), and Ghostty's
  `unfocused-split-opacity` and `unfocused-split-fill` dim the others, if you want that too.
- **A command palette.** Alt+P lists every action with its key; type to filter. Settings
  are there too: font size, line height, how far the size may relax to fill a split, font
  weight and width, padding and cursor style each open a list whose values show in the
  terminals as you arrow through them (Enter saves to the config, Esc puts it back), and
  copy on select, confirm close and notifications switch on and off. "Edit config" opens
  the config beside the split and reloads it when the editor closes.
- **Exposé.** Alt+Tab shows every tab side by side as a live miniature of its layout.
  Click a split, or move to one with the arrows (or hjkl, to the split that way on screen,
  across tabs too; Alt+Tab steps through them in order) and Enter, to go to its tab with it
  focused. The splits keep their size: a thumbnail is the
  split drawn smaller, so nothing running in it is resized.
- **Splits move between tabs.** Alt+Shift+2 sends the split to tab 2 (beside its split,
  floating if it floated); Alt+Shift+0 gives it a tab of its own.
- **Ghostty's config.** The config uses Ghostty's syntax (`keybind` lines too), and the first
  run writes it from Ghostty's: font, colours, cursor and custom shaders, cursor shaders too.
- **Real text rendering.** Text is shaped, so ligatures show as in Ghostty, with
  `font-feature`, `font-style`, `font-variation` and made-up bold and italic for families that
  lack them. Kitty graphics, box drawing drawn to the cell, colour emoji and font fallback.
- **Variable fonts, weight and width.** Pick a variable font's weight (Thin to Black) for
  regular and bold text, and its width (Condensed to Expanded) for all of it, from the palette:
  each shows in the terminals as you arrow through, Enter keeps it and Esc puts the old one
  back. Weights and widths come from the family's variable file even when its static faces are
  installed too, the cells narrow or widen with the width, and a family with no italics gets
  slanted ones at the same weight.
- **Fast.** It keeps up with the pty end to end, through spooky too (see
  [Performance](#performance)).

<table>
  <tr>
    <td><img src="assets/screenshots/palette.png" alt="The command palette, filtered to split actions, with each action's key"></td>
    <td><img src="assets/screenshots/floating.png" alt="A floating split pinned above the others, marked with a pin in its header and the sidebar"></td>
  </tr>
  <tr>
    <td align="center">The command palette (Alt+P)</td>
    <td align="center">A floating split, pinned across tabs</td>
  </tr>
</table>

![The command palette at work: typing to float the editor split, pin it, open a new tab with it still in view, and go back to the first tab](assets/screenshots/palette.gif)

Everything above is a few keystrokes from the palette: Alt+P, a word or two, Enter. Here it
floats the editor, pins it, opens a new tab (the pinned split comes along) and goes back.

![The same splits with the sidebar collapsed to a rail of the session, the time and the tabs](assets/screenshots/rail.png)

With the sidebar collapsed (Alt+/, or `sidebar = hover`), it shrinks to a rail of the session's
badge, the time, the battery and a tile per tab, and opens over the splits on hover.

![runeterm in light mode: the same splits and sidebar on light surfaces, with helix in a light theme](assets/screenshots/light.png)

Light mode (`theme = light`, or the sun in the sidebar) switches the chrome and the terminal
colours together; the light colours are `light-background`, `light-foreground` and
`light-palette` in the config.

## Build

libghostty-vt is built once into `vendor/`:

```sh
git clone --depth 1 --branch vt-1.0.0 https://github.com/ghostty-org/ghostty vendor/ghostty
(cd vendor/ghostty && zig build -Demit-lib-vt -Doptimize=ReleaseFast --prefix "$PWD/../ghostty-vt")
cargo build --release -p runeterm
```

Set `GHOSTTY_VT_PREFIX` to use a libghostty-vt installed elsewhere. Building the bindings needs
libclang.

Sessions need the `spooky` in [`spooky/`](spooky/), which accepts several controllers. Build it
after libghostty-vt with `cd spooky && zig build -Doptimize=ReleaseFast` (see its README).
Without a daemon, runeterm runs plain local shells (`RUNETERM_LOCAL=1` forces that).

## Use

- `runeterm` opens a new session, first asking whether to open one of the detached or saved
  sessions instead, if there are any (arrows to choose, Enter to open, Esc for a new one).
  `runeterm attach NAME` opens one straight away.
- Rename a session from the picker (the pencil on its row) or by double-clicking its name in
  the sidebar. Change its animal by clicking it, or by right-clicking the badge.
- Mouse: drag to select (twice for a word, three times for a line), middle-click pastes the
  selection, Ctrl+click opens links, and dragging the gap between splits resizes them. Programs
  that use the mouse get it; hold Shift to select instead.
- Scrolling is smooth: the grid follows a trackpad to the pixel and coasts on after a flick, a
  mouse wheel's notches glide in, and it settles on a whole line.
- Crashes are logged to `~/.local/state/runeterm/crash.log`.

### Keys

| Key | Action |
|---|---|
| Alt+P | Command palette |
| Alt+[ / Alt+- | Split right / down |
| Alt+H/J/K/L | Focus the split to the left / below / above / right |
| Alt+Shift+H/J/K/L | Swap with that split |
| Alt+W/A/S/D | Resize |
| Alt+Z or Alt+Enter | Full screen (zoom the split) |
| Alt+M / Alt+Shift+M | Minimize / bring back the last minimized split |
| Alt+F | Float or dock |
| Alt+Shift+F | Pin a floating split across tabs |
| Alt+X | Close the split |
| Alt+T, Alt+1 to 9 | New tab, go to a tab |
| Alt+Tab | Exposé: every split of every tab; click one (or arrows and Enter) to go there |
| Alt+Shift+1 to 9 / Alt+Shift+0 | Move the split to that tab / to a new tab |
| Ctrl+= / Ctrl+- / Ctrl+0 | Bigger / smaller text for now, back to the config's size |
| Alt+/ | Pin or unpin the sidebar |
| Alt+E | Open the scrollback in an editor (`scrollback-editor`) |
| Alt+R | Reload the config |
| Ctrl+Shift+C / V | Copy / paste |

Rebind them in the config, as in Ghostty: `keybind = alt+n=minimize`, `keybind = alt+m=unbind`
to give a key back to the terminal, `keybind = clear` to drop every default. A new config lists
every default with each action's name, and the palette has the actions that have no key yet
(next and previous tab, sessions, rename, light or dark).

### Configuration

Settings live in `~/.config/runeterm/config`, written from Ghostty's on the first run; Alt+R
reloads it. Beyond Ghostty's colours, cursor and shaders:

- **Fonts.** `font-family`, plus per style `font-style`, `font-style-bold`, `font-style-italic`
  and `font-style-bold-italic` (a face by name, such as `Light` or `Medium Italic`, or `false`
  for the regular face) and `font-family-bold`, `-italic` and `-bold-italic`.
  `font-feature = -calt, -liga` turns ligatures off, and `ss01` turns a stylistic set on.
  `font-variation` (and `-bold`, `-italic`, `-bold-italic`) sets a variable font's axes
  (`wght=450, wdth=87.5`). A width (`wdth`) is every style's, since they share the cells: set
  it once, and the cells narrow or widen with it. The palette's "Font weight…", "Bold font
  weight…" and "Font width…" list the font's values (Light, SemiCondensed…) and show each in
  the terminals as you arrow through them; Enter saves it as `font-variation` (or `-bold`),
  Esc puts the old one back. Axes use the family's variable file even when fontconfig would
  pick a static face, and a style's static face (`font-style = Light`, the family's Bold)
  keeps its weight there. A family with no bold or italic face gets a made-up one, emboldened or slanted;
  `font-synthetic-style = false` (or `no-bold`, `no-italic`, `no-bold-italic`) turns that off.
- **Fit.** `font-size-fit = 3%` lets the line height (and, if that's not enough, the font size)
  move by up to that much, so the lines fill the splits with no blank strip under the last one.
  Dividers snap to whole lines and columns once you let go of them, so a split never ends in a
  part of a line.
- **Sidebar.** `sidebar = pinned` or `hover`, its widths, and whether it shows the time, the
  battery and `user@host`. `sidebar-background` and `light-sidebar-background` colour it (the
  rail, pinned and open alike) in dark and light mode; unset, the window shows through.
- **Appearance.** `theme = dark` or `light`, `accent`, and `accent-colors` for the swatches.
  Each session's accent is picked so no two sessions share one.

## Performance

`runeterm --bench` measures the hot paths in a few seconds, without a window. On a laptop
(release build, libghostty-vt 1.0.0):

| | |
|---|---|
| Parsing plain lines | 266 MB/s |
| Parsing coloured `ls`-style lines | 150 MB/s |
| Parsing full-screen redraws (htop-like) | 424 MB/s |
| Building a full 200x60 frame (6,400 quads, shaped) | 1.18 ms |
| Building a frame with one changed line | 0.037 ms |
| `seq 1 2000000` through a bare pty to /dev/null | 26.2 MB/s |
| ... into runeterm on a local pty | 27.6 MB/s |
| ... into runeterm through spooky | 28.1 MB/s |

Parsing runs 5 to 15 times faster than a pty delivers, a full redraw uses about a seventh of a
120 Hz frame (GPU time not included), and end to end runeterm keeps up with the pty itself,
through spooky too.

The screenshots are rendered headless from scenes in `crates/runeterm/src/ui.rs`:
`runeterm --scene readme --snap splits.png --size 1600x1000` (also `readme-rail`,
`readme-palette` and `readme-float`), run from the repository; the light one is `readme` with
`theme = light`. The palette GIF is recorded from the same scene with
`--script assets/screenshots/palette-demo.json --video palette.mp4 --duration 12 --keys`.

## License

MIT, see [LICENSE](LICENSE). spooky started as part of a fork of
[Ghostty](https://github.com/ghostty-org/ghostty), which is MIT licensed too.
