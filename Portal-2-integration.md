# Portal 2 integration

Portal 2 integration is optional. Daedalus works as a standalone editor; install the integration only if you want to open and use Daedalus from Portal 2's Puzzle Maker.

The Windows setup installer can install the integration after it finds Portal 2. Portable ZIP users must install it manually:

1. Close Portal 2. If `<Portal 2>\bin\d3d9.dll` already exists, do not overwrite it; remove the incompatible file before installing.
2. Copy `integrations\portal2\daedalus_portal2.dll` and `daedalus_portal2.vdf` into `<Portal 2>\portal2\addons`.
3. Copy `integrations\portal2\d3d9.dll` into `<Portal 2>\bin`.
4. Create `<Portal 2>\portal2\addons\daedalus_portal2_path.txt` containing the full path to the portable package's `bin\daedalus.exe`.
5. Restart Portal 2.

**WARNING**: Daedalus' Portal 2 integration does not work in fullscreen mode; use borderless windowed instead. The integration also does not work with vulkan.

***

To use Daedalus without this integration, start it normally and set the Portal 2 folder under **Edit > Settings... > Game**.