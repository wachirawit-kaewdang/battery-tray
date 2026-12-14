# Battery Tray privacy policy

Last updated: 14 December 2026

This policy covers Battery Tray, a Windows tray app published at
https://github.com/wachirawit-kaewdang/battery-tray. It applies to every
version, both the installer and the portable zip.

## Short version

Battery Tray reads battery levels from devices connected to your PC and shows
them in the taskbar. It keeps a small log file on your PC. It does not send
any data anywhere. It has no accounts, no analytics and no ads.

## What the app reads

To show battery levels, the app reads this information from Windows and from
the devices themselves:

- Device names, such as "Lamzu Maya X" or "EDIFIER X3 Lite". For Bluetooth
  devices this is the name shown in Windows Bluetooth settings.
- Battery percentage and whether the device is charging.
- Whether the device is connected, asleep or missing.
- USB and HID details (vendor and product IDs, device paths) to find supported
  devices. These are used in memory only and are not saved.

The app only reads from devices. It never changes any device settings.

## What the app stores

The app writes a log file on your PC:

- Location: `%LOCALAPPDATA%\BatteryTray\battery.log`
- Purpose: to help you find out why a device shows the wrong level or does not
  show up.
- Contents: the time of each entry, device names, battery level and charging
  state when they change, when a device appears or disappears, app start and
  quit, sleep and resume, and error messages. Start and autostart entries
  include the path of the app on your PC, which can include your Windows user
  name.
- Size and retention: the file is limited to about 250 KB. When it is full it
  is renamed to `battery.log.1` and a new file starts. Only one old file is
  kept, so older entries are deleted automatically.

If you turn on "Start with Windows", the app also saves its own path in the
registry at `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, value
`BatteryTray`.

## What leaves your PC

Nothing. The app makes no network connections. It does not send logs, device
information, crash reports or usage data to the developer or anyone else. The
"About / updates" menu item opens the project page in your web browser; the
app itself does not download anything.

The data is not shared with or sold to anyone.

## How to delete the data

- Choose "Open log folder" in the tray menu and delete the files, or delete
  the folder `%LOCALAPPDATA%\BatteryTray` yourself. The app makes a new empty
  log the next time it starts.
- Uninstalling the app (installer version) deletes the `%LOCALAPPDATA%\BatteryTray`
  folder and the autostart registry value.
- For the portable version, quit the app, turn off "Start with Windows" first
  if you turned it on, then delete the app folder and `%LOCALAPPDATA%\BatteryTray`.

## Changes

If a future version changes what is read, stored or sent, this page will be
updated before that version is released. The history of this file is on
GitHub.

## Contact

Open an issue at https://github.com/wachirawit-kaewdang/battery-tray/issues.
