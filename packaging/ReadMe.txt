PhotoCraft @VERSION@ for AROS
===========================

PhotoCraft is an image editor: layers and masks, painting and retouching,
selections, adjustments and filters, text and shapes. It opens and saves
Photoshop documents (PSD and PSB), PhotoCraft's own format and common
picture formats such as PNG, JPEG, TIFF, WebP and GIF. This is its AROS
port, based on PhotoCraft @UPSTREAM_VERSION@.

This package is for: @SYSTEM@.
It does not run on other AROS systems; use the package made for yours.

The drawer holds two programs:

  PhotoCraft       the image editor
  photocraft-cli   the command-line program: shows a document's details,
                   converts between formats, runs editing commands on a
                   file, processes whole drawers and serves an MCP
                   automation interface over standard input and output

Installation
------------

Unpack the archive anywhere writable, for example to Work:. It creates the
drawer PhotoCraft and its icon. Both programs use only libraries that come
with AROS; nothing in the system is replaced or added.

To upgrade by hand, unpack the new version to a new place (not over the old
drawer), then move the drawer PhotoCraftData from the old PhotoCraft drawer
into the new one to keep your settings, presets and recovery data.

Starting
--------

Workbench: double-click PhotoCraft. The program takes the stack it needs
itself; it also works from a Shell with the default stack.

Shell:

  PhotoCraft [--gui-renderer CPU|AUTO|GPU] [--window WxH] [file ...]

Files named on the command line are opened at start. Open, Save As and the
other file choices use the standard file requester. To close PhotoCraft, use
the window's close gadget; with unsaved changes it asks whether to save
them. Documents left unsaved when PhotoCraft stopped unexpectedly are
offered again at the next start.

  photocraft-cli info picture.psd
  photocraft-cli convert picture.psd picture.png
  photocraft-cli run photo.jpg --cmd image.adjustments.invert --out out.png
  photocraft-cli --help

photocraft-cli mcp runs an MCP server on standard input and output for a
client that starts it as a child process. Give it the drawers it may read
and write with --automation-read-root and --automation-write-root.

Settings and log
----------------

Settings, presets, recovery data and the log file PhotoCraft.log are kept
in the drawer PhotoCraftData inside the PhotoCraft drawer; it is created at
the first start. PhotoCraft 0.7.0 for AROS used the same drawer, so its
settings carry over. The variable PHOTOCRAFT_CONFIG_DIR names another data
drawer and PHOTOCRAFT_LOG another log file.

Clipboard
---------

Text and pictures are exchanged with other programs through the system
clipboard; pictures as ILBM.

Interface renderer
------------------

The ToolType GUI_RENDERER in the program's icon, or the Shell argument
--gui-renderer, chooses how the interface is drawn. A Shell argument takes
priority; the icon is not read when the program is started from the Shell.
Values ignore letter case.

  AUTO  OpenGL if it opens and is not Mesa's software renderer, otherwise
        CPU; the reason is written to PhotoCraft.log (default)
  CPU   the processor draws the interface; OpenGL is not opened
  GPU   OpenGL (the software renderer too), or the program stops with an
        error

The document itself is always composited by the processor.

Known limitations
-----------------

@LIMITATIONS@

Licences
--------

PhotoCraft is available under the MIT license or the Apache License 2.0, at
your option. The texts, the licences of the fonts and icons built into the
programs, and the licences of everything linked into the programs are in
the Licenses drawer. BUILD.txt identifies this build.

PhotoCraft: https://github.com/storytold/photocraft
AROS port: https://github.com/tomaszstaniak/aros-photocraft
