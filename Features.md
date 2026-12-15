# Daedalus-specific features

This page lists additions and changes compared with Portal 2's stock Puzzle Maker (PETI). It does not repeat common tools such as placing items, changing surface materials, or making connections.

## Editing enhancements

- **More flexible terrain tiles:** Subdivide and merge selected surfaces. Merged tiles can use boundaries that do not line up with the standard 128-unit grid.
- **Movable antlines:** Drag antline handles to reposition a connection's visual path independently.
- **Expanded palette:** Search for items, scroll beyond PETI's original 4-by-8 palette, and use the palette without its bottom strip.

See [Shaping the room](Shaping-the-room), [Connecting items](Connecting-items), and [Placing items](Placing-items) for details.

## Project and build workflow

- **Standalone editor:** Design chambers without opening Portal 2. An optional integration can display Daedalus from within the game.
- **Daedalus projects:** Save editable work as `.ddls`; import supported `.p2c` chambers and continue editing them in Daedalus.
- **VMF export and standalone builds:** Export a separate `.vmf` for mapping tools, or compile and publish a playable map from Daedalus without using PETI's built-in playtest flow.

See [Project documents](Project-documents), [Compiling a chamber](Compiling-a-chamber), and [Portal 2 integration](Portal-2-integration).

## Editor customization

- Choose a built-in color theme or add a custom JSON theme.
- Adjust camera inertia, remap keyboard shortcuts, and control editor sound and visual effects.
- Configure item-package palette visibility and add resource paths for packages.

See [Settings](Settings) for these options. Daedalus is in beta and does not reproduce every PETI behavior; importing a chamber or exporting a map may not preserve all game-specific properties.