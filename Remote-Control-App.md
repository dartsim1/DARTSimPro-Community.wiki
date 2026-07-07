# Remote Control App

The free **DART Sim Pro Remote** app lets an instructor control a running DART Sim Pro (PRO) session from a phone or a second device over the local network — start/stop scenarios, change rhythms and vitals, give medications, and monitor CPR feedback, all without touching the main device.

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

### ⚠️ Allow the permission prompt on first connection

The first time you use remote control, your device asks permission to use the local network. **You must approve it — if it's dismissed or denied, remote control will not work.** These prompts are required by the operating system and can't be skipped.

| Platform | What you'll see | What to do |
|---|---|---|
| **iPhone / iPad** | *"DART Sim Pro would like to find and connect to devices on your local network"* | Tap **Allow** |
| **Mac** | A **Local Network** access prompt | Click **Allow** |
| **Windows** | **Windows Defender Firewall** — *"Allow DART Sim Pro to communicate on these networks"* | Tick **Private networks** and click **Allow access** |
| **Android** | *(No prompt — access is granted automatically)* | Nothing to do |

**If you declined, ignored, or never saw the prompt (for any reason), turn the permission on manually:**
- **iPhone / iPad:** open **Settings**, go to **Privacy & Security**, find **Local Network**, and switch **DART Sim Pro** on. *(The exact menu names vary slightly by iOS version — look for the **Local Network** list under Privacy.)*
- **Mac:** open **System Settings**, go to **Privacy & Security**, find **Local Network**, and enable **DART Sim Pro**. *(Wording differs a little across macOS versions — look for **Local Network** under Privacy.)*
- **Windows:** re-open the app and choose **Allow access** on the firewall prompt. If it doesn't reappear, open **Windows Defender Firewall**, go to the **"Allow an app through firewall"** screen, and make sure **DART Sim Pro** is allowed on **Private** networks.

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

> ✅ **Check this first.** By far the most common reason remote control doesn't work is that the **local-network / firewall permission was never granted** — it's easy to miss or accidentally decline the prompt on first launch. Before anything else, confirm the permission is **on** for both apps ([how to set it manually](#️-allow-the-permission-prompt-on-first-connection)), then restart both apps and try again.
>
> A **Mobile Hotspot** is the **last-resort fallback** — reach for it only after the permission is confirmed, when the network itself blocks device-to-device traffic (corporate/hospital/public Wi‑Fi).

Work through these in order:

| # | Symptom | Likely cause | Fix |
|---|---|---|---|
| 1 | **"No apps found — waiting for beacons"** | ⭐ **Most common:** the local‑network permission (iPhone/iPad/Mac) or firewall permission (Windows) wasn't granted, so PRO's beacon is blocked on the device itself | **Turn the permission on manually** and restart both apps → [steps above](#️-allow-the-permission-prompt-on-first-connection) |
| 2 | **"No apps found — waiting for beacons"** *(permission already on)* | The network blocks the discovery broadcast (UDP 8765) — **client isolation**, or the devices are on **different subnets/VLANs** | **Last resort:** put both devices on a **Mobile Hotspot** (above) |
| 3 | **Remote finds PRO but won't connect** | The connection port (TCP 8766) is blocked, or a firewall on the PRO device blocks inbound traffic | Allow the app / port 8766 through the firewall; if the network blocks it, use a **Mobile Hotspot** |
| 4 | **Worked before, now nothing** | Devices drifted onto different networks (e.g. one rejoined corporate Wi‑Fi) | Confirm **both** devices are on the same hotspot/network |

### A note on licensing

Remote control is only available when PRO holds a **valid license**. License validation needs internet **once**; after that, PRO can run offline for a limited period. A hotspot that shares the host's internet connection conveniently gives the joined devices internet too, so the license can validate normally. See [[Activation and Licensing]].

---

## Reference

- [Remote Control Connectivity Guide (PDF)](https://github.com/user-attachments/files/29238169/remote-control-connectivity.pdf)

---
➡️ Also see: [[CPR Hardware and Bluetooth]] · [[Troubleshooting]] · [[Activation and Licensing]]
