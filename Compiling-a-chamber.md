# Compiling a chamber

To build a playable map, configure Portal 2 and its compiler tools under **Edit > Settings... > Game**. Check the game folder, compiler paths, and launch option before the first build.

Choose **Build and play puzzle** on the toolbar, or press **F9** (the default **Rebuild** shortcut). Daedalus exports the current chamber, runs the configured compile steps, and publishes the BSP under Portal 2's `maps\daedalus` folder. If **Launch after compile** is enabled, it also asks Portal 2 to open the map. You can cancel a build while it is running.

**Ctrl+P** is different: it exports a `.vmf` for use in mapping tools without building or launching the game. Keep the `.ddls` project as your editable copy; see [Project documents](Project-documents).

If a build fails, check the compiler settings and the error or diagnostics reported by Daedalus. Compiler command templates can depend on your Portal 2 installation; the **Game** settings page includes an option to import compiler settings.