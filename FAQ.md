# Frequently Asked Questions

> 📝 *This FAQ is a living document. If your question isn't answered here, [open an issue](https://github.com/dartsim1/DARTSimPro-Community/issues/new/choose) and we'll add it.*

---

## General

**What is DART Sim Pro?**
An advanced ECG rhythm and monitor/defibrillator simulator for medical training, supporting CPR, ACLS, PALS, and NRP. It's designed for paramedics, EMTs, nurses, doctors and the educators who train them.

**Which platforms does it run on?**
iPhone/iPad, Android, Windows and Mac. See [[Installation]] for store links and minimum OS versions.

**Do I need a manikin or proprietary hardware?**
No. DART Sim Pro runs standalone on a tablet or computer. Optional **SimCPR** Bluetooth hardware adds live CPR compression feedback — see [[CPR Hardware and Bluetooth]].

**Which languages does it support?**
English and Spanish. The app follows your device's language: Spanish when the system is set to Spanish, otherwise English. There is nothing to set in the app.

**Can I make the monitor look like the device we use?**
Yes — choose one of 18 device looks (Classic, plus 17 styled after well-known defibrillators and patient monitors) in **Settings → Device look**. They work on tablets, computers and phones; on a phone a device look opens in landscape. See [[Monitor Defibrillator|Monitor-Defibrillator#device-looks]].

**Can I drive it from a keyboard?**
Yes. A physical keyboard — built into a computer, or a Bluetooth or USB keyboard paired to an iPad, Android tablet or phone — drives the same shortcuts on every platform and in every device look: run and step scenarios, adjust vitals, charge, shock, sync and pace. See the chart on [[Interface Overview|Interface-Overview#keyboard-shortcuts]] or in the app's Help.

**Can I run it on a phone?**
Yes — phones use a compact portrait layout. For teaching a class, a tablet or computer is strongly recommended.

**Is this repository the app itself?**
No. This is the **community feedback** space — documentation, bug reports and feature requests. The app and its license come from [ecg-simulator.com](https://ecg-simulator.com).

---

## Content

**How many rhythms are included?**
**37** stock ECG rhythms, from normal sinus through AV blocks, VT/VF, Torsades, asystole and toxidrome patterns. You can also build your own. See [[ECG Rhythms]].

**How many scenarios are included?**
Around **200**, across ACLS (including 2025 cases and MegaCode practice), PALS (practice and testing sets) and NRP. See [[Scenarios]].

**Does it do capnography?**
Yes — **19 selectable EtCO₂ patterns** including esophageal intubation, obstruction, curare cleft, rebreathing and three asthma severities. See [[Capnography]].

**Can EtCO₂ be shown in kPa?**
Yes — choose **mmHg or kPa** in Settings. The display, entry popups, scenario editor and alarm limits all follow it. See [[Capnography]].

**Can I create my own rhythms and scenarios?**
Yes — rhythms, 12-lead sets, scenarios, medications and media. See [[Creating Your Own Content]].

**Are X-rays, labs and sounds included?**
Yes. The media library includes X-rays, lab sheets, lung sounds and case videos, and you can import your own.

---

## Licensing & Activation

**How do I activate my license?**
Enter your license key when prompted. Activation needs an internet connection **once**. See [[Activation and Licensing]].

**Does it work offline?**
Yes. After activation the app runs offline, with a grace period of roughly **30 days** from the last successful online check. Reconnect occasionally so the check can complete.

**Can I buy inside the app?**
On iPhone/iPad you can take an **annual subscription** through the App Store. On Android, Windows and Mac, use a license key from [ecg-simulator.com](https://ecg-simulator.com).

**My key was rejected but it looks correct.**
Keys copied from email can carry invisible characters. Since **26.09.04** these are stripped automatically — update to the latest version and try again.

**Can I move my license to a new device?**
Yes — contact support via [ecg-simulator.com](https://ecg-simulator.com). Note your **custom content** moves separately, via [[Backup and Restore]].

**I have a licensing or billing question — where do I go?**
Licensing and billing are handled outside this community repo. Visit [ecg-simulator.com](https://ecg-simulator.com) or contact support. See [[Support and Contact]].

---

## Remote Control

**How do I connect the Remote Control app?**
Over **Wi‑Fi**: put both devices on the same network, open both apps, and on iPhone/iPad **allow the Local Network prompt**. Over **Bluetooth** (DART Sim Pro 26.12 or later): turn Bluetooth on on both devices and allow the Bluetooth permission — no shared network needed. See [[Remote Control App]] and the [Remote Control Connectivity Guide (PDF)](https://raw.githubusercontent.com/wiki/dartsim1/DARTSimPro-Community/remote-control-connectivity.pdf).

**Remote can't find the main app — why?**
On iPhone/iPad, the most common cause is the Remote app's **Local Network** permission being declined or missed. Otherwise the venue's Wi-Fi is likely blocking device-to-device traffic — connect **over Bluetooth** instead, or use a **Mobile Hotspot**.

**Which platforms does the Remote app run on?**
iPhone/iPad and Android. It's free.

**Does remote control need internet?**
No — only a shared local network, or Bluetooth. A hotspot with no internet works fine.

**Can the Remote connect without Wi‑Fi?**
Yes — over **Bluetooth**, with DART Sim Pro 26.12 or later. Turn Bluetooth on on both devices and pick the simulator marked **Bluetooth** in the Remote's list. See [[Remote Control App|Remote-Control-App#connecting-over-bluetooth]].

---

## Backup & Content Safety

**Will I lose my custom content if I reinstall?**
Yes. Stock content returns automatically; content **you created** does not. Take a backup first — see [[Backup and Restore]].

**Does restoring overwrite what's already on the device?**
No. Restores are **additive** — they add alongside existing content and never overwrite it.

**Does a backup include my license?**
No. Licensing is handled separately.

---

## Troubleshooting

**The app is behaving unexpectedly — what should I do?**
Update to the latest version first (several stability fixes shipped in **26.09.04**), then see [[Troubleshooting]]. If that doesn't help, [[Reporting a Bug]].

**How do I report a bug or request a feature?**
Use the issue templates — see [[Reporting a Bug]] and [[Requesting a Feature]].

---
➡️ Also see: [[Troubleshooting]] · [[Support and Contact]] · [[Release Notes]]
