# DeskSway

DeskSway is a macOS menu bar app that switches a shared display, keyboard, and mouse between computers. Create a profile for each computer and choose it to send the corresponding monitor input and Logitech Easy-Switch channel commands.

[Download DeskSway](https://github.com/r-dev-limited/desk-sway-releases/releases/latest)

## Screenshots

### Settings

![DeskSway settings showing profiles and connected devices](assets/settings.jpg)

## Requirements

- An Apple silicon Mac running macOS 14 or later.
- An ASUS PG43UQ with DDC/CI enabled.
- A Logitech ERGO K860 keyboard and MX Vertical mouse paired with each computer.

This initial release targets the hardware above. It has been tested with that hardware on one Mac. A complete round trip between Macs has not been verified.

## Install

1. Download the ZIP, extract it, and move DeskSway to Applications. The DMG contains the same app and an Applications shortcut.
2. Open DeskSway. The app is signed with Developer ID by R-DEV LIMITED and notarized by Apple. The DMG container itself is unsigned.
3. Grant DeskSway Input Monitoring access in System Settings > Privacy & Security > Input Monitoring. If you used an earlier ad hoc build, remove its DeskSway entry and add the new app.
4. Set up a profile for each Mac with its monitor input and keyboard and mouse channels. Install the app and enter the profiles on both Macs.

DeskSway reads the monitor input in the background. Readback depends on the monitor and connection. The app sends switch commands when a profile is selected.

## Feedback

Report problems through this repository's [issues](https://github.com/r-dev-limited/desk-sway-releases/issues).
