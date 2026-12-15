# Project documents

Daedalus projects use the `.ddls` extension. They store the editable chamber and are the files to keep if you want to continue working later. Use **File > Save** or **Save As**; the **My Chambers** library can also open, copy, rename, and delete local projects.

To bring in a Portal 2 Puzzle Maker chamber, choose **Import original** and select a `.p2c` file. Import creates a Daedalus chamber; save it as `.ddls` to keep editing. Daedalus does not save projects back to `.p2c`, and not every PETI-specific property or behavior is guaranteed to transfer.

**Export VMF** writes a separate `.vmf` map for mapping tools. It is not a replacement for the `.ddls` project. To make a playable map, use [Build and play](Compiling-a-chamber); the resulting `.bsp` is game output, not the editable source.

Daedalus reads Portal 2 assets from the configured game installation rather than copying them into the project. Keep Portal 2 configured when reopening projects that use installed items.