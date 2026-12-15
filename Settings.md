Open **Edit > Settings...** or press alt+s

![Settings](images/settings.png)

## User Interface

![Color themes](images/themes.png)

Color themes includes Puzzle Maker, Dark, Ocean, Ember, and Forest. The three swatches show the viewport background, panel color, and accent, from left to right. Custom themes can be added in `%LOCALAPPDATA%\Programs\Daedalus\themes`. Refer to the default themes as examples if you want to add your own.

Set the camera intertia to control how much the camera slides when moving.

## Keyboard shortcuts

Change bindings, add alternatives, and remove ones you don't use. A key combination already assigned to another action can't be reused. Some shortcuts are fixed. See [Keyboard Shortcuts](Keyboard-shortcuts).

## Graphics

Controls the windowed resolution and borderless fullscreen. Press **F11** to switch fullscreen on or off.

Visual effects, such as ambient animations, can be enabled/disabled here as well.

## Sound

Turn editor sounds off or adjust their volume. Changes take effect immediately.

## Game

Choose the Portal 2 installation folder with **Browse...**. Daedalus reads game assets from this folder; restart the editor after changing it.

**Launch after compile** asks Portal 2 to open a successful build. **Quality** switches between fast preview and full compile. Use **Import advanced settings JSON...** to load compiler paths and options for your installation. These compiler settings apply to the next build; co-op maps do not launch automatically.

## Developer

**Show developer console** opens the output console (also toggled with **Ctrl+`**). Hidden messages are retained and shown when you open it. **Save compile diagnostics** keeps compiler diagnostic output for troubleshooting.

**Enable camera demo mode** automatically orbits the camera and keeps the palette open. Use the orbit speed and size sliders to adjust the motion.

## Project / Item options

This page exposes the options provided by the active item package profile. Search for an option, select it, then edit its value or cycle through its choices. Click **Apply** to update the chamber, then save the project to keep the change. **Discard** drops unapplied edits. **Reroll variation** changes the project's variation; save the project to retain it.

## Project / Item packages

Toggle packages to show or hide their items in the palette. Hiding a package does not unload items already used in the chamber. Packages marked as missing required resources cannot be enabled until their resources are available.

Use **Add resource path...** to add an additional folder for package resources, or select a listed path to remove it. Restart Daedalus after changing resource paths.

## Discord

Enable **Discord Rich Presence** to show the current map in Discord while you edit. Turn it off if you do not want to share that activity.

## About

See the installed Daedalus version and use **View on GitHub** to open the project's repository.
