# FAQ

### Does Daedalus need Portal 2?

Yes. Daedalus can run in a standalone mode, but it reads game assets and compiler tools from an installed Portal 2 folder. Set that folder in **Edit > Settings... > Game**. The optional [Portal 2 integration](Portal-2-integration) allows Daedalus to be used from inside Portal 2.

### Can I open a Puzzle Maker chamber?

Use **Import original** and choose its `.p2c` file. Daedalus imports supported chamber data into the editor; save the result as a `.ddls` project. It does not save back to the `.p2c` format, and some PETI-specific behavior may not carry over.

### Which file should I keep?

Keep the `.ddls` project to continue editing. A `.vmf` is an export for mapping tools, and a compiled `.bsp` is the playable map. See [Project documents](Project-documents) and [Compiling a chamber](Compiling-a-chamber).

### Why are items or models missing?

Check that the Portal 2 folder points to the game installation, not a subfolder. If the path is correct, verify Portal 2's files in Steam and include Daedalus's error message in a bug report. Daedalus depends on BEE2-items, so ensure you have installed it correctly and added the resource path in **Project / Item packages > Resource paths**.

### Why can't I use Daedalus in puzzlemaker mode without an NVIDIA GPU?

Daedalus uses an OpenGL rendering backend that is not inherently compatible with Portal 2's Direct3D 9 rendering pipeline. To answer simply, Daedalus overcomes this using OpenGL-DX interoperability feature that NVIDIA GPUs provide. Support for other GPUs may be possible and will be considered in the future.

### Is Daedalus an official Valve tool?

No. Daedalus is an independent project and is not affiliated with Valve.