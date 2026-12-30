<div align="center">

# Hi, I'm Devang 👋

**I protect private AI, and I run what I build.**<br>
B.Tech CSE (IoT) @ VIT Vellore, graduating 2027 · open to internships and full-time roles

My main project is [**VaultOS**](https://github.com/DevangChaturvedi-git/vaultos), a Linux-based operating system that runs a private LLM and makes it hard to steal.
Before that: my own cloud of ~70 services, and an AI control plane that will not act without permission.

**[Portfolio →](https://devang-chaturvedi.vercel.app)** &nbsp;·&nbsp; **[Resume (PDF) →](https://devang-chaturvedi.vercel.app/Devang_Chaturvedi_Resume.pdf)**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-devang--chaturvedi-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/devang-chaturvedi-664399361)
[![Email](https://img.shields.io/badge/Email-devangchaturvedi09@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:devangchaturvedi09@gmail.com)

</div>

---

## 🔐 VaultOS: an operating system for a private LLM

A company's model is one file, and whoever copies it owns it. VaultOS gives the key only to a signed, unmodified system with the right PIN, then runs the model in a sandbox with no network, keys or files.

| Tested on 0.2.0, in a VM | Result |
|---|---|
| 16 attack scenarios | 12 blocked, 3 detected. The last one, copying a VM with its software TPM, needs a hardware TPM |
| Break-out attempts by a hacked model, apps and gateway | 254 of 254 blocked |
| The same attacks with the protections switched off | 9 of 9 succeed, so the tests can really fail |
| Speed, fully offline | about 40 tokens/s (Qwen3.5-2B, 4-bit) |

`Go` `C++` `Qt 6` `Buildroot` `TPM 2.0` `dm-verity` `Landlock` `seccomp` `llama.cpp` &nbsp; **[Code, evidence and limits →](https://github.com/DevangChaturvedi-git/vaultos)**

## 🤖 AI and security

| Project | What it is | Stack |
|---|---|---|
| [**Peanut**](https://github.com/DevangChaturvedi-git/Peanut) | Self-hosted AI control plane: deterministic capability & model routing, policy engine, approval gate and verification in front of 17 MCP integrations | Python · MCP · Docker · OpenAI-compatible API |
| [**device-hardening**](https://github.com/DevangChaturvedi-git/device-hardening) | Locking down an Android phone (no root, bank/UPI apps intact) and a Mac: de-Google, debloat with rollback (+0.9 GB free RAM), privacy pass, own DNS/VPN | ADB · Bash · Python · macOS |

## ☁️ Infrastructure & platforms

| Project | What it is | Stack |
|---|---|---|
| [**JellsTrip**](https://github.com/DevangChaturvedi-git/JellsTrip) | My self-hosted cloud: Proxmox, ~70 containers, Tailscale zero-trust access, Caddy + SSO, private DNS, a full security hardening (firewalls with auto-rollback, identity-based access, intrusion alerts, encrypted backups, pinned images) | Proxmox · Docker · Tailscale · Caddy · AdGuard · Unbound · Linux |
| [**jellstrip-apps**](https://github.com/DevangChaturvedi-git/jellstrip-apps) | An Apple-style ecosystem on my own server: device hub, Android + macOS apps (notifications, calls, clipboard, AirPods handoff), my macOS shell **a@**, and **Drop** — AirDrop for anyone | Python · Kotlin/Java · Swift/SwiftUI · Docker |
| [**adi-yt**](https://github.com/DevangChaturvedi-git/adi-yt) | YouTube + YouTube Music in one app for web, Android and Android TV on my own server: synced history, music mode with radio and lyrics, playlist import, Play on TV, live TV launcher | JavaScript · Kotlin/Compose · Java · Python |
| [**CivicEdge**](https://github.com/DevangChaturvedi-git/CivicEdge) | Local-first smart-city edge node: MQTT over TLS, default-deny data egress, signed tamper-evident ledger, 111 emulated devices, WAN fault injection — with an IEEE-format paper | Python · MQTT · Docker |

Also on JellsTrip: **adi@search**, [**Octorr**](https://github.com/DevangChaturvedi-git/octorr) (music streaming backend) and my [**cleanyourtv**](https://github.com/DevangChaturvedi-git/cleanyourtv) TV launcher fork — details in the [JellsTrip README](https://github.com/DevangChaturvedi-git/JellsTrip#the-apps-i-built).

## 🔌 Embedded & hardware

| Project | What it is | Stack |
|---|---|---|
| [**MotorGuard**](https://github.com/DevangChaturvedi-git/motorguard) | Load-agnostic protection & control engine: PI + feedforward, sensor-fusion fault engine, supervisor state machine with fault state persisted to flash | STM32F103C8 · C · CMSIS |
| [**AURA**](https://github.com/DevangChaturvedi-git/AURA) | Hardened always-on distributed audio appliance with fault-isolated dual-node design | Arduino UNO R4 · ESP8266 · MQTT · CamillaDSP |
| [**PHANTOM**](https://github.com/DevangChaturvedi-git/PHANTOM) | Wearable glasses-mounted IR sensing and countermeasure platform (patent filing in progress) | ATmega328P · LM358 · ULN2003A · PCF8574 |
| [**SmartGlove**](https://github.com/DevangChaturvedi-git/SmartGlove) | IoT glove for touchless laptop control over BLE HID | ESP32 · MPU6050 · BLE |

## 🧰 Toolbox

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat-square&logo=proxmox&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat-square&logo=caddy&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white)

## 📜 Intellectual property (filing in progress, 2026)

- Provisional patent — dual-channel passive peak-hold pulse stretcher with ratio-based ambient-referenced IR detection
- Provisional patent — three-phase macro-cycle ISR emission state machine with skewed PRNG jitter
- Design registration — wearable glasses-mounted autonomous IR detection and directional countermeasure system

## 💼 Experience

**Embedded Systems Intern — Aenexz Tech Pvt. Ltd.** (Aug – Sep 2026) · built MotorGuard, an STM32 motor-protection controller in 7.2 KB of flash

---

<div align="center"><sub>VIT Vellore — 23BCT0151</sub></div>
