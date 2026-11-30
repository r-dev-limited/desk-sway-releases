# DeskSway

DeskSway is a macOS menu bar app that switches a shared display, keyboard, and mouse between computers. Create a profile for each computer and choose it to send the corresponding monitor input and Logitech Easy-Switch channel commands.

[Download DeskSway](https://github.com/r-dev-limited/desk-sway-releases/releases/latest)

## Requirements

- An Apple silicon Mac running macOS 14 or later.
- An ASUS PG43UQ with DDC/CI enabled.
- A Logitech ERGO K860 keyboard and MX Vertical mouse paired with each computer.

This initial release targets the hardware above. It has been tested with that hardware on one Mac. A complete round trip between Macs has not been verified.

## Install

1. Download and open the DMG, then drag DeskSway to Applications. The ZIP contains the same app.
2. Open DeskSway. The app is ad hoc signed and has not been notarized by Apple. If macOS blocks the first launch, review the prompt in System Settings > Privacy & Security and use Open Anyway.
3. Grant DeskSway Input Monitoring access in System Settings > Privacy & Security > Input Monitoring.
4. Set up a profile for each Mac with its monitor input and keyboard and mouse channels. Install the app and enter the profiles on both Macs.

DeskSway reads the monitor input in the background. Readback depends on the monitor and connection. The app sends switch commands when a profile is selected.

## Feedback

Report problems through this repository's [issues](https://github.com/r-dev-limited/desk-sway-releases/issues).
