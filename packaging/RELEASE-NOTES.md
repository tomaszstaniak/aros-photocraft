# PhotoCraft 0.23.1 for AROS, revision 2

The AROS port of PhotoCraft 0.23.1, an image editor. It is built from the PhotoCraft 0.23.1 release (tag `v0.23.1`), for three AROS systems.

## Downloads

| File | System |
|---|---|
| `PhotoCraft-0.23.1-r2-aros-x86_64-abiv11-pc.zip` | AROS x86_64, ABIv11 distributions |
| `PhotoCraft-0.23.1-r2-aros-x86_64-abiv1-pc.zip` | AROS x86_64, mainline ABIv1 (nightly 2026-11-24 or later) |
| `PhotoCraft-0.23.1-r2-aros-aarch64-abiv1-raspi.zip` | AROS on Raspberry Pi, AArch64 ABIv1 (nightly 2026-11-24 or later) |
| `PhotoCraft-0.23.1-r2-source.zip` | Port sources, patches, pinned inputs and build recipe |

Each package runs only on the system it was built for. `SHA256SUMS` lists the checksums. The packages can also be installed with the AROS package manager: `apkg install photocraft`.

## What is new in revision 2

Fixed: on computers whose OpenGL driver takes textures smaller than 16384 pixels a side (8192 on many graphics cards), PhotoCraft stopped right after the start with "the window loop stopped after a panic" when the `GUI_RENDERER` ToolType was `AUTO` (the default) or `GPU`. This happened with hardware OpenGL, for example on an ABIv11 distribution on a real PC. PhotoCraft now asks the OpenGL driver for its limit. With `GUI_RENDERER=CPU` the program was not affected; that setting is no longer needed as a workaround.

All three packages are rebuilt. The programs have no other changes. `PhotoCraft --version` prints `0.23.1-r2`.

With the package manager: `apkg upgrade photocraft`. Settings and data in `PhotoCraftData` are kept.

Checked for this revision, in an emulator, on AROS One 1.3 (ABIv11), the mainline x86_64 nightly of 2026-12-08 and the Raspberry Pi nightly of 2026-12-07: an upgrade from the published package with the package manager, verification, a scripted session in the window ending with Save, and removal. The OpenGL path was started on Mesa's software renderer. Hardware OpenGL with a smaller texture limit, which this revision is for, was not available for testing; reports are welcome.

## What was new in 0.23.1

This release moves from PhotoCraft 0.7.0 (preview 5) to PhotoCraft 0.23.1. For the changes in the program itself, see the release notes of PhotoCraft upstream. On the AROS side:

- Packages for mainline x86_64 and the Raspberry Pi, besides ABIv11 distributions.
- The window runs on the same engine as the other Craft programs: only the parts that changed are drawn again.
- OpenGL can draw the window. The `GUI_RENDERER` ToolType in the icon, or `--gui-renderer` in a Shell, chooses `AUTO` (the default), `CPU` or `GPU`. `AUTO` uses OpenGL only when it is not Mesa's software renderer.
- Every file choice uses the standard file requester, and a file chosen there opens wherever it is.
- Pictures can be copied and pasted through the system clipboard.
- The program takes the stack it needs itself; `Stack` is no longer needed before a Shell start.
- Settings stay in `PhotoCraftData` in the program drawer and carry over from 0.7.0.

With the package manager: `apkg upgrade photocraft`.

## Installation

Unpack the archive for your system anywhere writable and double-click PhotoCraft. From a Shell, run `PhotoCraft [--gui-renderer CPU|AUTO|GPU] [file]`. To upgrade by hand, unpack the new version to a new place and move `PhotoCraftData` into it. The archive also holds a `.arospkg` drawer with the arospkg description; after unpacking by hand it can be deleted.

`PhotoCraft --version` and the first line of `PhotoCraft.log` name the build (`0.23.1` and the target); please include them when you report a problem.

## Known limitations

- No printing: export to PDF or to pictures instead.
- The interface is in English only.
- The processor composites the document. Large documents, filters and changes of the whole window are slow on slow machines and in emulators.
- Fonts for Japanese, Korean and Chinese are not built in.
- `photocraft-cli mcp` checks the drawers given with `--automation-read-root` and `--automation-write-root` by name; a link inside them that the file system does not report as one is followed. `--bridge` and the control port (`--control`) are not available.
- The clipboard, keyboard layouts other than the US one and a start from Workbench have not been tested on AROS in this release.
- No automatic updates: install new versions with the AROS package manager or by unpacking the new archive.
- ABIv11: AROS One 1.3 has only Mesa's software renderer, so `AUTO` uses the CPU there. `GPU` works with it but draws a frame in seconds.
- Mainline x86_64: `AUTO` uses the CPU, because a program that has opened OpenGL there leaves its log file in use after it ends (seen on nightly 2026-11-10). `GPU` still opens OpenGL. Hardware OpenGL drivers have not been tested.
- Raspberry Pi: tested in an emulator only. OpenGL has not been tested on Pi hardware, so `AUTO` uses the CPU; save your work before you try `GPU`.

Licences and notices for PhotoCraft, the fonts and icons built into it and everything else linked into it are in the `Licenses` drawer of each package.
