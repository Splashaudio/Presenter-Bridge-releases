# OSC Presenter Bridge

OSC Presenter Bridge turns a USB presenter remote into an OSC controller. It listens for the remote's button presses (the receiver shows up as a USB keyboard) and sends an OSC message over UDP for each one, to one or two destinations: ProPresenter, QLab, a lighting desk, or anything else that takes OSC.

**Download the latest version from [Releases](../../releases/latest).**

OSC Presenter Bridge is free. If you find it useful, you can [support it on Ko-fi](https://ko-fi.com/adamd9922).

[![Support me on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/adamd9922)

## Mac

- Needs macOS 13 (Ventura) or later on Apple silicon (M1 or newer).
- Download `OSC-Presenter-Bridge-mac-<version>.zip`, unzip it, and move **OSC Presenter Bridge.app** to Applications.
- The app is signed and notarized by Apple, so it opens with a normal double-click.
- The first time you press a button on the remote, macOS asks for Accessibility permission so the app can hear it while another app is in front. Allow it in System Settings ▸ Privacy & Security ▸ Accessibility. If you installed an earlier version and it stopped responding, remove the old **OSC Presenter Bridge** entry there and allow the app again.

## Windows

- Needs 64-bit Windows 10 or 11.
- Download `OSC-Presenter-Bridge-windows-<version>.zip`, unzip it, and run **OSC Presenter Bridge.exe**. There's nothing else to install.
- The app isn't code-signed yet, so Windows may show a notice the first time you open it.
- Settings from earlier versions carry over.

## Using OSC Presenter Bridge

1. Plug in the presenter remote's USB receiver.
2. Enter the IP address and UDP port for destination **A**, and optionally **B**. Tick each destination you want to send to.
3. Choose **Same message to both**, or **Different message per destination** to give each cue its own address and argument for A and B. Leave an address empty to send nothing to that destination for that cue.
4. Press **Learn** on a cue row, then press a button on the remote.
5. Set the OSC address (starting with `/`) and an optional string argument for that cue.
6. Click **Start listening**. **Test** sends a cue straight away.

Your settings are saved automatically. OSC Presenter Bridge checks once a day for a new version and shows a strip at the top of the window when one is out; **Check for Updates** at the bottom checks now and lets you turn the daily check off.
