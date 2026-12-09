<div align="center">

<img src="logo.png" alt="ApexPad logo" width="160" />

# ApexPad

### Your phone. Your F1 wheel.

Turn an Android phone into a racing controller for your PC — tilt or touch steering,
analog throttle and brake, and real F1-style buttons.

<br/>

[![Download ApexPad](https://img.shields.io/badge/⬇_Download-ApexPad.apk-a3e635?style=for-the-badge&logo=android&logoColor=black)](https://github.com/xorudra/apexpad/releases/latest)
[![Latest release](https://img.shields.io/github/v/release/xorudra/apexpad?style=for-the-badge&color=111111&label=version)](https://github.com/xorudra/apexpad/releases/latest)
[![Platform](https://img.shields.io/badge/Android-9%2B-3ddc84?style=for-the-badge&logo=android&logoColor=white)](#requirements)

<br/>

<img src="connect.png" alt="ApexPad connect screen" width="760" />

</div>

---

## 🏎️ What is ApexPad?

ApexPad is a phone controller built for F1-style racing on PC. No keyboard wrist
pain, no extra hardware — your phone becomes the steering wheel.

- 🎮 **Bluetooth gamepad** — phone pairs directly with the PC, nothing to install on the PC
- 📶 **Wi-Fi / Wired modes** — the PC receiver file is built into the app; send it to your PC from inside ApexPad
- 🕹️ **Tilt + touch steering** — steer by tilting the phone, touching, or both
- 🦶 **Analog pedals** — slide LT for brake/reverse, RT for throttle
- 🔴 **Real F1 buttons** — DRS, ERS, GEAR+, GEAR−, PIT, RADIO, MFD, LOOK and more
- 💡 **Hold-to-learn** — hold any button and ApexPad shows what it does
- 🔄 **Inbuilt updates** — the app checks GitHub and updates itself
- ⚡ **Fast input** — instant send on touch, up to 1000 updates/second

<div align="center">
<img src="steering.png" alt="ApexPad steering screen" width="760" />
</div>

---

## ⬇️ Download

**[Download the latest ApexPad.apk](https://github.com/xorudra/apexpad/releases/latest)**

1. Download `ApexPad.apk` on your Android phone
2. Open it and allow install when Android asks
3. Open ApexPad and pick how to connect

---

## 🔌 Connect modes

| Mode | How it works | PC setup |
|---|---|---|
| **Bluetooth** | Phone registers as a Bluetooth gamepad and pairs directly with the PC | None — pair once, auto-connects after |
| **Wi-Fi** | Phone and PC on the same Wi-Fi; PC receiver presents a virtual Xbox controller | Receiver file is inside the app — send/download it from the Wi-Fi screen, then run `START.bat` on the PC |
| **Wired** | USB cable + USB tethering, same receiver as Wi-Fi | Same as Wi-Fi |

> **Tip:** Bluetooth is the simplest start. Wi-Fi/Wired give an exact Xbox-style
> controller that games auto-detect.

<details>
<summary><b>Bluetooth pairing steps</b></summary>

<br/>

1. Open ApexPad → tap **BLUETOOTH** → allow Bluetooth permissions
2. On the PC: Windows Settings → Bluetooth → Add device → **ApexPad**
3. Pick your PC in ApexPad — the steering screen opens after connection
4. Next time, ApexPad remembers your PC and reconnects automatically

For Steam games, turn **Steam Input ON** so the game sees ApexPad as an Xbox-style
controller and buttons auto-fetch. Extra F1 buttons may need a one-time assignment
inside the game.

</details>

<details>
<summary><b>Wi-Fi / Wired steps</b></summary>

<br/>

1. Open ApexPad → tap **WI-FI** or **WIRED**
2. Tap **Send PC file** (Bluetooth share) or **Download PC file**
3. On the PC, unzip and run `START.bat`
4. Back in ApexPad, tap **Scan PC** and pick your PC

Wired mode also needs USB tethering turned on in the phone settings.

</details>

---

## 🎛️ Controls

| Control | Working |
|---|---|
| Tilt / left stick | Steering |
| **LT · BRAKE / REV** | Analog brake and reverse (slide) |
| **RT · THROTTLE** | Analog throttle (slide) |
| **GEAR+ / GEAR−** | Gear up / gear down |
| **DRS** | Opens the rear wing for more speed |
| **ERS** | Extra electric power boost |
| **PIT** | Pit stop / box call |
| **RADIO** | Talk to race engineer |
| **MFD** | Race settings menu |
| **LOOK** | Look back / around |
| **N / P** | Neutral (View) / Pit limiter (Menu) |
| **K1 / OIL** | Left bumper / Right bumper |
| **DIFF / MODE / BIAS** | Colour rotary dials |
| **☰ menu** | TOUCH · TILT · BOTH · INVERT steering modes |

Hold any button for half a second to see its working on screen.

---

## ⚡ Latency, honestly

Zero latency is not physically possible on any controller — even wired ones have
some. ApexPad is built to stay as close to zero as the hardware allows:

| Mode | Typical latency |
|---|---|
| Wired | ~2–5 ms best case |
| Wi-Fi | ~3–8 ms best case, 8–20 ms normal |
| Bluetooth | ~8–15 ms best case, 15–30 ms normal |

Touch input is sent instantly, steering has no smoothing delay, and the tilt
sensor runs in fastest mode.

---

## 🔄 Updates

ApexPad updates itself — no need to hunt for new files.

- The app checks for a new version when it opens
- Or tap **UPDATE** on the starting screen any time
- New versions download from [GitHub Releases](https://github.com/xorudra/apexpad/releases)
  and install over the old one, keeping your settings

The PC receiver file for Wi-Fi/Wired is inside the app, so it updates together
with ApexPad — just send the new file to your PC after an update.

---

## 📱 Requirements

- Android 9 (API 28) or newer
- A Windows PC with Bluetooth (for Bluetooth mode)
- Same Wi-Fi network or USB cable (for Wi-Fi/Wired modes)

<details>
<summary><b>Troubleshooting</b></summary>

<br/>

- **PC not found on Wi-Fi/Wired** — make sure `START.bat` is running on the PC
  and both devices are on the same Wi-Fi (or USB tethering is on for Wired).
- **Bluetooth pairing fails** — remove ApexPad from Windows Bluetooth devices,
  then pair again from Windows Settings.
- **Buttons not auto-detected in game** — enable Steam Input for Steam games,
  or assign the extra F1 buttons once inside the game's control settings.
- **Steering feels reversed** — open the ☰ menu and toggle **INVERT**.

</details>

---

<div align="center">

**ApexPad** — connect, drive. 🏁

</div>
