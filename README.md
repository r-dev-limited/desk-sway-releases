# DeskSway

DeskSway is a macOS menu bar app for switching a shared display, keyboard, and mouse between computers. Create a profile for each setup and choose it to send the corresponding monitor input and Logitech Easy-Switch channel commands.

The current build targets Apple silicon Macs running macOS 14 or later. It was built for an ASUS PG43UQ monitor, a Logitech ERGO K860 keyboard, and a Logitech MX Vertical mouse. The monitor and each peripheral need a working connection to the active Mac.

Releases will be published on the [releases page](https://github.com/r-dev-limited/desk-sway-releases/releases).

## Setup

Pair the keyboard and mouse with each Mac. In DeskSway, configure each profile with the monitor input and keyboard and mouse channels for its computer. Enable DDC/CI on the monitor and grant the app Input Monitoring access when macOS requests it.

The app checks the monitor's reported input in the background. Available readback depends on the monitor and connection.

## Feedback

Report problems through this repository's [issues](https://github.com/r-dev-limited/desk-sway-releases/issues).
