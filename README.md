# Vibrations: free Android auto clicker with text detection (OCR)

Vibrations taps your screen for you.

Tell it **where** to tap, or **what words** to look for, and it keeps tapping on its own while you do something else: skip buttons, "Continue" prompts, "Claim" and "Collect" buttons, anything you'd otherwise sit and press over and over. It reads the screen on your device with built-in text recognition (Tesseract OCR), so it works in any app.

**Free · no root · no ads · no account · no internet permission** (it cannot send anything off your phone) · Android 8+

**Download:** get `vibrations.apk` from the [latest release](https://github.com/pwntechx/Vibrations/releases/latest).

<p>
  <img src="screenshots/main.jpg" width="300" alt="Main screen: two independent tap slots, Vibration I and II">
  <img src="screenshots/text-detection.jpg" width="300" alt="Text detection: drag a box over the text to watch, type the words to tap">
  <img src="screenshots/rail.jpg" width="70" alt="The rail: pause, GO, tap, text and box controls for each slot while you use other apps">
</p>

## What it does

Vibrations has two independent tap jobs, **Vibration I** and **Vibration II**. Each one can tap a fixed spot, tap words it finds on screen, or both. You set them up in the app, then control them from a small rail while you use other apps.

### Tap a spot on a timer (Single Location Auto Tap)

1. Turn on **Single Location Auto Tap**. A circle appears on screen.
2. Drag the circle onto the button you want pressed.
3. Set the **Interval (ms)**: the time between taps. 3000 is one tap every 3 seconds; the line under the box shows it in seconds. Leave it empty and it uses the default, 5 seconds.
4. Press **START**. It taps that spot every interval until you press STOP.

Good for anything that always sits in the same place: a "Next" button, a skip arrow, a reload button.

### Find words and tap them (Text Detection Auto Tap)

1. Turn on **Text Detection Auto Tap**. A box appears on screen.
2. Drag the box over the part of the screen where the button shows up. Drag the bottom-right corner to resize it, and use the × to close it.
3. In **Target text**, type the words to look for, separated by `;`, for example `Start;Exit;Continue`. Upper and lower case don't matter, and part of a word is enough (`Contin` matches "Continue").
4. Press **START**. Vibrations reads the box about every 1.5 seconds. When one of your words appears, it taps right on that word, at most once per interval.

Details that make it dependable:
- **One tap per cycle.** If several of your words appear on the same button, it taps once, on the clearest match, not on each word.
- **No blind taps.** If it can tell the word is there but can't pin down exactly where, it skips that cycle and waits for the next reading instead of tapping a guess.
- **Scan whole screen.** Turn this on to look everywhere instead of inside a box. This is useful when the button can appear anywhere.
- **Watch a second spot too.** Some buttons move: a panel that is sometimes collapsed and sometimes expanded. Turn this on and a second, dashed box appears; it looks in both places.
- **Both at once.** With text detection and the circle both on, the circle keeps tapping on its interval while the words are tapped whenever they appear.

### Start later (DELAY 30s)

Press **DELAY 30s** instead of START to begin 30 seconds from now. That gives you time to switch to the other app and get it ready. The countdown shows as WAIT on the slot and on the rail.

### Two jobs at the same time

Vibration I and Vibration II each have their own interval, circle, boxes, words and delay. Run one on a timer and the other on text, or both on different buttons. Their boxes are colour-coded so you can tell them apart (I is cyan, II is amber).

### The rail

While Vibrations is running, a slim rail stays at the edge of the screen on top of any app, so you never have to come back to Vibrations to control it.

- **pause:** stops everything that's running; press it again to resume exactly the jobs it stopped.
- **I ✎ / II ✎:** opens a small editor to change that job's interval and words without leaving the app you're in.
- **GO:** starts or stops that job.
- **tap / text / box 2:** turn the circle, the text box and the second box on or off.
- **close:** removes the rail.
- **‹** folds the rail into a small tab at the edge; tap the tab to bring it back. Drag the top of the rail to move it.

While jobs are running, the rail fades to about a third so it doesn't cover what you're watching. It comes back to full for a few seconds when you touch it.

### Everything else

- **clear** empties a field. **reset overlay** puts that job's circle and boxes back where they started.
- **The OCR pill** at the top turns screen reading on or off. The status line under the title tells you what's happening: READY, SCREEN READING ACTIVE, or what's missing.
- **It remembers.** Your intervals, words and where you left the circle and boxes are kept for next time.
- **A story inside.** Tap the VIBRATIONS title to read *The Wake Primer*.

## Permissions, and why

- **Accessibility:** this is what lets Vibrations tap on your behalf. Android asks you to turn it on in Settings.
- **Screen recording:** only needed for text detection, so the app can read the words in your boxes. Android shows its own consent prompt, and the app shows a notice while reading is on.

## Install

1. Download `vibrations.apk` on your Android device.
2. Allow your browser or file manager to install unknown apps when Android asks.
3. Open Vibrations and grant the permissions it requests (it needs them to tap and to read the screen).

Everything runs on your device; nothing is uploaded. When text detection reads a box and finds nothing, the app may save that box as a picture in `Download/ocr_debug` to help troubleshooting. These are deleted automatically after 5 minutes. It also keeps a small activity log in `Download`.

## FAQ

**Is this an auto clicker for Android?**
Yes. Vibrations is an auto clicker (also called an auto tapper or tap automation app). It can repeat taps on a timer at a fixed position, like a classic clicker, and it can also tap buttons by reading the words on them.

**Does it need root?**
No. It uses Android's Accessibility service to tap, which any phone or tablet on Android 8 or newer supports.

**Can it click a button that moves or only appears sometimes?**
Yes. That's what text detection is for: it watches for the button's words and taps only when they appear, wherever they are inside the box (or anywhere, with scan whole screen).

**Does it work in games and other apps?**
It taps whatever is on screen, in any app. Text detection works best on clear, readable button text.

**Does it collect my data?**
No. The app has no internet permission, no ads, no analytics and no account. Screen reading happens on your device and stays there.

**Is it safe to install from GitHub?**
The APK is published here with its SHA-256 checksum on the release page, so you can check that your download is the same file.

## Notes

- This release is signed with a debug key. A future build signed with a different key will need you to uninstall this one first.
- This repository distributes the app only; the source is not published.

## Support

Vibrations is free. If it helps you, you can leave a tip: <https://buymeacoffee.com/AureliusNetwork>
