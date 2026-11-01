## What you need

Windows 10 version 1809 or later, a 64-bit PC, and a graphics driver with OpenGL support. Install Portal 2 separately; Daedalus uses its Puzzle Maker assets.

## Install

Check [Releases](https://github.com/DaedalusTools/Daedalus/releases) for available builds (None yet).

For an **installer** build, run the setup file. It doesn't need admin access.

For a **portable** build, extract the whole ZIP to a writable folder, then run `bin\daedalus.exe`. Keep the extracted folders together. You don't need to install Python or any development tools. Portable builds still store preferences and caches in your Windows user profile; those settings don't travel with the ZIP. Uninstalling Daedalus leaves your projects and preferences in place.

Builds are unsigned, so your antivirus might flag it. Download only from the project's release page. If the release includes `SHA256SUMS.txt`, you can use it to check that your download is intact.

## Point Daedalus at Portal 2

Daedalus will try to discover your Portal 2 installation in the usual places. However, if that doesn't work, open **Edit > Settings... > Game** and use **Browse...** to choose the Portal 2 installation folder. This is the outer `Portal 2` folder, usually inside Steam's `steamapps\common`, not the `portal2` folder inside it.

The first launch can take longer while game assets are prepared. Wait for the loading window to finish before using the editor.

## Your first chamber

Start with **File > New**. Shape the room, then add items from the palette on the left. [Editing a chamber](Editing-a-chamber) covers the controls.

Use **File > Save** or **Ctrl+S** to save a `.chamber.json` project. Open it again with **File > Open** or **Ctrl+O**. Use **Save As...** when you want to keep the original and work on a separate copy.

**File > Export VMF** creates a map for use with mapping tools. A VMF is not a playable map or a replacement for your saved chamber, so save the project too. Full map compile including asset packing is coming soon.
