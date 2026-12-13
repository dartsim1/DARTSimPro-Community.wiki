# Remote Control App

The free **DART Sim Pro Remote** app lets an instructor control a running DART Sim Pro (PRO) session from a phone or a second device over Wi‑Fi or Bluetooth — start/stop scenarios, change rhythms and vitals, give medications, and monitor CPR feedback, all without touching the main device.

**Get the Remote app:**
- **iOS / iPadOS:** [App Store](https://apps.apple.com/us/app/dart-sim-pro-remote/id6754192410)
- **Android:** [Google Play](https://play.google.com/store/apps/details?id=com.egc_simulator.dartsimpro.remote)

---

## How the connection works

PRO and Remote find and talk to each other **over your local network** — no cloud, no accounts. When both are on the same network:

1. Open **DART Sim Pro** on the main device.
2. Open **DART Sim Pro Remote** on the phone/second device.
3. Remote automatically **discovers** PRO (it listens for PRO's beacons).
4. Select your PRO device in the list and **connect**.

Both apps only need to be on the **same local network** — internet is not required for them to communicate.

### Connecting over Bluetooth

No shared network? The Remote can also connect **over Bluetooth**, so venue Wi‑Fi doesn't matter.

1. Turn **Bluetooth on** on both devices and open **DART Sim Pro** on the main device.
2. Open **DART Sim Pro Remote**. Simulators in Bluetooth range appear in the list marked **Bluetooth**, next to any found over Wi‑Fi.
3. Select it and **connect**. Everything works the same as over Wi‑Fi.

- Allow the **Bluetooth** permission when asked (Android calls it **Nearby devices**), on the Remote and on the DART Sim Pro device.
- Bluetooth needs DART Sim Pro **26.12 or later**; older versions still connect over Wi‑Fi.
- Stay within normal Bluetooth range — the same room is ideal.
- On Windows and Mac, the connection stays up while DART Sim Pro is minimized or behind other windows.

### ⚠️ Allow the permission prompt on first connection

On first use, the operating system may ask permission to use the local network. **If it's dismissed or denied, remote control won't work** — these prompts are required by the OS and can't be skipped. Which prompt you see depends on the device's role:

**On the device running the Remote app (the one you control *from*):**

| Platform | What you'll see | What to do |
|---|---|---|
| **iPhone / iPad** | *"DART Sim Pro Remote would like to find and connect to devices on your local network"* | Tap **Allow** — **required** to discover PRO |
| **Android** | *(No prompt — access is granted automatically)* | Nothing to do |

**On the device running DART Sim Pro (the one being controlled):**

| Platform | What you'll see | What to do |
|---|---|---|
| **Windows** | **Windows Defender Firewall** — *"Allow DART Sim Pro to communicate on these networks"* (appears at startup) | Tick **Private networks** and click **Allow access** |
| **Mac** | *Only if you've turned the macOS firewall on:* *"Do you want the application 'DART Sim Pro' to accept incoming network connections?"* (appears when the Remote app first connects) | Click **Allow** |
| **iPhone / iPad / Android** | *(No prompt needed — DART Sim Pro accepts the incoming connection without one)* | Nothing to do |

> The macOS firewall is **off by default**, so most Mac users see no prompt at all. The prompt only appears if the firewall has been switched on.

**If you declined, ignored, or never saw the prompt (for any reason), turn it on manually:**
- **Remote app on iPhone / iPad:** open **Settings**, go to **Privacy & Security**, find **Local Network**, and switch **DART Sim Pro Remote** on. *(Menu names vary slightly by iOS version — look for the **Local Network** list under Privacy. The app only appears here after it has tried to connect at least once.)*
- **DART Sim Pro on Windows:** re-open the app and choose **Allow access** on the firewall prompt. If it doesn't reappear, open **Windows Defender Firewall**, go to the **"Allow an app through firewall"** screen, and make sure **DART Sim Pro** is allowed on **Private** networks.
- **DART Sim Pro on Mac:** open **System Settings → Network → Firewall → Options** *(on older macOS: System Preferences → Security & Privacy → Firewall → Firewall Options)* and make sure **DART Sim Pro** is set to **Allow incoming connections**. Simplest of all: if you don't need the firewall, turning it **off** removes the prompt entirely.

Then restart both apps and try connecting again.

### Network ports

Remote connection uses two ports. On managed networks, both must be permitted on the subnet where the devices run:

| Port | Protocol | Direction | Purpose |
|---|---|---|---|
| **8765** | UDP | Broadcast (PC → all devices on the subnet) | **Discovery** — PRO advertises its presence |
| **8766** | TCP | Mobile → PC (inbound to the device running PRO) | **Connection** — commands, live updates, heartbeat |

For discovery and connection to work, all devices must be on the **same subnet**, and the network must allow **device-to-device (client-to-client) traffic**.

---

## Connecting on restricted or corporate networks — use a Mobile Hotspot

On corporate, hospital, school, or public Wi-Fi, remote control often fails even when the ports above are open. The two most common blockers are network **policy**, not port rules:

- **Wireless client isolation** — the access point blocks device-to-device traffic (including the discovery broadcast), so Remote never sees PRO.
- **Cross-subnet / VLAN separation** — Wi-Fi devices and the PRO machine end up on different subnets, so the discovery broadcast never reaches the phone.

Neither can be fixed from within the app — they're set by the site's IT policy.

**The reliable fix: put both devices on a Mobile Hotspot.** A hotspot creates a small, clean, isolated network that you control, bypassing corporate policy with **zero IT involvement**. DART Sim Pro is designed to advertise itself over a hotspot network, so devices joined to the hotspot can discover and connect to PRO just like on a regular LAN.

### Which devices can host a hotspot?

| Platform | Can host a hotspot? | Where |
|---|---|---|
| **Windows** (desktop/laptop) | ✅ Yes | Settings → Network & internet → **Mobile hotspot** |
| **Android** tablet/phone | ✅ Yes | Settings → Network → Hotspot & tethering → **Wi‑Fi hotspot** |
| **iPad / iPhone** (with cellular) | ✅ Yes | Settings → **Personal Hotspot** |
| **macOS** (desktop/laptop) | ✅ Yes | System Settings → General → Sharing → **Internet Sharing** |
| **iPad (Wi‑Fi‑only)** | ❌ No | No cellular radio → no Personal Hotspot. Join a hotspot hosted by another device instead. |

> 💡 The device hosting the hotspot does **not** have to be the one running PRO. Any supported device (or a dedicated travel router) can host — the PRO device and the phone running Remote both **join** it.

### Steps

1. **Turn on a hotspot** on any hosting device from the table above.
2. **Join the PRO device** to that hotspot's Wi‑Fi.
3. **Join the Remote phone** to the same hotspot.
4. Open **DART Sim Pro**, then open **Remote** — it should discover and connect normally.

> 🧳 **No infrastructure at all?** A dedicated **travel router** with nothing plugged into its WAN port makes a robust "offline LAN" — just connect both devices to it.

---

## Troubleshooting the connection

> ✅ **Controlling from an iPhone/iPad? Check this first.** If the **Remote app is on iOS**, the most common reason it can't find PRO is that its **Local Network permission** was declined or missed on first launch. Confirm it's **on** (Settings → Privacy & Security → Local Network → *DART Sim Pro Remote*, [details above](#️-allow-the-permission-prompt-on-first-connection)), then reopen the Remote app. *(Android Remote needs no permission; the PRO/host device doesn't need one either — except allowing the Windows firewall prompt.)*
>
> A **Mobile Hotspot** is the **fallback** — reach for it once permissions are confirmed but the network itself blocks device-to-device traffic (corporate/hospital/public Wi‑Fi).

Work through these in order:

| # | Symptom | Likely cause | Fix |
|---|---|---|---|
| 1 | **"No apps found — waiting for beacons"** *(Remote app on iPhone/iPad)* | ⭐ **Most common on iOS:** the Remote app's **Local Network** permission was declined or missed | **Turn it on manually** (Settings → Privacy & Security → Local Network → *DART Sim Pro Remote*), then reopen the app → [steps above](#️-allow-the-permission-prompt-on-first-connection) |
| 2 | **"No apps found — waiting for beacons"** *(permission already on, or Android Remote)* | The network blocks the discovery broadcast (UDP 8765) — **client isolation**, or the devices are on **different subnets/VLANs** | Put both devices on a **Mobile Hotspot** (above) |
| 3 | **Remote finds PRO but won't connect** | The connection port (TCP 8766) is blocked, or a firewall on the PRO device blocks inbound traffic | Allow the app / port 8766 through the firewall; if the network blocks it, use a **Mobile Hotspot** |
| 4 | **Worked before, now nothing** | Devices drifted onto different networks (e.g. one rejoined corporate Wi‑Fi) | Confirm **both** devices are on the same hotspot/network |

### A note on licensing

Remote control is only available when PRO holds a **valid license**. License validation needs internet **once**; after that, PRO can run offline for a limited period. A hotspot that shares the host's internet connection conveniently gives the joined devices internet too, so the license can validate normally. See [[Activation and Licensing]].

---

## Reference

- [Remote Control Connectivity Guide (PDF)](https://raw.githubusercontent.com/wiki/dartsim1/DARTSimPro-Community/remote-control-connectivity.pdf)

---
➡️ Also see: [[CPR Hardware and Bluetooth]] · [[Troubleshooting]] · [[Activation and Licensing]]
