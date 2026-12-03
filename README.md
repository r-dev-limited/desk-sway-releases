# DeskSway

DeskSway is a macOS menu bar app that switches a shared display, keyboard, and mouse between computers. Create a profile for each computer and choose it to send the corresponding monitor input and Logitech Easy-Switch channel commands.

[Download DeskSway](https://github.com/r-dev-limited/desk-sway-releases/releases/latest)

## Screenshots

### Settings

Shown in version 1.2.0. Later versions let you choose the monitor, keyboard and mouse.

![DeskSway settings showing profiles and connected devices](assets/settings.jpg)

## Requirements

- An Apple silicon Mac running macOS 14 or later.
- A monitor that accepts input switching over DDC/CI, with DDC/CI enabled in its menu. Most external monitors support this. The cable, dock and Mac port must pass DDC commands too.
- A Logitech keyboard, mouse or both with Easy-Switch, such as the MX Master, MX Anywhere, MX Keys and ERGO families, paired with each computer over Bluetooth or a Logitech receiver.

Some LG monitors use a manufacturer-specific input command that DeskSway does not send, and some monitors only accept commands from the Mac they are showing.

DeskSway was developed with an ASUS PG43UQ, a Logitech ERGO K860 and a Logitech MX Vertical. Other models use the same standard commands but have not all been tested. A complete round trip between Macs has not been verified for the current release.

## Install

1. Download the ZIP, extract it, and move DeskSway to Applications. The DMG contains the same app and an Applications shortcut.
2. Open DeskSway. The app is signed with Developer ID by R-DEV LIMITED and notarized by Apple. The DMG container itself is unsigned.
3. Grant DeskSway Input Monitoring access in System Settings > Privacy & Security > Input Monitoring. If you used an earlier ad hoc build, remove its DeskSway entry and add the new app.
4. Set up a profile for each Mac with its monitor input and keyboard and mouse channels. If several monitors, keyboards or mice are connected, choose the ones to switch under **Connected to this Mac**. Install the app and enter the profiles on both Macs.

DeskSway reads the monitor input in the background. Readback depends on the monitor and connection. The app sends switch commands when a profile is selected.

## Feedback

Report problems through this repository's [issues](https://github.com/r-dev-limited/desk-sway-releases/issues).
