# WarRig Companion

<p align="center">
  <img src="docs/promo/all-features.png" alt="WarRig Companion: the complete app for your 3D printer" width="720">
</p>

<p align="center">
  <img src="docs/promo/whats-new.png" alt="New in 1.4.8" width="32%">
  <img src="docs/promo/your-printer-live.png" alt="Your printer, live" width="32%">
  <img src="docs/promo/print-farm.png" alt="Run a print farm from your pocket" width="32%">
</p>

<p align="center">
  <img src="docs/promo/features.png" alt="Everything your printer needs in one app" width="32%">
  <img src="docs/promo/lock-screen.png" alt="Close the app, keep watching" width="32%">
  <img src="docs/promo/story.png" alt="Your printer, in your pocket" width="22%">
</p>

**The Android app for your 3D printer.** Watch, control and look after your printer and BOX from your phone, with safety features that keep watching even when the app is closed.

Works with 3D printers running open-source Klipper, and with the WarRig Firmware Mod for QIDI printers. It does **not** work with Bambu Lab printers or printers running unsupported third-party firmware; those are blocked automatically.

![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)
![Version](https://img.shields.io/badge/upcoming-1.4.8-FF8709)
![License](https://img.shields.io/badge/license-All%20rights%20reserved-lightgrey)

<a href="https://buymeacoffee.com/warrigdev"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?logo=buymeacoffee&logoColor=black&style=for-the-badge" alt="Buy me a coffee"></a>

> **Use at your own risk.** The developer takes no responsibility for any damage to your printer, its parts, your prints, your property or anything else caused by using this app. See [Disclaimer](#disclaimer).

---

## Contents

- [What's new in 1.4.8](#whats-new-in-148)
- [Supported printers](#supported-printers)
- [Features](#features)
- [Download and install](#download-and-install)
- [First start](#first-start)
- [Settings explained](#settings-explained)
- [Safety](#safety)
- [Privacy and permissions](#privacy-and-permissions)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)
- [Support the project](#support-the-project)
- [Thanks](#thanks)
- [Disclaimer](#disclaimer)
- [License](#license)

---

## What's new in 1.4.8

Matches WarRig V1.4.04.

- **Edit BOX slots on the printer.** Set a slot's material, colour and custom name from the app. It's saved on the printer, so the WarRig screen, OrcaSlicer and QIDI Studio all see the same thing. Only when the printer is idle, with a check that nothing else changed the slot, and a confirm if the spool's tag doesn't match. Needs WarRig V1.4.04 with Q2 firmware 01.01.03.x.
- **Start .gcode.3mf files.** Files sent from QIDI Studio and OrcaSlicer now start from Files. If a file can't start, the file details say why.
- **Measured PA.** A new print option that uses the pressure advance you measured on the printer for the print's material.
- **Update checks** now come from this repository's new name.
- **Stronger check for unsupported third-party firmware.** It now covers the QIDI Q2 and Q2C too.

## Supported printers

WarRig Companion talks to **Moonraker**, the service that runs alongside Klipper firmware. When it connects it checks what your printer has and picks the right commands for it. Controls your printer doesn't have stay visible but greyed out, marked **Not on this printer**.

| Printer | Support |
| --- | --- |
| QIDI Q2 / Q2C | Full, including the QIDI BOX (main test printer) |
| QIDI Plus4, Max4 | Full, including the QIDI BOX |
| QIDI Q1 Pro, X-Plus 3, X-Max 3 | Everything except the QIDI BOX |
| Other Klipper + Moonraker printers (Voron, Sovol SV08, Elegoo Neptune 4, rooted Creality K1, Sonic Pad …) | Camera, files, temperatures, motion, alerts, stats, backup and calibration. Case lights (pin or LED strip), quad gantry levelling, standard Klipper Z offset saving, and Happy Hare / AFC filament units are supported. QIDI-only buttons are greyed out |
| Bambu Lab, stock Prusa, stock Creality K1, Marlin-only printers | Not supported (no Moonraker) |

> Only the QIDI Q2 has been tested so far. Reports from other printers are welcome in [Issues](../../issues).

---

## Features

### Watch
- **Print watch:** the live camera plus a check on the print every 10 seconds, with Pause and Stop if something looks wrong
- **Live camera:** smooth MJPEG stream with pinch zoom up to 6×, pan, rotate and flip, at home or away (see [Away from home](#away-from-home))
- **Snapshots and video clips** saved to your phone
- **Picture-in-picture:** keep the camera in a small floating window
- **Picture adjustments:** brightness, contrast, saturation and more, where the camera supports them
- **Saver mode:** a still picture every 1.5 s to save battery and Wi-Fi (off by default), and an automatic **data saver** away from home
- **Camera resolution and frame rate** set from the app: only the sizes your camera supports are offered, and the old setting goes back on by itself if the camera gives no picture
- **Live print notification:** progress bar, layer and time left on your lock screen, with **Pause / Resume**, **Light** and **Stop print** buttons
- **First-layer check:** an alert with a camera photo when the first layer is done, with an option to pause after layer 1
- **"Almost done" alert** about 10 minutes before a print finishes
- **Print alerts:** finished, cancelled, paused (with the reason: tangle, run-out, clog …) and errors; only important events notify your phone
- **Home-screen widget** with progress, time left and temperatures
- **Watch app (Wear OS):** progress, time left and temperatures, with Pause / Resume and a hold-to-confirm Stop
- **Photos in alerts** for print done, the first layer and problems
- **Quick Settings tile:** printer state and time left in your phone's pull-down tiles; tap it to open the app
- **Failed print watch:** alerts when the filament sensor stays empty, or the nozzle or bed falls well below its temperature mid-print. Can also pause the print
- **Printer-sent alerts** through the free ntfy app, so they arrive even when your phone can't reach the printer

### Control
- Nozzle, bed and chamber temperatures
- Part, auxiliary and chamber fans
- **Preheat presets** for PLA, PETG, ABS/ASA and more
- Move, home and level, with step sizes and a bed up/down pad
- Speed, flow and live Z offset (babystep)
- Case light on/off, including Klipper pin and LED-strip lights
- **Printer info tab** at the bottom of Home: CPU temperature and memory at a glance; pull it up for firmware, Klipper and Moonraker versions, load, storage and more
- **Skip a failed part mid-print** (exclude object) from a plate map
- **Pause at layer** (WarRig): up to 5 layers where the print pauses, for magnets, nuts or a colour change
- **Live Tune:** adjust flow, speed, pressure advance and Z offset mid-print and see the effect straight away
- **Calibration** in one list, grouped like the WarRig printer screen's Toolbox:
  - **Tools:** clean nozzle, cut filament, park head, self test (boards, homing, heaters, fans, sensors, network)
  - **Levelling:** full calibration (pick Z tilt, bed mesh and resonance on WarRig printers), bed level and mesh, Z tilt or quad gantry, Z offset, bed screws, probe accuracy and a visual bed mesh
  - **Tuning:** Live Tune, input shaper with its saved result, PID, pressure advance, flow, extruder steps. On WarRig printers the results can be kept for every print
  - **Tuning results:** phase correction, input shaper and homing sensitivity as measured on a WarRig printer (Toolbox › Tuning), shown at the top of Calibration
  - **Air and drying:** the air system (Auto / Cooling / Heating / Off) and drying filament on the bed
- Console for advanced users, behind a beginner warning
- **Printer logs:** when the printer stops, open the Klipper, Moonraker and WarRig screen logs from the error card and search them
- **Error helper:** explains printer errors in plain words, including which board stopped the printer (filament box, toolhead or main board), and suggests what to try
- Emergency stop and firmware restart

### QIDI BOX and other filament units
- Every slot, and the external spool, shown as a **3D spool in its real filament colour**, with material, colour name and grams left; the loaded slot is marked IN NOZZLE
- **Edit slots on the printer** (WarRig V1.4.04): material, colour and custom name, shared with the printer screen, OrcaSlicer and QIDI Studio
- **Load, unload and eject** filament from your phone. On WarRig printers an ejected slot shows empty until a new spool goes in
- **External spool:** load, unload, **Feed** (feeds and flushes 80 mm, like Load EXT on the printer screen) and **Retract** (pulls the filament out of the gears without cutting)
- **Dry while you print**, kept at a safe temperature for the loaded filament
- **Spool-turning drying** (QIDI's own program) once all filament is ejected and the ends are secured
- **Auto-dry:** starts the dryer when humidity goes over your limit, for a set time
- Humidity and temperature for each BOX
- **Scan a spool** barcode or QR code, and **NFC spool tags** to set a slot with a tap
- Pick which slot each colour of a print uses, matched automatically by colour and material
- **Grams left on every slot** as counted by the printer screen, spool notes, and **low-filament warnings**
- Supports up to 4 BOXes (16 slots)
- **Happy Hare** MMUs (ERCF, Tradrack, 3MS …) and **AFC** units (Box Turtle, Night Owl …): load, unload, eject, select, edit filament details and drying where fitted

### Files
- **Share to print:** use "Share" or "Open with" in your slicer, Drive or file manager to send G-code or .gcode.3mf files straight to the printer
- Upload, then print with one tap. If a file can't start, its details say why
- **Material each print uses** shown on every file (PLA, or PLA/ABS for two)
- **Search and sort** by name, date, size, print time or filament
- **Print report:** a photo of the finished print and a Share report button in History
- Slicer thumbnails, print time and filament use
- **Layer preview:** step through a file layer by layer, seen from above, before you start it
- **Print queue** with an "up next" banner
- Files on a **USB drive** plugged into the printer
- **Timelapse videos:** play, download or delete

### Safety
- **Forgotten heater guard:** if heaters are on and nothing is printing, you get an alert, then they switch off. Calibration and the BOX dryer are never touched
- **Stuck print alert** when progress stops moving
- **Filament checks before printing:** warns if a slot holds the wrong material or doesn't have enough filament left
- **Chamber limit for PLA:** keeps the chamber at 45 °C or less with PLA loaded
- **Motion lock:** blocks homing, jogging and calibration during a print; filament changes still work while paused
- **Control PIN (guest mode):** others can watch, only you can control. Emergency stop always works
- **Printer screen lock:** check a WarRig printer's touchscreen lock and clear a forgotten screen PIN
- **Motion lock covers WarRig jobs too:** parking, levelling, bed screws and drying on the bed can't start during a print

### Smart extras
- **Print statistics:** hours, success rate, filament used, a 6-month chart, hours per week and filament by material
- **Print cost:** filament and electricity cost per print and for the last 6 months, using your own prices and currency
- **Maintenance reminders** based on print hours, for example plate, rods, nozzle and belts, with your own intervals
- **Settings backup:** copies the printer's config files to `Downloads/WarRig` on your phone. Read-only on the printer
- **Weekly backup** and **automatic timelapse download** (optional)
- **Several printers:** save, rename, order and switch between them, see all of them on the **Print farm** tab, and **find printers on your Wi-Fi** automatically
- **WarRig Link:** add a printer by scanning its QR code, pasting its link or typing the pairing code from the printer screen, and share a saved printer as a QR code or a text message
- **App icon shortcuts:** long-press the icon for Camera, QIDI BOX, Files or Print farm
- **Languages:** follows your phone: English, German, French, Spanish and Italian
- **Tablet and landscape layout** with side tabs and two pages side by side
- **App backup and restore:** move all your settings to a new phone, with an optional weekly backup
- **This print only:** bed mesh, Z tilt, filament reload and "back to the tube" for one print, applied by the printer screen
- **Start modes** (Stock, Quick, Fastest, Custom), the same as the printer screen
- **Print options** shared with the printer screen and the OrcaSlicer plugin, kept in step live: bed mesh choice, Z tilt before the nozzle clean, TPU speed, first layer bed boost per plate, heat soak, Measured PA, power-loss resume, light off after print, Clean air, Part ready alert, Auto power off, Anti-ooze start, Slicer slots, Filament & movement, timelapse, build plate and plate offsets, and the system switches including Faster probing moves
- **Automatic update check** when the app opens; updates download in the app and the old file is deleted after installing

---

## Download and install

1. Open the [latest release](https://github.com/RuntimeRangerVS/WarRigCompanionApp-Android/releases/latest) and download the `.apk` file to your phone.
2. Open it. If Android asks, allow installing apps from your browser or file manager.
3. Open **WarRig Companion**.

The app checks for new versions each time it opens. Required updates must be installed before you carry on; you can also check by hand in **Settings → Updates**. Tap **Download update** and the installer opens when the download finishes (the first time, allow WarRig Companion to install apps). The downloaded file is deleted after the update.

**Requirements:** Android 8.0 or newer, with the phone on the same network as the printer.

---

## First start

1. When the app opens, tap **Scan QR code** (on the printer: Settings › Wi-Fi › Remote access & phone alerts), **Add a printer** or **Pairing code** to use the code on the printer screen, **Paste link** for a link someone sent you, or **Find printers on this Wi-Fi** to search automatically.
2. Enter a name and the printer's IP address, for example `192.168.0.66`. You'll find it on the printer screen under network / Wi-Fi settings. Port `7125` is added automatically.
3. Tap the printer to connect. To skip this screen next time, tick **Connect to the last printer automatically**.
4. Optional: in **Settings → Notifications** turn on **Print alerts**, and allow notifications when Android asks.

If your Moonraker needs an API key, add it in **Settings → Connection**. A typed key is kept in memory only; a key from a WarRig Link or the access code is kept for that printer in the app's private storage.

### WarRig Link

A WarRig Link holds a printer's name, home address and, if set, its away-from-home address, so you never have to type an IP address.

- **Scan:** tap **Scan printer QR code** at the top of the printer list, or point your phone's camera app at the code.
- **Paste:** copy a WarRig Link, or a message with one in it, and tap **Paste link**. You can also share the message straight to WarRig Companion.
- **Pairing code:** tap **Pairing code** and type the code from the WarRig printer screen, such as `WR-4K7Q`. The phone must be on the same Wi-Fi as the printer.
- Check the details, rename the printer if you like, then tap **Add and connect**. A printer you already have is updated instead of added twice.
- **Share:** tap the QR button next to a printer to show its code, or use **Send as text** or **Copy link**. Tick **Include the API key** only if the other person needs it. Anyone with the code or link can watch and control the printer.
- Codes pointing outside your home network are refused, and away-from-home addresses must be Tailscale or https.

Scanning uses the QR scanner in Google Play services when the phone has it, so no camera permission is needed. Other phones use the app's own scanner, which asks for camera permission the first time.

### Away from home

1. Install [Tailscale](https://tailscale.com) on the printer and on your phone, or put the printer behind your own https address.
2. In the printer list, edit the printer and fill in **Away from home**, for example `100.101.102.103` or `https://printer.example.com`.
3. The app uses the home address on your Wi-Fi and switches to the away address when it can't reach it. A **REMOTE** badge shows when you're connected from outside.

Only Tailscale addresses and https addresses are accepted, so your printer is never exposed to the open internet.

---

## Settings explained

Settings is a short menu. Tap a row to open its page.

| Group | Row | What's there |
| --- | --- | --- |
| Printer | Your printer | Switch, add, order, rename, edit and share printers (WarRig Link QR codes), including the away-from-home address |
| Printer | Print options | Live notification, first-layer check, pause after first layer, almost done, after-print actions, and the printer's WarRig print options and system switches |
| Printer | Firmware restart | Restart Klipper after an emergency stop or error |
| Alerts | Notifications | Print alerts, keep watching in the background, printer-sent alerts (ntfy) and photos in alerts |
| Alerts | Safety | Heater guard, stuck print alert, failed print watch, PLA chamber limit, motion lock, heater-error power cut, control PIN, printer screen lock |
| Alerts | Automatic | Auto-dry, air filter, power off after print, clear-the-plate alert, light with camera, weekly backup, save timelapses, smart plug |
| App | Connection | Connection check, API key and the features found on your printer |
| App | Backups | Copy the printer's settings to your phone, and back up or restore this app's own settings |
| App | Updates | Check for a new version |

Upkeep reminders and Statistics open from Home. The app uses your phone's language.

---

## Safety

- The app asks you to confirm every action that moves the printer, heats it or starts a print.
- Every start goes through a **"the build plate is clear"** check.
- The console sends G-code with **no safety checks**. Only use it if you know G-code.
- Automatic actions (heater guard, auto-dry, after-print actions, smart plug) are sent like any other command and logged under **Notifications**.
- Klipper's own thermal protection always stays in charge. The app adds to it and never replaces it.

---

## Privacy and permissions

The app connects to your printer, an optional smart plug and GitHub for update checks. Away from home it uses the Tailscale or HTTPS address you set. If you enable printer-sent alerts, your printer sends short messages through ntfy to your configured topic.

| Permission | Why |
| --- | --- |
| Internet / network state | Connect to the printer on your network |
| Notifications | Print alerts and live print progress |
| Foreground service | Keep watching while the app is closed (it shows its own notification and can be stopped any time) |
| NFC | Read and write spool tags, only while the Spool tags card is open |
| Install apps | Open the installer for an app update the app downloaded |

App backups go only where you choose to save them, and never include your control PIN or API keys.

Snapshots, clips, backups and timelapses are saved to your phone's **Pictures, Movies and Downloads** folders under `WarRig`.

---

## Troubleshooting

**Can't connect**
- Check that the phone is on the same Wi-Fi as the printer, not mobile data or a guest network.
- Check the IP address on the printer screen. Try opening `http://<printer-ip>:7125/server/info` in the phone's browser.
- If Moonraker requires an API key, enter it under **Settings → Connection**.
- Away from home, check that Tailscale is running on both the phone and the printer.

**No camera picture**
- Away from home, the camera needs the away-from-home address set (see [Away from home](#away-from-home)). Data saver may show still pictures instead of video.
- Make sure the printer's webcam is enabled. The app tries the common stream addresses automatically.

**No alerts while the app is closed**
- Turn on **Print alerts**, and either **Keep watching in background** or **Live print notification**.
- For alerts that don't depend on the phone at all, set up **printer-sent alerts** in **Settings → Notifications**.
- Some phones stop background apps. Set WarRig Companion's battery use to **Unrestricted** in Android settings.

**QR scan doesn't work**
- Allow camera permission when the app's own scanner asks, or use **Paste link** or **Pairing code** instead.

**Pairing code finds nothing**
- Make sure the phone is on the same Wi-Fi as the printer and the code matches the printer screen exactly.

**Start print is greyed out**
- The file details say why, for example Klipper isn't ready or a print is already running. Only .gcode and .gcode.3mf files can be printed.

**BOX slot shows the wrong colour**
- The colour comes from the BOX (RFID or saved setting). Tap the refresh button on the BOX page, or open the slot and tap **Edit** to set it on the printer (WarRig V1.4.04).

---

## Roadmap

- Watch tile and complication
- More languages
- More printer models confirmed
- More WarRig Firmware Mod tools as they arrive on the printer screen

Ideas and bug reports are welcome in [Issues](../../issues).

---

## Support the project

WarRig Companion is free. If it helps you, you can buy me a coffee:

<a href="https://buymeacoffee.com/warrigdev"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?logo=buymeacoffee&logoColor=black&style=for-the-badge" alt="Buy me a coffee"></a>

---

## Thanks

With thanks to the members of the **Qidi Tech 3D Printers** Facebook Group for testing, ideas and bug reports.

---

## Disclaimer

WarRig Companion is provided **as is**, with no warranty of any kind. You use it at your own risk.

- The developer takes **no responsibility** for any damage, loss or injury caused by using this app, including damage to your printer, toolhead, nozzle, bed, BOX, electronics, firmware or config files, failed or spoiled prints, wasted filament, fire, or damage to your home or other property.
- The app sends commands to a real machine that heats up and moves. Never leave a printer running unattended unless you are sure it is safe, and keep a smoke alarm nearby.
- Calibration, tuning, console commands, macros you add yourself, automatic actions, smart plug control and changes to printer settings are all done at your own risk. Check the result before printing.
- The app does not replace your printer's own safety features. Klipper's thermal protection and the printer's hardware protections stay in charge.
- Features that work with other printers, filament units or third-party services (smart plugs, ntfy, Tailscale, Wear OS) depend on those working correctly, which the developer has no control over.
- WarRig Companion is not made by, or connected to, QIDI or any other printer maker. Using it may affect your printer maker's warranty or support.

By installing or using the app you accept these terms.

---

## License

**Copyright © 2026 RuntimeRangerVS. All rights reserved.**

WarRig Companion is closed source. You're welcome to download the official app builds from [Releases](https://github.com/RuntimeRangerVS/WarRigCompanionApp-Android/releases) and use them on your own devices. Copying, modifying or redistributing the app, its code or its graphics isn't allowed without permission. See [LICENSE](LICENSE) for the full terms.

WarRig Companion is an independent project. It is not made, endorsed or supported by QIDI Technology. QIDI, Klipper and Moonraker names are used only to describe compatibility.
