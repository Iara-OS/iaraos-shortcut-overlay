# IaraOS Shortcut Overlay

A native IaraOS shortcut guide launched by Gala.

This GTK 4 app reads window manager and OS keyboard shortcuts from dconf and
shows them in one searchable place. It is the first offline help surface for
keyboard-driven desktop actions: switching apps, moving windows, opening quick
settings, taking screenshots, accessibility, and workspace navigation.

![Screenshot](/data/Screenshot@2x.png)

The shortcut window opens centered on the primary display. The settings button
in the titlebar opens [Keyboard Shortcuts](settings://input/keyboard/shortcuts)
so users can review, change, or reset shortcuts without learning a separate
command.

## Included Shortcuts

The overlay should keep shortcuts grouped by the job the user is trying to do:

* Window controls: minimize, maximize, fullscreen, close, move between
  workspaces, and show all windows.
* System actions: launcher, notifications, quick settings, screenshot, lock,
  and session actions.
* Accessibility: screen reader, keyboard navigation, and pointer-independent
  controls.
* Recovery paths: every group should point toward the related Settings page
  when a shortcut can be changed or reset.

When adding a shortcut, prefer everyday action names over internal component
names. A shortcut that matters to normal users should be visible here even when
it is also documented elsewhere.

## Building, Testing, and Installation

You'll need the following dependencies:
* libgee-0.8-dev
* libgranite-7-dev >= 7.7.0
* libgtk-4-dev
* libpantheon-wayland-1-dev
* meson
* valac


Run `meson build` to configure the build environment and then change to the build directory and run `ninja` to build

    meson build --prefix=/usr
    cd build
    ninja

To install, use `ninja install`, then execute with
`io.elementary.shortcut-overlay`.

    sudo ninja install
    io.elementary.shortcut-overlay
