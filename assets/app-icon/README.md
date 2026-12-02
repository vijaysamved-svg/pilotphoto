# PilotPhoto app icon

A **nine-tailed kitsune with a brow diamond**: an engraving portrait, seated, looking back at the
viewer, in the DeskPilot apps' owl-template framing (full-bleed field, head and body filling the
tile, tails running off the edges).

## Palette

Exactly three colours:

| Colour | Hex | Used for |
|---|---|---|
| Ink | `#0b0b0c` | line work and contours |
| Paper | `#efe9dc` | the figure |
| PilotPhoto blue (app colour) | `#2f7bf5` | the full-bleed field |

## Geometry

A 512-unit tile (`viewBox="0 0 512 512"`), rounded square with `rx=112`, no border. The macOS
renders pad it onto Apple's 824/1024 icon grid; the Windows and Linux renders use the whole tile,
as the other DeskPilot apps do.

## Provenance

The owner's original drawing, made in DeskPilot (2880 px, engraving style, keyed to the palette),
vectorised. License: see `LICENSE.txt`.

## Files

- `pilotphoto.svg`: canonical master (traced at 2048 px).
- `pilotphoto-small.svg`: lighter trace (traced at 1024 px); also the hicolor scalable icon.
- `pilotphoto-1024.png`: 1024 px render on the macOS grid.
- `pilotphoto.icns`: macOS bundle icon (`CFBundleIconFile`).
- `pilotphoto.ico`: Windows icon, 16–256 px, embedded in the `.exe` by `apps/pilotphoto/build.rs`.
- `hicolor/<size>/apps/com.deskpilot.pilotphoto.png` (16–512) and `hicolor/scalable/...svg`:
  Linux icon theme.

The app also sets the window icon and Wayland app ID at runtime (`apps/pilotphoto/src/app_icon.rs`,
`main.rs`). On Windows the taskbar shows the icon of the Start Menu shortcut that launches the
exe, so the MSI's `<Icon Id>` keeps the `.exe` extension (ICE50); `app_icon.rs` documents the
details and tests the `.ico` sizes and the WiX icon references.

## Regenerate

Replace `pilotphoto.svg` (and `pilotphoto-small.svg`), then run `packaging/icons.sh`. It needs
`resvg`, plus `iconutil` on macOS; the `.ico` is packed by `cargo xtask ico`.

## Nightly channel

The nightly derivatives keep the foreground artwork, alpha and Mac padding unchanged. Only the
background contribution changes from the stable blue to the selected deep background. There is
no letter badge or crescent; the app and Launcher also identify the channel in text.

`pilotphoto-nightly.png` and its nine-frame ICO use the existing own256 master. The separate
`pilotphoto-nightly-1024.png` and eleven-slot ICNS use the actual padded Mac1024 master, not an
upscale. Input/output hashes, the palette-fit recipe and container sizes are recorded in
[`nightly-provenance.json`](nightly-provenance.json). Stable source files are not recoloured.
The old N-marked private Windows isolation package is separate and is not rebuilt for this art.
