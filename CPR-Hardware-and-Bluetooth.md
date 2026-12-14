# CPR Hardware and Bluetooth

DART Sim Pro can connect to **SimCPR** training hardware over Bluetooth Low Energy (BLE) to give **live CPR feedback** — real compressions from the learner driving the waveform on screen, with a metronome to guide rate.

No hardware? CPR still works as a simulated waveform, so you can teach without any extra equipment.

---

## Supported hardware

| Device | What it does |
|---|---|
| **SimCPR WristBand** | Worn on the wrist; senses compressions from the rescuer's hand movement |
| **SimCPR ChestPad** | Placed on the manikin's chest; senses compressions directly |

Both connect wirelessly over **Bluetooth Low Energy** — no cables, no dongles, no proprietary base station.

---

## Pairing a device

1. **Turn the device on** and make sure it's charged.
2. **Enable Bluetooth** on the device running DART Sim Pro.
3. In DART Sim Pro, open the **CPR / Bluetooth device** list and start a scan.
4. Your **WristBand** or **ChestPad** appears in the list — select it to connect.
5. Once connected, compressions drive the CPR waveform live.

> The app scans for a short period and connects quickly. A device that stops responding is dropped from the list automatically, so a stale entry won't linger.

---

## Permissions

Bluetooth needs permission on mobile platforms — allow it when prompted:

| Platform | What you'll see |
|---|---|
| **Android** | Bluetooth (shown as **Nearby devices** on Android 12 and later) and **Location** permission prompts on first scan — both are required for BLE scanning |
| **iPhone / iPad** | A **Bluetooth** permission prompt — tap **Allow** |
| **Windows / Mac** | Use the system Bluetooth settings; no in-app prompt |

If you declined a prompt earlier, re-enable it in your device's Settings (**Privacy** → **Bluetooth**, and on Android also **Location**), then restart the app.

> ℹ️ If you also connect the [[Remote Control App]] **over Bluetooth**, it uses this same Bluetooth permission. Over Wi‑Fi the Remote needs the **Local Network** permission instead. Connecting CPR hardware and connecting the Remote are otherwise independent.

---

## CPR panel and settings

- **CCF score** — the CPR panels show the chest-compression fraction (**CCF score, %**) in large type, so it can be read from across the room.
- **CPR no compression timeout** — in **Settings → CPR no compression timeout in seconds**: how long the CPR hardware may see no compressions before the CPR session ends and the display returns to the underlying pulse. The default is **5 seconds**, and it can be set as low as **2 seconds**. It applies to all supported CPR hardware.

> ⚠️ At very slow compression rates, a 2‑second window can be shorter than the gap between compressions, so the display drops back to the pulse between them. Keep the 5‑second default unless you need it shorter.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| **Device doesn't appear in the scan** | Bluetooth off, device asleep or out of battery, or permission denied | Turn Bluetooth on, wake/charge the device, confirm the permission, then rescan |
| **Appears but won't connect** | Device still bound to another session, or it drifted out of range | Move closer, power-cycle the device, and try again |
| **Connects then drops out** | Battery low or range too long | Recharge and stay within a few metres of the device |
| **No permission prompt ever appeared** | Permission was previously declined | Enable it manually in system Settings, then restart the app |

Still stuck? See [[Troubleshooting]] or [[Reporting a Bug]].

---

## CPR without hardware

If you don't have a WristBand or ChestPad, DART Sim Pro generates the CPR waveform itself. You still get the metronome and the on-screen compression trace — you simply don't get feedback from a real rescuer's compressions.

---
➡️ Also see: [[Monitor Defibrillator]] · [[Remote Control App]] · [[Troubleshooting]]
