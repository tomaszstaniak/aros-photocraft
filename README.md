# PhotoCraft for AROS

An AROS port of [PhotoCraft](https://github.com/storytold/photocraft), an image editor with layers, masks, painting, adjustments and filters. It opens and saves Photoshop documents (PSD and PSB) and common picture formats, and comes with a command-line program for the same work.

## Download and run

[Download 0.23.1 (revision 2)](https://github.com/tomaszstaniak/aros-photocraft/releases/tag/v0.23.1-r2) for one of these systems, or install `photocraft` with arospkg:

| Package | System |
|---|---|
| `PhotoCraft-0.23.1-r2-aros-x86_64-abiv11-pc.zip` | AROS x86_64, ABIv11 distributions |
| `PhotoCraft-0.23.1-r2-aros-x86_64-abiv1-pc.zip` | AROS x86_64, mainline ABIv1 (nightly 2026-11-24 or later) |
| `PhotoCraft-0.23.1-r2-aros-aarch64-abiv1-raspi.zip` | AROS on Raspberry Pi, AArch64 ABIv1 (nightly 2026-11-24 or later) |

Each package runs only on the system it was built for and includes PhotoCraft and `photocraft-cli`. Unpack the archive anywhere writable and double-click the PhotoCraft icon; from a Shell, run `PhotoCraft [file]`. The program takes the stack it needs itself. `ReadMe.txt` in the drawer describes installation, the command line, the clipboard and the interface renderer.

## Known limitations

There is no printing, the interface is in English only, and the processor composites the document, so large documents are slow on slow machines and in emulators. The Raspberry Pi build was tested only in an emulator. The [release notes](packaging/RELEASE-NOTES.md) list the rest.

## Build from source

This repository contains source revisions, AROS patches and build scripts. See [Building](docs/development.md), [Patch workflow](docs/patching.md) and [Source revisions](upstreams.json). The window, clipboard, file requesters and start-up code use [egui-aros](https://github.com/tomaszstaniak/egui-aros), pinned in `upstreams.json`, which also holds the build tools shared by the Craft ports; the Rust standard library for AROS comes from [rust-aros](https://github.com/tomaszstaniak/rust-aros).

The repository holds the build recipe and patches; the source archive of each release adds the pinned upstream inputs. Licenses and author notices are in the source and application archives.

The first AROS port of PhotoCraft, with its Intuition shell, was made by Nick Andrews (Kalamatee) in the [AROS ports repository](https://github.com/aros-development-team/ports/tree/master/graphics/photocraft); egui-aros grew out of that shell.
