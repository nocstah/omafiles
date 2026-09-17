# What's different in this fork

[Percius04/omafiles](https://github.com/Percius04/omafiles) with a **yazi-shaped
navigation layer** on top, plus a couple of startup and lifetime fixes. Everything
here is additive: no upstream key is rebound, no upstream feature is removed, and
every stock `Ctrl+` shortcut still does exactly what it does upstream.

Tracked as commits on the [`noc`](../../tree/noc) branch, rebased onto upstream
tags rather than carried as a patch file. `master` stays pristine upstream.

Upstream's `--selfcheck` on this branch (rebased onto upstream `master` at
**d8bde32**, 2026-09-04, the post-v1.2.0 stability/network/UX batch): **165
passed, 0 failed, 165 total** — upstream's suite plus three fork checks: the
per-pane yazi mode, the Recents view, and creation time on every listed
entry, all described below. The count includes the fixture-root trash check
from upstream [PR #30](https://github.com/Percius04/omafiles/pull/30),
cherry-picked here because without it `--selfcheck` empties the user's real
trash ([#29](https://github.com/Percius04/omafiles/issues/29)).

d8bde32 overlapped the fork in three places. Upstream now ships its own mouse
back/forward area, so the fork's was removed. It fixed the first-frame
startup crash with `Qt::SingleShotConnection`, so the fork's `shared_ptr`
fix gave way to it and only the explanation of the crash survives as a
comment. And it replaced `PropertiesPanel` with a merged `PropertiesDialog`,
so the `Created` row was re-seated on the new dialog.

v1.2 lands grid view, the duplicate finder, git status in rows, native
Properties/mount enumeration and a startup pass; everything below still holds
on top of it. Three places needed a decision rather than a merge, and each got
its own commit: the arrows (see *Keys*), the background grid's geometry in a
yazi-stance pane, and scrolloff, whose call site moved when v1.2 put a
list/grid wrapper between KeyboardShortcuts and the ListView.

Individual timing-sensitive checks can flake under machine load; a quiet run
is clean. The flake is easy to mistake for a real failure, so for reference:
on a loaded machine (load 5.7/12 cores) two consecutive runs each failed one
*different* check, both at the same ~4.1s poll ceiling — and the chmod check
that failed at 4066ms in one run passed in 60ms in the next, same fixture.
A third run on an idle machine was green. A failure that moves between runs
and sits at the poll ceiling is load, not a defect; re-run before chasing it.

## Dependency traps by distro

**Fedora.** Two found getting to a green run, both now reported (and fixed)
upstream: v1.1's archive/compress progress pipes every job through `script`
(a fake PTY), which Fedora splits into the **`util-linux-script`**
subpackage — without it every compress/extract quietly hung and six
selfchecks failed as a cascade
([PR #21](https://github.com/Percius04/omafiles/pull/21), fallback also
carried on this branch, so the fork now degrades gracefully without it).
And without **`ffmpegthumbnailer`** the P0-4 symlink selfcheck misreports
as "VULNERABLE" ([PR #12](https://github.com/Percius04/omafiles/pull/12)).

**Arch / Omarchy.** Neither Fedora trap survives the move: `script` ships in
**`util-linux`** itself (Fedora is the outlier for splitting it out), and
`ffmpegthumbnailer` is already in Omarchy's own base set
(`/usr/share/omarchy/install/omarchy-base.packages`). There is no
`qt6-multimedia-devel` to hunt for either — `qt6-multimedia` carries its own
headers, unlike Fedora's `-devel` split.

The Arch-specific trap is **`qt6-webengine`**, which is where `Qt6::Pdf`
lives here. `find_package(Qt6 REQUIRED COMPONENTS ... Pdf)` fails to
*configure* without it, so it bites before a single file compiles.
`packaging/arch/PKGBUILD` already records this (P0-5); it is repeated here
because the PKGBUILD is not what you read when building by hand.

One more, not a dependency: a `build/` directory carried over from another
distro will not reconfigure. `CMakeCache.txt` pins absolute paths
(`Qt6_DIR=/usr/lib64/cmake/Qt6` on Fedora vs `/usr/lib/cmake/Qt6` on Arch)
and CMake will not re-resolve a cached one. Delete `build/` rather than
re-running `cmake` in it.

Verified on Omarchy (Arch, Qt 6.11.2, `qt6-webengine` 6.11.2): **163/163**.

## Keys

All of these were unbound upstream. Since v1.0.0 they go through upstream's own
keybinding resolver, so they are remappable from `~/.config/omafiles/keybindings.toml`
and appear in the in-app `?` overlay like any stock binding.

| Key | Action |
|---|---|
| `←` / `→` | Up a directory / enter — mirrors `h`/`l`; steps a cell in grid view |
| `y` `x` `p` | Copy / cut / paste |
| `d` | Trash (same confirm dialog, still undoable) |
| `Shift+D` | Delete permanently — same confirm, no undo pushed |
| `.` | Toggle hidden files |
| `f` | Filter *this* folder, without the global search taking over |
| `z` | Zoxide jump — silent no-op if zoxide isn't installed |
| `v` | Visual (sticky range) selection |
| `m` | Cycle line info: none → meta → perms → owner |
| `Shift+P` | Toggle yazi mode (see below) |
| `1`–`9` | Jump straight to a panel |
| `g` + letter | Jump: `h` home, `d` Downloads, `o` Documents, `c` ~/.config, `p` Projects, `m` Music, `i` Pictures, `v` Videos, `t` Trash, `e` Recents, `r` / |

`Alt+←`/`Alt+→` still navigate history, not directories — the plain arrows only
bind with no modifier held, which is what keeps those two apart. The mouse's
back/forward thumb buttons navigate the same history, anywhere in the window
(upstream's own implementation since d8bde32; the fork carried one before).

Since v1.2 the arrows carry upstream's `move_left`/`move_right` actions rather
than a second binding on `go_up`/`open`: v1.2 gave bare `←`/`→` to grid-cell
movement, one key resolves to exactly one action, and racing the declaration
order would only have killed whichever entry came second. So the two actions
now do the grid step in grid view and fall through to up-a-directory / enter
everywhere else. `h` and `l` are untouched in both views.

## Behaviour

**Yazi mode** (`Shift+P`, on by default) switches a pane's layout at once
rather than toggling one column: parent column and preview in, list width
locked, and a `YAZI ·` marker in the status line. It's one switch because the
three columns only make sense together — toggling them separately just produced a
four-pane hybrid, and leaving the mode has to put the columns away too or "off"
looks like yazi mode with a sidebar bolted on.

The mode is **per pane**: `Shift+P` toggles only the focused pane, each pane
remembers its stance like it remembers its history and scroll, and the stance
survives restarts with the session. A background pane keeps painting its full
three-column layout — parent column, list, and the exact preview it showed
when it was last focused (the content is snapshotted with the tab, so nothing
is re-requested) — so a focus change moves **only** the accent frame and the
badge fill, never the columns. The one exception is the sidebar — it's global
chrome, and since focus follows the mouse here, letting it track the focused
pane would reflow the whole window on mouse travel. So it follows a
window-level rule instead: the sidebar shows only while *every* pane is plain,
changing only on an explicit `Shift+P`, never on hover.

**The parent column** lives *inside* the active panel, not as a panel of its own:
panels here are independent workspaces and hovering one switches the active tab,
so a parent-as-panel would hijack your path just by crossing the mouse. It
collapses where a parent would be a lie (at `/`, inside an archive, in the trash)
and forces hidden files when the current folder is itself a dotfile — otherwise
standing in `~/.config` highlights nothing.

**Scrolloff (4 rows).** Upstream scrolls only once the cursor would leave the
view, which pins it to the top or bottom line so you move blind into whatever is
coming next.

**Directories preview as a listing** — yazi's third column. Upstream closes the
preview outright on any folder row, so browsing with it open collapses the layout
constantly.

**A real Recents view**, macOS-style. The sidebar's RECENT section only ever
teased a handful of names; clicking its header (or `g e`) now opens Recents
as a full virtual location in the pane — every row in true most-recent-first
order (history deepened from 20 to 300 entries, timestamped), the parent
folder as each row's second line, preview working, and yazi's `f` filter
narrowing it live. Enter opens the file (and re-bumps it); folders navigate;
the context menu swaps to Open / Open containing folder / Remove from
Recents, and real-file operations (rename, trash, paste…) are inert here —
it's a view of history, not a folder. Built trash-style on a sentinel path,
so panes, history, per-pane stances and the session all treat it as just
another location.

**Per-directory cursor memory.** Re-entering a folder puts the cursor back where
you left it. Session-lifetime, deliberately not persisted.

**`goUp()` lands on where you came from** rather than the top of the parent, and
sets the selection anchor too, so a `Shift`-range starts from the right row.

**Marks survive navigation.** A real multi-selection becomes marks when you leave
a folder; a single selection is just the cursor, so persisting it would mark every
folder you walked through. Copy and cut act on marks ∪ current selection —
**delete deliberately does not**, because the confirm dialog lists names from one
folder and a cross-directory delete could remove things it never showed you.

**The active panel is marked loudly; the inactive ones recede gently.**
Strong treatments of the inactive panels (heavy dim, grayscale, a darkened
ground) cost readability on exactly the panels you keep open to glance at,
so those stay at upstream's slight 0.72 fade — and the active panel carries
the real cues instead: its header rule turning accent, and a Hyprland-style
accent focus frame drawn in the panel gap — the same border the WM puts around
the focused window, so it parses without thinking. No tint over the active
card: every wash tried there read as a smudge rather than as focus, and the
frame carries the cue on its own. Every panel header also grows a small
number chip showing the `1`–`9` key that jumps to it, accent-filled on the
active panel and hollow on the rest. All of it appears only while several
panels are up; a lone panel keeps the stock look exactly.

**Compact mode** also skips folder-item counting while it's on, since nothing
draws the result: counting stats every child of every visible folder. Measured on
`/usr/share`, 10 cursor moves — 22 ticks compact vs 36 not.

**Per-filetype row and icon colour**, read from a `[filetype]` section of
`shell.toml`. Every lookup falls back to the plain row colour, so a missing
section degrades to upstream's look rather than breaking.

**Sort by creation date.** `s` cycles Name → Size → Modified → Created → Type
(upstream had no Created, and its Date is now labelled Modified since there are
two). The scanner reads it through `statx`, which replaces the `lstat`/`stat`
pair at the same syscall count; filesystems that report no birth time yield 0
and the sort falls back to name order. While the Created sort is active the
row subtitle shows the creation time instead of the modification time, and
Properties gains a Created row wherever the filesystem has one. Sent upstream
as [#24](https://github.com/Percius04/omafiles/pull/24).

**"New folder" in the file picker.** The portal Save/Choose-folder dialog
grows the macOS button (`+ 󰉋`, next to Save) plus `Ctrl+Shift+N` working
from inside the name field: it opens the same inline creation row the rest
of the app uses, the freshly created folder is **entered automatically**
(it's the destination — that's why you made it), and focus returns to the
name field so Enter saves right there.

## Startup

`omafiles --preload` becomes the single-instance server without showing a window,
so the expensive part of startup is paid once at login instead of on the first
launch you actually wait for. Launching from another app then travels the
single-instance socket instead of cold-starting.

```sh
cp packaging/omafiles-preload.service ~/.config/systemd/user/
systemctl --user enable --now omafiles-preload.service
```

Closing the window on a preloaded instance **hides** it instead of quitting, so
the process stays warm for the next launch. Without that, the first launch after
any close paid a full cold start again — and since quitting is a *clean* exit,
`Restart=on-failure` never brought it back either, so it stayed cold from then on.

Three things had to change for that to actually feel instant, because a warm
instance alone was not enough:

- the forwarding invocation used to construct a whole `QGuiApplication` — Wayland
  connection, platform plugin, fontconfig — just to write one string to a socket
  and exit. It now hands over via a raw `AF_UNIX` write before any Qt GUI init.
- a preloaded window that is never shown has no scene graph and no Wayland
  surface, so the first `show()` paid for all of it. It is shown once at startup
  and pulled back on its first frame.
- opening the folder ran *before* the window reached the screen, and the
  compositor shows nothing until the first frame arrives. The path is now opened
  from `onFrameSwapped`, so the window appears first and fills in immediately
  after.

Measured on a real session by polling `hyprctl clients` for the window actually
appearing: **~0.41–0.45s**, from ~1.24s with preload alone and a cold start of
~1.2–1.6s (fontconfig init, the QML engine, and a startup `lsblk`/`findmnt` mount
scan).

This does **not** speed up the xdg-desktop-portal Save/Open dialogs. Those bypass
the single instance by design — the portal helper treats the launched process
exiting as "dialog cancelled", so a stub that forwarded and exited would cancel
the dialog before you saw it.

## Sent upstream

| | |
|---|---|
| [#9](https://github.com/Percius04/omafiles/pull/9) | `PreviewProvider` use-after-free — a pool worker calling `invokeMethod` on the destroyed singleton, the one sibling class the v1.0.0 concurrency pass didn't cover |
| [#11](https://github.com/Percius04/omafiles/pull/11) | `"."` couldn't be bound from `keybindings.toml` — it parsed to null and was silently dropped |
| [#12](https://github.com/Percius04/omafiles/pull/12) | The P0-4 symlink check reported `VULNERABLE` on any host without the optional `ffmpegthumbnailer` |
| [#19](https://github.com/Percius04/omafiles/pull/19) | An anchored `EmptyState` inside a `Column` stopped the positioner permanently, so every later preview painted at y:0 |
| [#20](https://github.com/Percius04/omafiles/pull/20) | Background-pane navigation dropped the tab's other saved fields — fixed upstream in d8bde32 with the same `Object.assign`, so no longer carried |
| [#21](https://github.com/Percius04/omafiles/pull/21) | Compress/extract hung silently wherever `script` (util-linux) isn't installed |
| [#24](https://github.com/Percius04/omafiles/pull/24) | Sort by creation date — `statx` in the scanner, `Created` in the `s` cycle, the palette and Properties |
| [#10](https://github.com/Percius04/omafiles/issues/10) | This layer, offered upstream in whatever pieces are wanted |

The first six were still open at v1.2.0, so each is still carried here — v1.2 rewrote
`PreviewPanel` around the same class of layout bug #19 reports (mutually
exclusive content kinds moved out of the `Column` into a plain `Item`) without
moving the `EmptyState` itself, so that fix is re-seated on the new structure
rather than dropped.

## Building

Unchanged from upstream:

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
ninja -C build
cmake --install build
```
