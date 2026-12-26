# Wall LED

Control a Bluetooth LED strip from your PC or Android phone, and turn it into a music light show.

Made for the cheap **LEDDMX** controllers (they advertise as `LEDDMX-00-xxxx` / `LEDDMX-03-xxxx`) that normally come with the *LED LAMP* phone app. An open-source **LED LAMP app alternative** that runs in the browser with **Web Bluetooth**.

**Try it:** open **[https://heditrigui.github.io/wall-led/](https://heditrigui.github.io/wall-led/)** in Chrome or Edge. No strip? Try the **[demo](https://heditrigui.github.io/wall-led/led-control.html?demo)** to click around the whole interface.

<p align="center"><img src="docs/screenshot.png" width="720" alt="Wall LED control page on a PC and on a phone: tabs for color, effects, music and screen sync, with the music show open"></p>

The app has four tabs: **Color**, **Effects**, **Music** and **Screen** (PC only). They are at the bottom on a phone and in a sidebar on a PC. The menu holds **Strips**, **Schedules**, **Settings** and **About**. The top bar shows on every tab whether a strip is connected, a power button, and what is running (music show, effect, screen sync, wake-up), which you can tap to stop.

- **Color**: on / off, color, brightness, presets, and **scenes**: save the current color, brightness and effect under a name and bring it back with one tap
- **Several strips at once**: connect as many LEDDMX controllers as you like; every command goes to all of them in sync, and each strip has its own on / off
- **Effects**
  - **Animated effects** the app plays itself: rainbow, fade, breathe, jump, strobe, heartbeat, candle, fire, police and storm, in any color theme and at any speed. They work on any controller and keep several strips in sync
  - The controller's **210 built-in effects**, with favorites
  - **Custom pattern** *(experimental)*: up to 16 colors of your choice, a mode and a direction, stored in the controller. Reported to work on some RGBIC strips; the tested LEDDMX-03 strip ignores it
- **Music light show**: listens to the phone or PC microphone (or, on the PC, to the computer's own sound) and drives the strip in real time
  - **Show** mode flashes on every beat, cycles through a color theme, hits white on beat 1, breathes during breakdowns and strobes on the drop
  - **Wave**, **Bass**, **Strobe**, **Pulse** and **Spectrum** modes
  - Color themes: Neon, Fire, Ocean, Jungle, Police, Rainbow, Candle, your own themes, or the picker color
  - Tempo lock: [BeatSense](https://github.com/heditrigui/beatsense)'s tempo detector finds the BPM and the beat phase, and each flash fires slightly early to cancel out Bluetooth delay. **Tap the beat** to set the tempo yourself, and **½×** / **2×** fix a tempo read at half or double speed
  - Fine-tuning: sensitivity, flash strength, flash length, glow between beats, delay fix, and a color change every 1, 2 or 4 beats. Save it all as a **music preset**
  - DJ controls: hold Space to strobe, hold B for blackout, press D for a drop, T to tap the beat, 1–9 for themes, M for the next mode
- **Strip microphone**: controllers with a built-in microphone can run their own music effects. The app only switches it on and picks the effect; it can't hear that microphone, so BPM and the show modes don't apply
- **Screen sync** (PC): the strip follows the colors on your screen, like an ambient light behind a TV or monitor
- **Schedules**: e.g. "Sunset at 19:00, off at 23:30" on chosen days, and a **wake-up fade** that brightens over N minutes to reach full brightness at the set time
- **Settings**: light or dark look, your color themes, and backup: export your scenes, themes, presets, favorites and schedules to a file and import them on another device

No server, no account, no install on the PC: it's one HTML file.

## Use it on a PC (Windows, macOS, Linux, ChromeOS)

1. Open **[https://heditrigui.github.io/wall-led/](https://heditrigui.github.io/wall-led/)** in **Chrome** or **Edge** (they support Web Bluetooth). You can also download [`led-control.html`](led-control.html) and open it from disk.
2. Close the LED LAMP app on your phone first. The controller accepts only one connection at a time.
3. Click **Connect** and pick your `LEDDMX-…` strip. To add more strips, click **Add a strip** and pick the next one.

To drive the show from music playing on the PC, choose **Computer sound**, then pick *Entire screen* and turn on *Share system audio* when the browser asks.

For **screen sync**, click **Sync with the screen** and pick the screen or window to follow. *Vivid* takes the color from the most colorful parts of the picture; *Average* uses the whole picture. It keeps running while the tab is in the background.

Scenes and schedules are saved in the browser. In the browser, schedules run while the page is open (a background tab is fine) and a strip is connected.

## Use it on Android

Download the APK from the [latest release](../../releases/latest), open it on your phone and allow installing from your browser or file manager. It needs Android 12 or newer.

The app shows the same page, with Bluetooth handled natively, because Android's WebView has no Web Bluetooth. On the phone the show listens through the microphone, and the screen stays on while it runs. Tap **Add a strip** again to connect more strips; each tap connects the next strip it finds.

Schedules also run while the app is closed: an alarm starts a short background service that connects to the strips the phone has used before and sends the scene (or runs the wake-up fade), then disconnects. Keep the strips in range and the LED LAMP app closed. Screen sync is PC only.

### Build it yourself

You need JDK 17 and the Android SDK (platform 35).

```bash
cd android
./gradlew assembleRelease
```

The APK lands in `android/app/build/outputs/apk/release/`. The build copies `../led-control.html` into the app automatically, so both versions always match.

## Protocol

The controller exposes GATT service `ffe0` with characteristic `ffe1` (write without response). Every command is 9 bytes:

| Command | Bytes |
|---|---|
| Power on | `7B 00 04 01 00 00 FF 00 BF` |
| Power off | `7B 00 04 00 00 00 FF 00 BF` |
| Color | `7B FF 07 RR GG BB 00 FF BF` |
| Brightness (pct 0–100) | `7B FF 01 (pct*32/100) pct 00 FF FF BF` |
| Built-in effect (1–210) | `7B FF 03 idx FF FF FF FF BF` |
| Strip microphone on with effect eq (1–…), off with 0 | `7B FF 0B eq 00 FF FF FF BF` |

Verified on an `LEDDMX-03` controller. The on/off frames differ from the ones documented elsewhere for these controllers (`7B FF 04 03/02 …`), which did nothing on this unit.

Not every controller has a microphone.

Experimental commands, documented by others for RGBIC strips. The tested `LEDDMX-03` RGBIC strip ignored them in all eight modes, so the app marks the custom pattern as experimental:

| Command | Bytes |
|---|---|
| Custom pattern color at position pos (from 1), of size n colors | `7B pos 0E FD RR GG BB n BF` |
| Custom pattern mode (0–7) | `7B FF 13 mode FF FF FF FF BF` |
| Custom pattern direction (0 forward, 1 reverse) | `7B FF 0D dir FF FF FF FF BF` |

Each strip needs its own Bluetooth connection, so commands to several strips go out side by side, within a few milliseconds of each other.

Thanks to [JENSLINJEMZ/ScreenSYNC](https://github.com/JENSLINJEMZ/ScreenSYNC) and [user154lt/LEDDMX-00](https://github.com/user154lt/LEDDMX-00) for documenting the color, brightness, effect, microphone and custom pattern commands.

## Project layout

```
led-control.html          the whole app (UI, Bluetooth, effects, music show, screen sync, schedules)
tests/logic.test.js       tests for the page's beat clock, commands, effects, screen colors, schedules and backups
android/                  Android wrapper
  app/src/main/java/com/wallled/app/
    MainActivity.kt       WebView host, permissions
    LedBle.kt             native Bluetooth links (one per strip), exposed to the page as window.AndroidBle
    Schedules.kt          alarms for the page's schedules
    ScheduleService.kt    runs a due schedule in the background
```

Run the tests with Node:

```bash
node tests/logic.test.js
```

The tempo detector in the page is copied from [BeatSense](https://github.com/heditrigui/beatsense) (`docs/tempo.js`, MIT).

## License

[MIT](LICENSE). Not affiliated with the makers of the LED LAMP app or the controllers.
