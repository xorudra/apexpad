<div align="center"><img src="logo.png" alt="ApexPad logo" width="90"/><h1>ApexPad</h1><p>Turn your Android phone into an F1 steering wheel. Real F1 buttons, tilt + touch steering.</p><p><a href="https://github.com/xorudra/apexpad/releases/latest"><img src="https://img.shields.io/github/v/release/xorudra/apexpad?style=flat-square&color=a3e635&labelColor=09090b&label=version" alt="Latest version"/></a> <img src="https://img.shields.io/badge/Android-9%2B-09090b?style=flat-square&labelColor=27272a" alt="Android 9+"/><br/><a href="https://github.com/xorudra/apexpad/releases/latest/download/ApexPad.apk"><img src="https://img.shields.io/badge/Download-ApexPad.apk-a3e635?style=for-the-badge&labelColor=09090b" alt="Download ApexPad.apk"/></a><br/><a href="#install">Install</a> · <a href="#controls">Controls</a> · <a href="#faq">FAQ</a></p></div>

## Connect

Connect to your PC, or open the controller without a connection.
Bluetooth connects only when you tap a device. No auto-connect.

| Mode | Setup |
|:--|:--|
| **Bluetooth**| Pair once in Windows. Nothing installed on PC. Optional: `START.bat` → press **B** for the Bluetooth helper (checks radio/pairing, opens Windows Bluetooth Settings / Game Controllers). |
| **Wi-Fi**| Send PC file from inside the app. |
| **Wired**| USB cable direct to PC + USB tethering ON + PC file. No Wi-Fi/router. Lowest latency. |

---

## Screenshots

<div align="center">

<img src="connect-v126.png" alt="Connect screen" width="100%"/>

**Connect**— Bluetooth · Wi-Fi · Wired

<img src="steering-v126.png" alt="F1 steering screen" width="100%"/>

**Drive**— F1 wheel · sticks · pedals · dials

</div>

---

## Features
- **Bluetooth direct**— pairs like a real gamepad, nothing on the PC
- **Tilt + touch**— tilt the phone, use the stick, or both
- **Fast input**— instant send on touch, no steering smoothing
- **Real F1 buttons**— <kbd>DRS</kbd> <kbd>ERS</kbd> <kbd>GEAR+</kbd> <kbd>GEAR−</kbd> <kbd>PIT</kbd> <kbd>RADIO</kbd>
- **Hold pedals**— LT brake / reverse, RT throttle. Hold for full, release for instant zero
- **F1 LED line**— green, red and blue line on the middle card matches throttle
- **Fullscreen**— front screen and controller fit the entire display
- **Calibration + Custom HUD**— per-device gyro/sensor calibration, move and resize controls
- **Inbuilt updates**— checks GitHub on open, updates itself
- **Audit fixes (v1.26)**— exact Steam Input steps (global generic + per-game override) in README, PC helper (press **T**) and README-FIRST; `START.bat` reports every failure code instead of silently closing, checks its files exist, rejects unknown options; gyro auto-centre gates loosened (still 300 ms within 5°) with a 5 s fallback capture that seeds the gravity offset so levelling returns to zero (steering can no longer stay dead waiting for a perfect hold); Wi-Fi/Wired TEST MODE now shows on the phone (status + toast + buzz) and web page, not only on PC. New PC file required.
- **Gyro/Bluetooth/menu repair (v1.25)**— gyro centre is gravity-gated so a rolled pose cannot become centre, calibration rejects settling rotation and uses last-window centre, Bluetooth uses safe QoS with session-race fixes, START.bat menu waits for typed choice (B then Enter). New PC file required.
- **Audited repair (v1.24)**— Bluetooth and Wi-Fi sessions are now mutually exclusive, Wi-Fi certificate is pinned per PC after first connect (a changed certificate is blocked), gyro centre falls back safely when reasonably still, gravity anchor follows your captured centre, update prompts survive driving and installer returns, Bluetooth scan list never rebuilds under your finger, receiver stuck-button, pairing-code rotation after mass guessing, connection caps and certificate fixes. New PC file required.
- **Deep repair (v1.23)**— fixed auth parsing so binary+UDP fast path and real ping actually activate, added CHANGE_WIFI_STATE so low-latency Wi-Fi lock works, pedals no longer flood packets, wired bind fallback + honest already-connected message, gyro still-gated centre (no forced wrong centre), calibration movement rejection, Bluetooth OIL/DIFF/BIAS auto-assign to D-pad, stale input reset, updater no duplicate chains / corrupt cache cleared. New PC file required.
- **Real Wi-Fi ping + wired fixes + Bluetooth helper (v1.22)**— the live ms on Wi-Fi/Wired now measures the actual UDP input path (receiver ack echoes each frame) instead of a 1-second TCP ping that inflated and stuck after spikes; axis flooding capped so input no longer queues behind its own noise (high ping), button edges still instant. Wired USB scan fixed across phone makers (rndis/usb/ncm/eth tether interfaces, manual PC-IP entry, wired address shown first on PC). `START.bat` now opens a menu: Enter = Wi-Fi/Wired receiver (virtual Xbox pad + rumble), **B** = Bluetooth helper (read-only check of radio/service/paired devices, opens Windows Bluetooth Settings and Game Controllers, never pairs or installs anything, and does not start the receiver so games never see two pads), Q = quit. New PC file required (inside the app and in the release)
- **Gyro estimator replaced (v1.21)**— steering now uses game-rotation-vector twist about the screen normal relative to a captured centre, fused with raw gyro. Works upright, pitched back and flat; calibration accepts any stable hold (no level gate) and centre auto-captures when you open the controller holding still. Gravity can only correct small drift, never yank steering to one side. App update only; PC file unchanged
- **Direct wired USB (v1.20)**— tap WIRED: app detects the USB cable link, opens USB tethering settings if needed, scans only the cable network, and opens pairing directly when one PC is found. No router or Wi-Fi needed
- **Gyro flip fix (v1.19)**— sensorLandscape so reverse-landscape hold cannot read 180 degrees/full lock; any flip re-seeds from gravity; flat-hold calibration rejected; pitched-hold drift correction floored
- **Auto-assign + gyro centre + touch sensitivity (v1.18)**— F1 buttons now also press the standard Xbox button doing that job (GEAR+=A, DRS/PIT=Y, ERS/K1=LB, RADIO=RB, MFD=B) on Bluetooth and Wi-Fi, axis order corrected to standard Xbox order, digital LT/RT added, MODE no longer invisible Guide. Gyro centre beyond 12 degrees is discarded/rejected so steering cannot sit full one side. Touch stick needs less travel and sensitivity is stronger; resting thumb no longer dilutes tilt. New PC file required. Bluetooth: remove ApexPad on Windows and re-pair once (descriptor changed)
- **Update check fix (v1.17)**— in-app update no longer depends on the rate-limited GitHub API that could silently fail on shared networks; it uses the releases redirect, re-checks every 3 minutes while open, and a deferred prompt re-appears when dialogs close. If an older version does not show the update, install the APK from the latest release once manually. App update only; PC file unchanged
- **Gyro centre + calibration fix (v1.16)**— fixed steering tilting to one side and calibration not working: display rotation now tracked live (stale rotation read level as ±90°), absurd saved centres auto-reset, calibration uses median centre with realistic hand-held gates, full 3-axis gyro bias correction. App update only; PC file unchanged
- **Lowest latency (v1.15)**— Bluetooth QoS requests 6.25 ms first (11.25 ms HID fallback), anti-sniff heartbeat, gyro lead prediction, Wi-Fi UDP fast path with binary frames (new PC file required for UDP; old receiver still works), shorter tap latches, receiver 1 ms timer + above-normal priority. App-side delay about 1-2 ms; remaining delay is Bluetooth interval, Wi-Fi round-trip and game polling
- **Gyro fix (v1.12)**— heavy gyro issues fixed: level reads straight (uncalibrated no longer full lock), full roll-rate fusion for pitched gaming hold, sensors off main thread, calibration tap-settle + stillness gate, drift re-learn, calmer centre curve
- **Auto-update every open (v1.11)**— missed update shows again on next open/resume, no snooze hiding it. Lower latency: 4 ms axis/sensor stream
- **Live latency (v1.10)**— network icon with live ms on the driving screen. Wi-Fi/Wired shows real measured round-trip; Bluetooth shows a typical ~7-15 ms range (HID has no reply path, so no fake precise number). Green good, yellow ok, red bad
- **Deep fix (v1.9)**— Bluetooth first and tap-only, never auto-connects; button release instant after long holds; calibration deadzone honoured; L3/R3 needs deliberate hold; update asks before downloading
- **Button sync + turns (v1.8)**— quick taps always register; sensitivity slider now controls tilt steering too
- **Stable connection (v1.6)**— fixed disconnect after a few seconds on Wi-Fi and Bluetooth
- **Black UI**— pure black screens, middle LED line glows at full throttle

<details open>
<summary><b> Calibration and Custom HUD</b></summary>

Open the menu inside the controller for steering mode, sensitivity, calibration and Custom HUD. Calibration samples gyro and sensors on your device. Custom HUD lets you move and resize the main controls.
</details>

<details>
<summary><b> Wi-Fi / Wired PC file</b></summary>

The PC receiver file is <b>inside the app</b>. Tap <b>WI-FI</b> or <b>WIRED</b> → <b>Send PC file</b> / <b>Download PC file</b> → run <code>START.bat</code> on PC → press Enter (Wi-Fi/Wired) → <b>Scan PC</b>. Press <b>B</b> in START.bat instead for the Bluetooth helper.<br><b>Wired:</b> connect USB cable phone to PC → tap <b>WIRED</b> → turn <b>USB tethering</b> ON if asked → run <code>START.bat</code> → tap <b>WIRED</b> again → enter pairing code.
</details>

<details>
<summary><b> Steam Input</b></summary>

Bluetooth mode is a <b>generic HID gamepad</b>, not a virtual Xbox pad, so Steam needs <b>both</b> switches (one time):
1. Connect ApexPad over Bluetooth first, keep it connected.
2. Steam → <b>Settings → Controller</b> → turn ON <b>Enable Steam Input for generic controllers</b>. ApexPad should appear in detected controllers.
3. Library → right-click the game → <b>Properties → Controller</b> → set override to <b>Enable Steam Input</b> (not default). Repeat per game — each game has its own override.
4. Launch the game <b>from Steam</b> (overlay on: Settings → In Game). In game pick the Xbox/Steam controller; assign steering/brake/throttle once if asked. Extra F1 buttons may need one-time assignment.
Still ignored? Fully quit the game, re-check step 3, relaunch. Double inputs? That game reads the generic pad natively — set its override back to <b>Disable Steam Input</b>. Non-Steam game: Games → Add a Non-Steam Game, then step 3 on it — or use Wi-Fi/Wired (real virtual Xbox pad, no Steam switches). Same steps in the PC helper: `START.bat` → **B** → **T**.
</details>

---

## Install

1 minute. Bluetooth needs nothing on the PC.

1. Download [`ApexPad.apk`](https://github.com/xorudra/apexpad/releases/latest/download/ApexPad.apk)
2. Install on Android phone
3. Open ApexPad, tap **BLUETOOTH**
4. Tap your PC in the scan list and pair
5. Steering screen opens. **Drive.**

---

## How it works

| Step | What happens |
|---|---|
| 1 | Open ApexPad and tap BLUETOOTH, WI-FI or WIRED |
| 2 | Bluetooth: phone connects direct to PC, no PC file |
| 3 | Wi-Fi / Wired: send the PC file from the app, run START.bat on PC |
| 4 | Steering screen opens, controls go to your game |

---

## Controls

| Control | Working |
|---|---|
| **Tilt / Left stick**| Steering |
| **Right stick**| Camera / look |
| **LT · BRAKE / REV**| Hold for full brake / reverse |
| **RT · THROTTLE**| Hold for full throttle |
| **GEAR+**/ **GEAR−**| Gear up / down |
| **DRS**| Open rear wing |
| **ERS**| Electric power boost |
| **PIT**| Pit stop / box call |
| **RADIO**| Race engineer |
| **MFD**| Race settings menu |
| **LOOK**| Look back / around |
| **DIFF / MODE / BIAS**| Setup dials |
| **K1 / OIL**| ERS deploy / oil pressure (auto-assign LB / D-pad up) |
| **N / P**| Neutral / pit limiter (View / Menu) |
| **LB / RB**| Bumpers |
| **A / B / X / Y**| Standard Xbox buttons |
| **D-pad**| Hat directions and diagonals |
| **L3 / R3**| Hold stick still briefly to click |
| **VIEW / MENU**| Back / Start |
| **Menu (gear)**| TOUCH · TILT · BOTH · INVERT · sensitivity · calibration · Custom HUD |

> Steering, sensitivity, calibration and Custom HUD are in the controller menu.

---

## Latency

Zero latency is not physically possible on any controller. ApexPad sends input instantly on touch, with no steering smoothing.

| Connection | Latency |
|---|---|
| Wired | ~7–10 ms estimated frame-visible |
| Wi-Fi | ~8–12 ms estimated frame-visible on a good LAN |
| Bluetooth | ~11–18 ms estimated frame-visible |

*Depends on phone, PC hardware, distance and interference.*

---

## Inbuilt updates
- Auto-checks when the app opens, no update button
- Downloads new `ApexPad.apk` from GitHub Releases
- Android asks for one tap on Install. No delete or reinstall needed
- PC file inside the app updates with it

---

## FAQ

<details>
<summary><b>Install anything on the PC?</b></summary>

Not for Bluetooth. Wi-Fi and wired use a receiver file built inside the app — send it to the PC from the phone.
</details>

<details>
<summary><b>Which games work?</b></summary>

Any PC game that accepts a gamepad, designed around F1 controls. On Steam over Bluetooth, enable Steam Input for generic controllers AND set the game's Properties → Controller override to Enable Steam Input (see Steam Input above).
</details>

<details>
<summary><b>Does vibration work?</b></summary>

The app can vibrate if the host sends rumble back. It depends on connection mode and game, so it is not guaranteed.
</details>

<details>
<summary><b>What do I need?</b></summary>

Android 9+ phone with Bluetooth and a Windows PC. Wi-Fi needs the same network; wired needs USB tethering.
</details>

---

## Roadmap
- [x] Bluetooth HID gamepad, direct to PC
- [x] F1 wheel UI, dials, hold pedals, LED throttle line
- [x] Tilt + touch, calibration, Custom HUD, fullscreen
- [x] Wi-Fi / wired, PC file inside app
- [x] Inbuilt updates
- [x] v1.9 deep diagnosis fixes
- [x] v1.10 live latency icon
- [x] v1.15 lowest latency (Bluetooth QoS, gyro prediction, Wi-Fi UDP)
- [x] v1.26 audit fixes: Steam steps, START.bat failure reporting, gyro fallback capture, phone TEST MODE signal
- [x] v1.25 gyro/Bluetooth/START menu repair
- [x] v1.24 audited repair: mutually exclusive sessions, TLS pinning, gyro centre fallback, receiver hardening
- [x] v1.23 deep repair: UDP fast path actually activates (auth parse fix), Wi-Fi low-latency lock permission, gyro centre/calibration, Bluetooth OIL/DIFF/BIAS auto-assign, updater reliability
- [x] v1.22 real Wi-Fi ping (UDP ack RTT), wired USB scan fixes, START.bat Bluetooth helper
- [x] v1.21 gyro estimator replaced (twist centre, any-hold calibration)
- [x] v1.20 direct wired USB
- [x] v1.19 gyro flip/flat-hold fix
- [x] v1.18 auto-assign keys, gyro centre, touch sensitivity
- [x] v1.17 update check fix
- [x] v1.16 gyro centre + calibration fix
- [x] v1.12 heavy gyro fix
- [x] v1.11 update every open + lower latency
- [x] v1.8 button sync + turn sensitivity
- [x] v1.6 stable connection fix, black UI
- [ ] More layouts
- [ ] Per-game profiles
- [ ] iOS version

---

## Contributing

Open an [issue](https://github.com/xorudra/apexpad/issues) with phone model, connection mode and what happened.

## License

No license file yet — all rights reserved by the author until one is added.

---

<div align="center">

<img src="logo.png" alt="ApexPad logo" width="48"/>

[ Download latest release](https://github.com/xorudra/apexpad/releases/latest)

</div>
