<div align="center">

<img src="logo.png" alt="ApexPad logo" width="110"/>

# ApexPad

Turn your Android phone into an F1 steering wheel.

Clean connect screen. Real F1 buttons.
Tilt + touch steering.

<a href="https://github.com/xorudra/apexpad/releases/latest"><img src="https://img.shields.io/github/v/release/xorudra/apexpad?style=flat-square&color=a3e635&labelColor=09090b&label=version" alt="Latest version"/></a>
<img src="https://img.shields.io/badge/Android-9%2B-09090b?style=flat-square&labelColor=27272a" alt="Android 9+"/>

<a href="https://github.com/xorudra/apexpad/releases/latest/download/ApexPad.apk"><img src="https://img.shields.io/badge/Download-ApexPad.apk-a3e635?style=for-the-badge&labelColor=09090b" alt="Download ApexPad.apk"/></a>

[Install](#-install) · [Controls](#-controls) · [FAQ](#-faq)

</div>

---

## 🔌 Connect

Gamepad opens only after connection.
ApexPad remembers your PC and reconnects.

| Mode | Setup |
|:--|:--|
| 🔵 **Bluetooth** | Pair once in Windows. Nothing installed on PC. |
| 📶 **Wi-Fi** | Send PC file from inside the app. |
| 🔌 **Wired** | USB cable + USB tethering + PC file. Lowest latency. |

---

## 📸 Screenshots

<div align="center">

<img src="connect.png" alt="Connect screen" width="100%"/>

**Connect** — Bluetooth · Wi-Fi · Wired · Update

<img src="steering.png" alt="F1 steering screen" width="100%"/>

**Drive** — F1 wheel · sticks · pedals · dials

</div>

---

## ✨ Features

- 🔵 **Bluetooth direct** — pairs like a real gamepad, nothing on the PC
- 🧭 **Tilt + touch** — tilt the phone, use the stick, or both
- ⚡ **Fast input** — instant send on touch, no steering smoothing
- 🎛️ **Real F1 buttons** — <kbd>DRS</kbd> <kbd>ERS</kbd> <kbd>GEAR+</kbd> <kbd>GEAR−</kbd> <kbd>PIT</kbd> <kbd>RADIO</kbd>
- 🦶 **Analog pedals** — LT brake / reverse, RT throttle
- 🔄 **Inbuilt updates** — checks GitHub on open, updates itself

<details open>
<summary><b>💡 Hold-to-learn</b></summary>
Hold any button on the steering screen and ApexPad shows its working. First-connect popup included, with <b>Don’t show me again</b>.
</details>

<details>
<summary><b>📶 Wi-Fi / Wired PC file</b></summary>
The PC receiver file is <b>inside the app</b>. Tap <b>WI-FI</b> or <b>WIRED</b> → <b>Send PC file</b> / <b>Download PC file</b> → run <code>START.bat</code> on PC → <b>Scan PC</b>.
</details>

<details>
<summary><b>🎮 Steam Input</b></summary>
Bluetooth mode is a generic gamepad. For Steam games, enable <b>Steam Input</b> for Xbox-style auto-mapping. Extra F1 buttons may need one-time assignment in game settings.
</details>

---

## 🚀 Install

> **1 minute. Bluetooth needs nothing on the PC.**

| Step | Do this |
|:--|:--|
| **1** | Download [`ApexPad.apk`](https://github.com/xorudra/apexpad/releases/latest/download/ApexPad.apk) |
| **2** | Install on Android phone |
| **3** | Open ApexPad → tap **BLUETOOTH** |
| **4** | Windows Bluetooth → **Add device → ApexPad** |
| **5** | Steering screen opens. **Drive.** 🏁 |

---

## 🔌 How it works

```mermaid
flowchart TD
    A["📱 ApexPad app"] -->|Bluetooth HID| B["🖥️ Windows PC"]
    A -->|Wi-Fi / Wired| C["📦 PC receiver"]
    C --> D["🎮 Virtual Xbox controller"]
    B --> E["🏎️ F1 / your game"]
    D --> E
```

---

## 🎮 Controls

| Control | Working |
|---|---|
| 🧭 **Tilt / Left stick** | Steering |
| 🕹️ **Right stick** | Camera / look |
| 🟥 **LT · BRAKE / REV** | Analog brake / reverse |
| 🟩 **RT · THROTTLE** | Analog throttle |
| 🔼 **GEAR+** / 🔽 **GEAR−** | Gear up / down |
| 🪽 **DRS** | Open rear wing |
| ⚡ **ERS** | Electric power boost |
| 🛠️ **PIT** | Pit stop / box call |
| 📻 **RADIO** | Race engineer |
| 🖥️ **MFD** | Race settings menu |
| 👀 **LOOK** | Look back / around |
| 🎚️ **DIFF / MODE / BIAS** | Setup dials |
| ☰ **Menu** | TOUCH · TILT · BOTH · INVERT |

> 💡 **Hold any button** to see its working inside the app.

---

## ⚡ Latency

Zero latency is not physically possible on any controller. ApexPad sends input instantly on touch, with no steering smoothing.

| Connection | Latency |
|---|---|
| 🔌 Wired | ~2–5 ms best · ~5–10 ms typical |
| 📶 Wi-Fi | ~3–8 ms best · ~8–20 ms typical |
| 🔵 Bluetooth | ~8–15 ms best · ~15–30 ms typical |

*Depends on phone, PC hardware, distance and interference.*

---

## 🔄 Inbuilt updates

- ✅ Auto-checks when the app opens
- ✅ **UPDATE** button on the connect screen
- ✅ Downloads new `ApexPad.apk` from GitHub Releases
- ✅ PC file inside the app updates with it

---

## ❓ FAQ

<details>
<summary><b>Install anything on the PC?</b></summary>
Not for Bluetooth. Wi-Fi and wired use a receiver file built inside the app — send it to the PC from the phone.
</details>

<details>
<summary><b>Which games work?</b></summary>
Any PC game that accepts a gamepad, designed around F1 controls. On Steam, enable Steam Input for auto-mapping.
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

## 🗺️ Roadmap

- [x] Bluetooth HID gamepad, direct to PC
- [x] F1 wheel UI, dials, analog pedals
- [x] Tilt + touch, hold-to-learn
- [x] Wi-Fi / wired, PC file inside app
- [x] Inbuilt updates
- [ ] More layouts
- [ ] Per-game profiles
- [ ] iOS version

---

## 🤝 Contributing

Open an [issue](https://github.com/xorudra/apexpad/issues) with phone model, connection mode and what happened.

## 📄 License

No license file yet — all rights reserved by the author until one is added.

---

<div align="center">

<img src="logo.png" alt="ApexPad logo" width="48"/>

[⬇️ Download latest release](https://github.com/xorudra/apexpad/releases/latest)

</div>
