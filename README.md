<p align="center">
  <img src="docs/images/hero.png" alt="WarRig Companion, the Android app for your 3D printer" width="100%">
</p>

<p align="center">
  <img alt="Android" src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white">
  <img alt="Version" src="https://img.shields.io/badge/upcoming-1.5.1-16a99c">
  <img alt="Printers" src="https://img.shields.io/badge/printers-QIDI%20%7C%20Klipper-16a99c">
  <img alt="Languages" src="https://img.shields.io/badge/languages-5-555">
  <img alt="License" src="https://img.shields.io/badge/license-All%20rights%20reserved-555">
  <a href="https://buymeacoffee.com/warrigdev"><img alt="Buy me a coffee" src="https://img.shields.io/badge/Buy%20me%20a%20coffee-support%20WarRig-ffdd00?logo=buymeacoffee&logoColor=black"></a>
</p>

> [!WARNING]
> WarRig Companion is an independent app, not made, endorsed or supported by QIDI. It comes with no warranty and you use
> it at your own risk. Read [Good to know](#good-to-know) and the [Disclaimer](#disclaimer) first.

Watch, control and look after your printer and QIDI BOX from your phone. Works with QIDI and other printers running
open-source Klipper, and with the [WarRig Firmware Mod](https://github.com/RuntimeRangerVS/WarRigFirmwareMod-QidiQ2).

- **Live on your phone.** Camera, progress and time left, also on your lock screen, home screen and watch.
- **Keeps watching.** Alerts and safety checks carry on when the app is closed.
- **Made for the QIDI BOX.** Spools in their real colours, loading, drying and grams left.
- **More than one printer.** See them all on the Print farm tab.

<p align="center"><img src="docs/images/gallery.png" alt="Pages of WarRig Companion" width="100%"></p>

[What's new](#whats-new-in-151) · [Compatibility](#compatibility) · [Install](#install) · [Features](#features) ·
[Good to know](#good-to-know) · [FAQ](#faq) · [License](#license)

## What's new in 1.5.1

<img src="docs/images/whats-new-look.png" alt="Day, Night, colours and Classic" width="49%"> <img src="docs/images/whats-new-print.png" alt="Printing, Start print, BOX and Calibration" width="49%">

- **Studio 3D look:** the whole app now matches the new WarRig printer screen.
- **Settings › Look:** Day, Night or Same as phone, 12 colours, or keep the Classic look.
- **Home:** the part fills in on the plate as it prints.
- **Start print:** a full page with the part, its details and every loaded spool to pick from.
- **Chamber light** is now on Control › Temperature.

## Compatibility

| Printer | Support |
|---|---|
| QIDI Q2, Q2C | Full, including the QIDI BOX (main test printer) |
| QIDI Plus4, Max4 | Full, including the QIDI BOX |
| QIDI Q1 Pro, X-Plus 3, X-Max 3 | Everything except the QIDI BOX |
| Other Klipper + Moonraker printers | Camera, files, temperatures, motion, alerts, stats, backup and calibration; Happy Hare and AFC filament units |
| Bambu Lab, stock Prusa, stock Creality K1, Marlin-only | Not supported |

Only the QIDI Q2 has been tested so far; reports from other printers are welcome in [Issues](../../issues). Printers
running unsupported third-party firmware are blocked. Controls your printer doesn't have are greyed out.

## Install

You need Android 8.0 or newer, and the phone on the same Wi-Fi as the printer.

1. Download the `.apk` from the [latest release](https://github.com/RuntimeRangerVS/WarRigCompanionApp-Android/releases/latest)
   and open it. If Android asks, allow installing apps from your browser or file manager.
2. Open the app and add your printer:
   - **Scan QR code** or **Pairing code**, both on a WarRig printer under Settings › Wi-Fi › Remote access & phone alerts
   - **Paste link** for a WarRig Link someone sent you
   - **Find printers on this Wi-Fi**, or type the printer's IP address (port `7125` is added for you)
3. Turn on **Print alerts** in Settings › Notifications.

New versions are checked for each time the app opens, or by hand in **Settings › Updates**.

**Away from home:** put [Tailscale](https://tailscale.com) on the printer and the phone, or use your own https address,
then edit the printer and fill in **Away from home**. Only Tailscale and https addresses are accepted.

## Features

| Page | What it does |
|---|---|
| **Home** | Progress, layer and time left, pause, cancel and resume, temperatures, print queue, emergency stop |
| **Camera** | Live view with zoom, snapshots, video clips, floating window, resolution and frame rate |
| **Print farm** | All your printers at a glance, print on several, pause all, lights off |
| **Files** | Phone, USB and printer files, search and sort, layer preview, share to print from your slicer, timelapses |
| **Start print** | Part, time and filament, material-first spool matching, pause at layer, options for this print only |
| **BOX** | Up to 4 BOXes: load, unload, eject, edit slots, dry (also while printing), auto-dry, scan or tap a spool tag |
| **Control** | Nozzle, bed, chamber, fans, preheat, light, move and home, extrude |
| **Calibration** | Full auto, bed level and mesh, Z tilt, Z offset, bed screws, input shaper, PID, pressure advance, flow, self test |
| **Safety** | Forgotten heater guard, stuck and failed print alerts, filament checks, PLA chamber limit, motion lock, control PIN |
| **Alerts** | First layer with photo, almost done, finished, paused and why, errors; also sent by the printer through ntfy |
| **History and stats** | Print reports, hours, success rate, filament and cost, upkeep reminders |
| **Backups** | Printer settings to your phone, and the app's own settings to a new phone |
| **Extras** | Widget, Wear OS app, Quick Settings tile, tablet layout, smart plug, console, error helper |

On WarRig printers the print options, start modes and BOX slots stay in step with the printer screen and the
[OrcaSlicer plugin](https://github.com/RuntimeRangerVS/WarRigOrcaslicerPlugin).

## Good to know

- **Stay near the printer** for the first prints and whenever you calibrate. The app moves and heats a real machine.
- Moving, heating and starting a print ask you to confirm, and every start asks if **the build plate is clear**.
- The console sends G-code with **no safety checks**. Only use it if you know G-code.
- Klipper's own thermal protection always stays in charge. The app adds to it and never replaces it.
- **Anyone with your QR code or WarRig Link can watch and control the printer.** Only include the API key if they need it.
- **Privacy:** the app connects to your printer, GitHub for updates, and a smart plug if you add one. Printer-sent
  alerts go through ntfy if you turn them on. App backups never include your PIN or API keys.
- **Permissions:** network, notifications, background watching, NFC for spool tags, installing app updates, and the camera
  only if your phone needs the app's own QR scanner.

## FAQ

<details><summary><b>It can't connect</b></summary>

Check that the phone is on the same Wi-Fi as the printer, not mobile data or a guest network, and that the IP address is
right. Try `http://<printer-ip>:7125/server/info` in the phone's browser. If Moonraker needs an API key, add it in
Settings › Connection. Away from home, Tailscale must be running on both the phone and the printer.
</details>

<details><summary><b>The pairing code or QR code doesn't work</b></summary>

For a pairing code the phone must be on the same Wi-Fi and the code must match the printer screen. For a QR code, allow
the camera if asked, or use Paste link instead.
</details>

<details><summary><b>No camera picture</b></summary>

Check that the printer's webcam is on. Away from home, the camera needs the away address set, and data saver may show
still pictures instead of video.
</details>

<details><summary><b>No alerts when the app is closed</b></summary>

Turn on Print alerts, and Keep watching in background or Live print notification. Set the app's battery use to
**Unrestricted** in Android settings. Printer-sent alerts don't depend on the app running.
</details>

<details><summary><b>Start print is greyed out</b></summary>

The file's details say why, for example Klipper isn't ready or a print is running. Only `.gcode` and `.gcode.3mf` files
can be printed.
</details>

<details><summary><b>A BOX slot shows the wrong colour</b></summary>

The colour comes from the BOX. Refresh the BOX page, or open the slot and tap Edit.
</details>

## Thanks

With thanks to the members of the **Qidi Tech 3D Printers** Facebook Group for testing, ideas and bug reports.

WarRig Companion is free. If it helps you, you can [buy me a coffee](https://buymeacoffee.com/warrigdev).

## License

**Copyright © 2026 RuntimeRangerVS. All rights reserved.** Closed source. You may use the official builds from
[Releases](https://github.com/RuntimeRangerVS/WarRigCompanionApp-Android/releases) on your own devices. Copying, modifying
or redistributing the app, its code or its graphics isn't allowed without permission. See [LICENSE](LICENSE).

## Disclaimer

WarRig Companion is provided **as is**, with no warranty of any kind, and you use it at your own risk. The developer takes
**no responsibility** for any damage, loss or injury caused by using it, including damage to your printer, toolhead,
nozzle, bed, BOX, electronics, firmware or config files, failed prints, wasted filament, fire, or damage to your home or
other property. Never leave a printer running unattended unless you are sure it is safe, and keep a smoke alarm nearby.
Calibration, tuning, console commands, macros, automatic actions, smart plug control and printer settings are all used at
your own risk; check the result before printing. The app does not replace your printer's own safety features. Other
printers, filament units and third-party services (smart plugs, ntfy, Tailscale, Wear OS) must work correctly themselves,
which the developer has no control over. Using the app may affect your printer maker's warranty or support. QIDI, Klipper
and Moonraker names are used only to describe compatibility. By installing or using the app you accept these terms.
