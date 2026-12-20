# AA Phone Dongle

🇬🇧 **English** · [🇻🇳 Tiếng Việt](README_vi.md) · [🇨🇳 简体中文](README_zh.md)

Turn a spare Android phone into a **wireless Android Auto dongle** for any car head unit that already supports wired Android Auto.

> ⚠️ This app is experimental. Compatibility and automatic reconnection depend heavily on your specific phones and head unit.

## Screenshots

<video src="screenshots/aadongle_demo_en.mp4" controls width="720">
  ▶️ <a href="screenshots/aadongle_demo_en.mp4">Watch the setup walkthrough</a>
</video>

*Setup walkthrough — from granting permissions and Bluetooth pairing to projection on the car screen.*

## How it works

```text
Main Android phone            Spare Android phone              Car head unit
Android Auto          <-->    AA Phone Dongle          <-->    Wired Android Auto
                    Bluetooth + Wi-Fi                   USB
```

1. The **spare phone** stays plugged into the car's USB data port and runs AA Phone Dongle.
2. Your **main phone** connects to it wirelessly and runs the real Android Auto session — navigation, music, and supported apps.
3. **Bluetooth** sets up the link and exchanges the Wi-Fi hotspot credentials automatically; **Wi-Fi** carries the Android Auto stream; the dongle relays it over **USB** to the head unit.

Install AA Phone Dongle **only on the spare phone**. It cannot add Android Auto to a head unit that doesn't already support wired Android Auto, and it does not support Apple CarPlay.

## Features

- Wireless Android Auto bridge built from a spare Android phone.
- Automatic Bluetooth pairing and Wi-Fi credential exchange.
- Live connection status: the connected phone's name (when available) and recent data-transfer activity.
- Shows the current hotspot SSID (no password or QR code needed — credentials pass over Bluetooth).
- Optional **auto-start when USB is connected**.
- One-tap **Stop dongle** / **Enable dongle**.
- **Video tuning** (fps, keyframe interval, max resolution) with a live codec-latency meter.
- **Audio tuning** for music — bass/treble EQ and loudness compression, at no bandwidth cost.
- **Speed bubble overlay** fed by a HUD (VietMap or GOFA), with an overspeed beep.
- **Run any Android Auto app in development** — show every app built for Android Auto, including ones still in development, without publishing them to Google Play or Internal Testing first.
- **Simulate always parked** to keep apps usable while moving (disables a safety feature).
- English, Vietnamese and Simplified Chinese interface, with the app version shown in the title.

## Requirements

| Component | Requirement |
| --- | --- |
| **Dongle phone** | Android 8.0+ (Android 11+ recommended), Bluetooth, local Wi-Fi hotspot support, USB accessory support |
| **Main phone** | Wireless Android Auto support, with Android Auto already set up |
| **Car head unit** | Working wired Android Auto, connected via its USB data port |
| **USB cable** | A cable that supports **data transfer** (not charge-only) |

> The minimum install version is **Android 8.0** (API 26), but **Android 11+ is recommended**: on Android 8–10 the automatic USB reset between sessions (embedded ADB / wireless debugging) is unavailable, so you reconnect USB manually. Tested: a **Pixel 2 (Android 11)** dongle — the most stable — and an **LG V20 (Android 9)**, which works but is **less stable**, with a Pixel 8a main phone. This is not a broad compatibility certification.

## First-time setup

### 1. Prepare the phones

1. Install the AA Phone Dongle APK on the **spare phone**.
2. On the **main phone**, finish Android Auto setup and enable wireless Android Auto if the option exists.
3. Turn on Bluetooth and Wi-Fi on both phones.
4. Keep mobile data available on the **main phone** for online navigation and music — the dongle's hotspot is local only and provides no internet.

**On the main phone, keep Android Auto enabled** — that phone runs the projection session.

### 2. Enable wireless debugging (ADB) on the dongle phone — recommended

The dongle pairs with the phone's **own** wireless-debugging daemon so it can run a few privileged actions as the shell user: **reset the head unit's USB between sessions** (so Android Auto restarts cleanly) and **disable the dongle phone's own Android Auto**. There is no Shizuku and no root.

This is **recommended but optional**. If you skip it, turn off the ADB option in the app (it then runs in "no-ADB" mode) and reconnect USB / restart the head unit manually between sessions. With ADB connected, these steps are automatic.

Pair the app from the phone itself:

1. On the dongle phone, enable **Developer options** (Settings → About phone → tap **Build number** 7 times).
2. Connect the dongle phone to **Wi-Fi** — wireless debugging requires an active Wi-Fi connection to turn on.
3. Settings → System → Developer options → turn on **Wireless debugging**.
4. In AA Phone Dongle's **Setup guide**, on the **ADB (wireless debugging)** step, tap **Pair**. The app posts a *"Pair ADB for the dongle"* notification with a code field.
5. Back in **Wireless debugging**, tap **Pair device with pairing code**. Android shows a **6-digit code**.
6. Enter that code in the dongle's notification. When it reports **Paired**, the app connects ADB automatically.
7. If the step later shows *"Paired but not connected"*, make sure Wi-Fi is on and **Wireless debugging** is enabled, then tap **Reconnect** (or **Connect ADB** on the main screen).

> **Alternative — pair from a computer:** enable USB debugging, plug the dongle phone into a computer, and run the `adb` command the app displays under the ADB step. You only need to pair once; afterwards the app reconnects on its own over Wi-Fi.

Once ADB is connected, the app can disable the dongle phone's own Android Auto for you (the **Android Auto off** step offers a one-tap action). Without ADB, disable it manually: Android Settings → Apps → Android Auto → **Disable** (menu names vary by device; simply closing the app does not disable it).

### 3. Grant permissions

1. Open AA Phone Dongle and go to the **Setup guide**.
2. Tap **Grant permissions** and allow each request (nearby devices, Bluetooth, Wi-Fi/location, notifications — the exact set depends on your Android version).
3. Allow background operation if your phone's battery settings restrict the app.

### 4. Connect the two phones over Bluetooth — required first

> **The main phone must be paired *and connected* to the dongle phone over Bluetooth before you continue.** Turning Bluetooth on is not enough, and pairing only with the car does **not** replace this step.

1. On the dongle phone, tap **Pair Bluetooth** on the main screen and accept the visibility prompt.
2. On the **main phone**, open Bluetooth settings, scan, and select the **dongle phone's Bluetooth name**.
3. Confirm the pairing code on both phones. If they're already paired, just select the dongle phone in the main phone's saved devices to reconnect.
4. Make sure the two phones are actually **connected** before moving on to the car.
5. Back in the setup guide, choose whether to enable **Start automatically when USB is connected**, then tap **Finish and enable dongle**.

### 5. Connect to the car

1. Plug the dongle phone into the head unit's **wired Android Auto USB port** with a data cable.
2. If Android asks which app to open or for USB accessory access, choose AA Phone Dongle and allow it.
3. If the dongle is stopped, tap **Enable dongle**.
4. Accept any Android Auto prompts on the main phone or head unit.
5. Wait for Android Auto to appear on the head unit. The app shows **Connecting to [phone name]** when the name is known, and **Transferring data** while traffic flows.

You normally don't join the hotspot manually — its credentials are exchanged over Bluetooth. Android picks the SSID, password, and band, and the SSID may change between sessions.

## Everyday use

- With USB auto-start on, just plug the dongle into the car and keep Bluetooth/Wi-Fi enabled on the main phone. Permissions and background execution must stay available.
- Tap **Stop dongle** to end a session, then **Enable dongle** to start again.
- If the head unit won't reconnect or the app asks you to reconnect USB, unplug and replug the cable — the app cannot force a physical USB reset.
- **Transferring data** means relay traffic is recent; it does not by itself confirm the head unit is displaying correctly.

## Manual hotspot (optional, for 5 GHz / a fixed name)

Normally the dongle starts the hotspot automatically, but on Android that hotspot is usually **2.4 GHz** and its SSID can change between sessions. For smoother video you can run your **own hotspot on 5 GHz** instead. Turn on **Manual hotspot** in the **Connection** card:

1. Tap **Hotspot SSID / password** and enter a name (SSID) and a password of **at least 8 characters**, then save.
2. Open your phone's **Settings → Hotspot** and turn it on with **exactly that same name and password**. Pick the **5 GHz band** there if your phone offers it.
3. The setting applies on the **next session** — the dongle waits for your manual hotspot and connects the main phone to it.

Turn **Manual hotspot** off to go back to the automatic hotspot.

> Why manual: on some Android versions the app cannot start a hotspot with a custom SSID or force 5 GHz, so you create the hotspot yourself and the dongle uses it.

## Video & audio tuning

### Video settings

Open the **Video settings** row. Changes apply on the **next connection**.

- **Frames per second** — 30 (default) or 60. 60 is smoother but much heavier; pick it only on a powerful dongle phone.
- **Keyframe interval** — 1 / 2 (default) / 4 s. Shorter recovers from glitches faster; longer looks sharper.
- **Max resolution** — Auto (follow the head unit) / 720p / 1080p. Cap it lower to lighten the load on weaker phones.
- **Codec latency** — a live read-only p50/p95 meter. A p95 under ~33 ms means the phone is keeping up at 30 fps. Shown only while a session is running.

### Audio settings

Open the **Audio settings** row. This affects **music/media only** (speech and system sounds are untouched) and costs no extra bandwidth. Changes apply immediately.

- **Bass / Treble** — shelf gains, −12…+12 dB. Boosting too much can distort; keep it moderate.
- **Boost loudness (compression)** — Off / Low / Medium / High. Compresses dynamics to raise perceived loudness with distortion protection. Higher = louder and fuller but more "pumping".

## Speed bubble overlay (HUD)

The dongle integrates with **GOFA** and **VietMap** HUDs: it draws a speed bubble on the projected screen showing your current speed, the speed limit, and speed-camera warnings, with an optional beep when you exceed the limit. Set it up under the **"Overlay settings"** row.

![Speed bubble overlaid on the projected video, showing the speed limit and current speed](screenshots/speed-bubble.webp)

## Run apps still in development

Show **every app built for Android Auto, including ones still in development** — no need to publish them to Google Play or Internal Testing first. Handy for testing your own Android Auto apps on a real car screen.

## Simulate always parked

Reports an unrestricted/parked state to the phone, lifting Android Auto's driving restrictions so apps like native YouTube keep playing while the car is moving. ⚠️ **Do not use while driving** — it disables a safety feature. It applies immediately and your choice is **remembered between sessions**.

![Native YouTube playing on the head unit while the car is moving, with "Simulate always parked" enabled](screenshots/youtube-always-parked.webp)

## Raw relay

**Raw relay** in the **Connection** card is a comparison mode that forwards the Android Auto stream byte-for-byte between phone and head unit. When it is on, **none of the advanced settings apply** — no video re-encode, no audio EQ/loudness, and no overlay (speed bubble). It is not saved and takes effect on the next session.

## Current limitations

- **USB reconnection can be intermittent**, especially after Stop/Start, replugging, or a slow initial handshake. Some head units restart USB while the phones are still connecting.
- **USB recovery is limited** — the app can retry the protocol session but cannot force the head unit to detect a fresh physical connection. Manual cable reconnection may be needed.
- **Hotspot settings are system-managed** — a fixed SSID or specific Wi-Fi band isn't guaranteed, and some ROMs restrict access to hotspot network info, which can block the connection.
- **Abrupt disconnection can leave audio stuck or buzzing** on some head units. Shutdown handling has improved this but isn't verified across all head units or force-stop scenarios.
- **One active session only** — seamless switching between multiple phones isn't provided.
- Background restrictions, power, heat, and wireless conditions all affect stability. Long sessions and broad device compatibility still need testing.

## Troubleshooting

| Symptom | What to try |
| --- | --- |
| Head unit doesn't detect the dongle | Confirm wired Android Auto works on that USB port, try another data cable, and approve USB accessory access. |
| Bluetooth paired but projection won't start | Check Android Auto on the main phone, keep Bluetooth/Wi-Fi on, and confirm all dongle permissions are granted. If it persists, unpair the two phones on **both** devices, then pair and reconnect. |
| Phones connect but head unit stays blank | Stop the dongle, replug USB, and enable it again. Report the issue if it repeats. |
| Head unit keeps reconnecting during startup | Note the sequence and status — startup/reconnection compatibility is a known limitation. |
| Audio freezes or buzzes after disconnection | Tap **Stop dongle**; if the head unit stays stuck, unplug USB before starting a new session. |
| Auto-start doesn't work | Open the app and check the USB auto-start setting, permissions, and background restrictions, then replug USB. |

When reporting an issue, include: **both phone models and Android versions**, the **head unit model**, the **app version/build type**, and the **exact steps** that triggered it. Note whether Android Auto was force-stopped or USB was unplugged. Strip personal info and Wi-Fi credentials from any logs you share.

## Disclaimer

This is an independent, unofficial project. It is **not affiliated with, endorsed by, or sponsored by Google, VietMap or GOFA**, and it does not advertise or promote them. Android Auto is a trademark of Google LLC; VietMap and GOFA are names of their respective owners. These names are used only to describe compatibility.

---

Made by [@thucngv](https://github.com/thucngv) in Hanoi
