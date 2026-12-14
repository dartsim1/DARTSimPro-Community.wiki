# Troubleshooting

Common problems and how to resolve them. If your issue isn't here, see [[Reporting a Bug]].

---

## App won't start, or closes unexpectedly

1. **Update to the latest version.** Several stability fixes shipped in **26.09.04** — including crashes in the scenario runner, the media/audio controls, screen capture, and the vital-sign, scenario-task and rhythm-editor popups. Check [[Release Notes]] and update from your app store.
2. **Restart the device.** Clears a stuck state more often than you'd expect.
3. **Check available storage.** A device with almost no free space can fail to start apps.
4. **Still failing?** [[Reporting a Bug]] — tell us your platform, OS version, app version and what you were doing. Crash reports are collected automatically, and your description lets us match them up.

> ⚠️ **Before reinstalling**, take a backup if you have custom content — reinstalling removes it. See [[Backup and Restore]].

---

## Remote Control won't connect

On corporate, hospital, school, or public Wi-Fi, the Remote app often can't discover or connect to PRO.

**If you're controlling from an iPhone or iPad, check the permission first.** The most common cause is the Remote app's **Local Network** permission being declined or missed on first launch — turn it on in **Settings → Privacy & Security → Local Network → DART Sim Pro Remote**, then reopen the app. Connecting over Bluetooth? Check the **Bluetooth** permission on both devices instead (Android calls it **Nearby devices**).

**If the permission is on** (or you're on Android), the network itself is likely blocking device-to-device traffic — **wireless client isolation** or **cross-subnet/VLAN separation**.

**Fallback:** connect **over Bluetooth** instead (DART Sim Pro 26.12 or later), or put both the PRO device and the Remote phone on a **Mobile Hotspot**, which creates a clean isolated network with no IT involvement.

- *"No apps found — waiting for beacons"* → the Remote app's permission, or a blocked discovery broadcast (UDP 8765).
- *Finds PRO but won't connect* → connection port (TCP 8766) or a firewall is blocking it.
- *DART Sim Pro doesn't appear under Bluetooth* → Bluetooth is off or its permission was declined on either device, the devices are out of range, DART Sim Pro is older than 26.12, or the Windows PC's Bluetooth adapter can't host the connection (use Wi‑Fi on that PC).

See the full guide, port details, per-platform permission steps and hotspot instructions in **[[Remote Control App]]**.

---

## Bluetooth / CPR hardware not detected

1. **Check the device** — powered on and charged.
2. **Check Bluetooth** is on for the device running DART Sim Pro.
3. **Check permissions** — on Android, BLE scanning needs both **Bluetooth** and **Location** permission; on iPhone/iPad it needs **Bluetooth**. If you declined a prompt, re-enable it in system Settings and restart the app.
4. **Move closer** and rescan.

Full details in [[CPR Hardware and Bluetooth]].

> No hardware? CPR still works as a simulated waveform — hardware only adds live compression feedback.

---

## Licensing / activation problems

- **Key rejected** — re-paste it; since **26.09.04** invisible characters copied from emails are stripped automatically.
- **Asking for a license again** — the offline grace period has lapsed; connect to the internet and reopen the app.
- **Connected but validation fails** — the network may have no real internet access (captive portal). Try a phone hotspot.

Full details in [[Activation and Licensing]].

---

## Custom content has disappeared

Reinstalling the app, or moving to a new device, removes content you created. Stock rhythms and scenarios return automatically; your own do not.

If you have a backup, restore it: **Settings → Backup & Restore → Restore**. Restores are additive and won't overwrite anything already there. See [[Backup and Restore]].

If you don't have a backup, the content can't be recovered — take one from now on.

---

## Display and layout issues

- **iPad rotating out of landscape** — fixed in **26.09.04**; the iPad now stays locked in landscape.
- **On-screen keyboard staying up after typing** — also fixed in **26.09.04**.
- **Cramped layout on a phone** — the Classic look uses a compact portrait layout on phones by design, and device looks open in landscape. For running a class, a tablet or computer is strongly recommended. See [[Interface Overview]].
- **Chose a new device look but nothing changed** — the new look opens the **next time the app starts**. Close the app fully and reopen it.

---

## Keyboard shortcuts don't work

1. **Check the keyboard is connected** — paired over Bluetooth, or plugged in by USB. On a tablet or phone, the shortcuts only work with a physical keyboard.
2. **Close any open text box** — shortcuts pause while you're typing, so a vital-sign or scenario popup with the cursor in it will swallow the keys.
3. **Update the app** — since **26.10.10**, shortcuts keep working after a popup opened from inside another popup, and holding a key no longer repeats it. Since **26.12.13**, on Windows they no longer fire while you type in a text box.
4. **Check your keyboard has the keys** — compact "mini" keyboards sometimes drop **Delete** (pacer on/off) or the **arrow keys** (pacer mA).

The full chart is on [[Interface Overview|Interface-Overview#keyboard-shortcuts]] and in the app's Help.

---

## Waveform or vital-sign oddities

- **SpO₂ or blood-pressure waveform jumping after a scenario step change** — fixed in **26.09.04**.
- **A pulse showing during VF or asystole** — fixed in **26.12.13**: the pulse now stays flat during VF and asystole, whatever heart rate is set.
- **The energy shown after charging differs from the energy selected**, or **the Charge button keeps blinking** after the charger returns to Ready — both fixed in **26.12.13**.
- **A restored custom rhythm shows no waveform** — backups taken before **26.09.04** didn't include the rhythm's beat-shape images. Re-take the backup on a current version.

---

## Still stuck?

- **Search [existing issues](https://github.com/dartsim1/DARTSimPro-Community/issues)** — someone may have hit it already.
- **[[Reporting a Bug]]** — include your platform, OS and app version, and steps to reproduce.
- **[[Support and Contact]]** — for licensing, purchasing and account questions.

---
➡️ Also see: [[FAQ]] · [[Support and Contact]] · [[Release Notes]]
