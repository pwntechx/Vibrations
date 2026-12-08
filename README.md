# Vibrations

Vibrations taps your screen for you.

Tell it **where** to tap, or **what words** to look for, and it keeps tapping on its own while you do something else: skip buttons, "Continue" prompts, "Claim" and "Collect" buttons, anything you'd otherwise sit and press over and over. It reads the screen on your device with built-in text recognition (Tesseract OCR), so it works in any app, with no internet and no account.

**Download:** get `vibrations.apk` from the [latest release](https://github.com/pwntechx/Vibrations/releases/latest).

<p>
  <img src="screenshots/main.jpg" width="300" alt="Main screen: two independent tap slots, Vibration I and II">
  <img src="screenshots/text-detection.jpg" width="300" alt="Text detection: drag a box over the text to watch, type the words to tap">
  <img src="screenshots/rail.jpg" width="70" alt="The rail: pause, GO, tap, text and box controls for each slot while you use other apps">
</p>

## What it does

- **Taps a spot on a timer.** Drag the circle onto a button, set how often (for example every 3000 ms), press START. It taps there until you stop it.
- **Finds words and taps them.** Turn on text detection, drag a box over the part of the screen to watch, and type the words, separated by `;` (`Start;Exit;Continue`). Whenever one of those words shows up in the box, Vibrations taps on it. With *scan whole screen* it looks everywhere and taps every match.
- **Watches a second spot.** If the button moves between two places (a panel that is sometimes collapsed, sometimes expanded), add a second, dashed box and it checks both.
- **Runs two jobs at once.** Vibration I and Vibration II are independent: each has its own interval, its own target and its own start delay (DELAY 30s gives you time to switch to the other app first).
- **Stays out of your way.** While it runs, a slim rail sits at the edge of the screen over any app, with pause, GO, tap, text and box controls for each slot. It fades when you're not touching it and folds into a small tab.
- **A story inside.** Tap the VIBRATIONS title to read *The Wake Primer*.

## Permissions, and why

- **Accessibility:** this is what lets Vibrations tap on your behalf. Android asks you to turn it on in Settings.
- **Screen recording:** only needed for text detection, so the app can read the words in your boxes. Android shows its own consent prompt, and the app shows a notice while reading is on.

## Install

1. Download `vibrations.apk` on your Android device.
2. Allow your browser or file manager to install unknown apps when Android asks.
3. Open Vibrations and grant the permissions it requests (it needs them to tap and to read the screen).

Everything runs on your device; nothing is uploaded. When text detection reads a box and finds nothing, the app may save that box as a picture in `Download/ocr_debug` to help troubleshooting. These are deleted automatically after 5 minutes. It also keeps a small activity log in `Download`.

## Notes

- This release is signed with a debug key. A future build signed with a different key will need you to uninstall this one first.
- This repository distributes the app only; the source is not published.

## Support

Vibrations is free. If it helps you, you can leave a tip: <https://buymeacoffee.com/AureliusNetwork>
