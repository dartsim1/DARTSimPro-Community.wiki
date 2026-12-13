# Release Notes

What's new in DART Sim Pro, newest first. Numbered links (e.g. `#29`) point to the community issue for that item.

---

## Releases

### Version 26.12.13 — released 2026‑12‑13
**Download:** [Windows](https://apps.microsoft.com/detail/9pjnl3kqpgpl?hl=en-US&gl=TR) · [iOS](https://apps.apple.com/tn/app/dart-sim-pro/id6749266877) · [Android](https://play.google.com/store/apps/details?id=com.ecgsimulator.dartsimpro&pcampaignid=web_share) · [macOS](https://apps.apple.com/app/dart-sim-pro/id6749266877)

On Android this release is version 26.12.14: the same features, plus a fix that keeps the app available on tablets and Chromebooks without a camera.

**Features:**
- **Eighteen device looks.** Choose how the monitor looks in Settings → Device look: Classic DART Sim Pro, or one of 17 looks styled after well-known defibrillators and patient monitors:
  - LIFEPAK 35-style, LIFEPAK 20-style and LIFEPAK 15-style;
  - ZOLL X Series-style, ZOLL R Series-style, ZOLL Zenix-style and ZOLL Propaq MD-style;
  - Philips MRx-style, Philips Efficia DFM100-style, Philips MX800-style and Philips MP70-style;
  - Schiller Touch 7-style, corpuls3-style, MEDUCORE Standard²-style, BeneHeart D30-style, cardiolife EMS-1052-style and GE CARESCAPE B40-style.

  The new look opens the next time the app starts. Each look has its own energy steps, pacer ranges and controls, and a charge that is not used disarms itself after 60 seconds. On the patient-monitor looks, defibrillation and pacing are opened from the instructor menu. On phones the looks open in landscape, while Classic stays in portrait.
- **A shock shows on the ECG trace**, and pacer spikes show, in every look.
- **Spanish**, including all device looks. DART Sim Pro follows your device's language: Spanish when the system is set to Spanish, otherwise English. There is nothing to set in the app. The terms match the DART Sim iPad app (FC, PNI, RCP, DEA, CARGAR, DESCARGA).
- **Control DART Sim Pro over Bluetooth** ([#41](https://github.com/dartsim1/DARTSimPro-Community/issues/41)). The DART Sim Pro Remote connects over Bluetooth as well as Wi-Fi, so no shared network is needed. On Windows, the connection stays up while DART Sim Pro is minimized.
- **Medications:** a Groups key and folder-style tabs.

**Bug fixes:**
- The pulse stays flat during VF and asystole, whatever heart rate is set.
- The energy shown is the selected energy as soon as the defibrillator is charged.
- The Charge button stops blinking when the charger returns to Ready.
- Rhythms 32 and 33 are abbreviated LQT and SQT, as on the iPad.
- Windows: keyboard shortcuts no longer fire while you type in a text box.
- Android: the status bar uses the app's colours.
- Fixed a crash when a media audio clip finished playing.

**Remote Control mobile app** (iOS 26.12.12, Android 26.12.13)**:**
- Connect to DART Sim Pro over Bluetooth as well as Wi-Fi. This needs the matching DART Sim Pro version; older versions still connect over Wi-Fi.
- The pacer controls follow the look chosen on DART Sim Pro.

*The product names used to describe the device looks are trademarks of their respective owners, including Stryker, ZOLL Medical Corporation, Koninklijke Philips N.V., SCHILLER AG, GS Elektromedizinische Geräte G. Stemple GmbH, Shenzhen Mindray Bio-Medical Electronics Co., Ltd., Nihon Kohden Corporation, GE HealthCare, Welch Allyn, Inc. and WEINMANN Emergency Medical Technology GmbH + Co. KG. DART Sim Pro is not affiliated with, sponsored or endorsed by them. The device looks are simulations for training only.*

---

### Version 26.10.10 — released 2026‑10‑10
**Download:** [Windows](https://apps.microsoft.com/detail/9pjnl3kqpgpl?hl=en-US&gl=TR) · [iOS](https://apps.apple.com/tn/app/dart-sim-pro/id6749266877) · [Android](https://play.google.com/store/apps/details?id=com.ecgsimulator.dartsimpro&pcampaignid=web_share) · [macOS](https://apps.apple.com/app/dart-sim-pro/id6749266877)

**Features:**
- **Medication groups.** You can now organise medications into your own tabs — an ACLS tab, a PALS tab, one per profession, whatever suits how you teach. Create and name groups in Settings → Medication Groups → Manage, and tick which of the built-in medications each one should show. The same medication can appear in as many groups as you like, so Epinephrine can sit in ACLS and PALS at once.

  The Meds dialog now opens on a **Stock** tab listing every built-in medication, followed by a tab for each group you create. Add your own medications from a group's tab — they belong to that group, and are shown with a highlight so you can tell them apart from the built-in ones. The Stock tab is read-only: there is nothing on it that can change or delete a medication, which keeps it safe to use during a running scenario.

  Medications you had already added are moved into a group called "My Medications" the first time you open this version, so nothing is lost. Groups are included in backups, and restoring a backup adds to your existing groups rather than replacing them.
- **Keyboard shortcuts on iPad, Android tablets and Mac.** A physical keyboard (Bluetooth or USB) now drives the same shortcuts as on Windows — start and step through scenarios, adjust vitals, charge and shock. Help shows the full shortcut chart on every platform, with a note where a plug-in keyboard is needed.
- **EtCO2 in mmHg or kPa.** Choose the unit in Settings. The display, the entry popups, the scenario task editor and the alarm limits all follow it; your stored values are unchanged when you switch.
- **Draw your own ECG.** A new section in Settings links to the online Rhythm Creator and its tutorial.
- **Zoom uploaded photos** with pinch, drag and the mouse wheel.
- **Media buttons toggle** on and off and follow the current scenario task, and scenario media no longer starts playing by itself. Audio plays without opening a player window, on every platform.
- The **CCF score** in the CPR panels is twice as large and easier to read from a distance.
- The CPR no-compression timeout can now be set as low as 2 seconds. At very low compression rates a 2‑second window can be shorter than the gap between compressions, in which case the display returns to the underlying pulse between them — 5 seconds remains the default
- The CPR no-compression timeout now applies to **both** SimCPR and PadCPR hardware. Previously it governed SimCPR only and PadCPR always used 5 seconds, so if you have changed this setting it will now take effect for PadCPR as well. The setting is in Settings, now labelled "CPR no compression timeout in seconds"
- The Mac app now requires **macOS 14 Sonoma** or later.

**Bug fixes:**
- **Android: "License Verification Failed" after a system update.** On some Android devices a system update could make the app ask for license verification again. The app now identifies the device in a way that stays the same across system and app updates, and affected devices recover automatically the first time this version starts.
- Keyboard shortcuts stopped working after a popup opened from inside another popup (for example Settings → Pacer Parameters) until the app was restarted.
- Holding a key down no longer repeats the shortcut over and over.
- A shock is now only counted when the defibrillator is charged.
- The CPR heart button now follows the actual CPR state.
- Shock Standby Rhythms are kept when the app restarts or is reset, and changing them can no longer close the app.
- The heart-rate value no longer goes blank.
- The +/− buttons can switch on a vital that is off, and an off temperature starts at its default value.
- On phones, the Backup & Restore buttons wrap so Restore can always be reached.
- The scenario group tabs, the rhythm tiles in the Rhythm Manager and the medication buttons are no longer cut off at the bottom, and every scenario group tab is visible without scrolling.

**Remote Control mobile app:** [Android](https://play.google.com/store/apps/details?id=com.egc_simulator.dartsimpro.remote&hl=en_US) · [iOS](https://apps.apple.com/us/app/dart-sim-pro-remote/id6754192410)
- **Give a medication** from the Remote.
- **Manage Shock Standby Rhythms** from the Remote.
- The Remote now checks which features the connected app supports and only offers those, so mixing app versions is safe.

---

### Version 26.09.04 — released 2026‑09‑04
**Download:** [Windows](https://apps.microsoft.com/detail/9pjnl3kqpgpl?hl=en-US&gl=TR) · [iOS](https://apps.apple.com/tn/app/dart-sim-pro/id6749266877) · [Android](https://play.google.com/store/apps/details?id=com.ecgsimulator.dartsimpro&pcampaignid=web_share) · [macOS](https://apps.apple.com/app/dart-sim-pro/id6749266877)

**Features:**
- [#39](https://github.com/dartsim1/DARTSimPro-Community/issues/39) — Backup & restore for user-created content (rhythms, scenarios, media, meds): export a backup file from Settings and restore it on any device; restores are additive and never overwrite existing content
- License validation now recovers automatically from an expired or stale token instead of showing an error, and license activation tolerates invisible characters pasted along with the key

**Bug fixes:**
- [#40](https://github.com/dartsim1/DARTSimPro-Community/issues/40) — Application crashes when navigating self-created scenarios with shortcut keys
- Entering blank or non-numeric text in the vital-sign, scenario-task and rhythm-editor popups no longer crashes the app
- SpO2 and blood-pressure waveforms no longer jump after a scenario task change; fixed a crash when starting NIBP
- Fixed several crashes reported through automatic crash reporting (audio/media player controls, scenario runner, screen capture on iOS and Windows)
- iPad always stays in landscape, and the on-screen keyboard is dismissed after typing

**Remote Control mobile app:** [Android](https://play.google.com/store/apps/details?id=com.egc_simulator.dartsimpro.remote&hl=en_US) · [iOS](https://apps.apple.com/us/app/dart-sim-pro-remote/id6754192410)
- Dark theme, matching the main app
- Action buttons now show an icon with their label
- Fixed the keypad when selecting a rhythm by number
- More reliable discovery of the main app on the local network

---

### Version 26.07.07 — released 2026‑07‑07
**Download:** [Windows](https://apps.microsoft.com/detail/9pjnl3kqpgpl?hl=en-US&gl=TR) · [iOS](https://apps.apple.com/tn/app/dart-sim-pro/id6749266877) · [Android](https://play.google.com/store/apps/details?id=com.ecgsimulator.dartsimpro&pcampaignid=web_share) · [macOS](https://apps.apple.com/app/dart-sim-pro/id6749266877)

**Features:**
- [#38](https://github.com/dartsim1/DARTSimPro-Community/issues/38) — Add Mobile Hotspot support with documentation for remote connections
- [#34](https://github.com/dartsim1/DARTSimPro-Community/issues/34) — Add a popup to display license key ID
- [#33](https://github.com/dartsim1/DARTSimPro-Community/issues/33) — Add macOS support
- [#32](https://github.com/dartsim1/DARTSimPro-Community/issues/32) — Add license key and app version on license error popups

**Bug fixes:**
- [#37](https://github.com/dartsim1/DARTSimPro-Community/issues/37) — Dart Sim Pro Remote Connection Issues with Yoga Laptop
- [#36](https://github.com/dartsim1/DARTSimPro-Community/issues/36) — Windows tablet crashes when scenario 15 is running and meds atropine is selected
- [#35](https://github.com/dartsim1/DARTSimPro-Community/issues/35) — License validation fails when WiFi/Ethernet is connected but has no internet access

**Remote Control mobile app:** [Android](https://play.google.com/store/apps/details?id=com.egc_simulator.dartsimpro.remote&hl=en_US) · [iOS](https://apps.apple.com/us/app/dart-sim-pro-remote/id6754192410)

---

### [Version 26.04.18](https://github.com/dartsim1/DARTSimPro-Community/issues/31) — released 2026‑04‑20
**Download:** [Windows](https://apps.microsoft.com/detail/9pjnl3kqpgpl?hl=en-US&gl=TR) · [iOS](https://apps.apple.com/tn/app/dart-sim-pro/id6749266877) · [Android](https://play.google.com/store/apps/details?id=com.ecgsimulator.dartsimpro&pcampaignid=web_share)

**Features:**
- [#29](https://github.com/dartsim1/DARTSimPro-Community/issues/29) — Rename/Create Scenario Groups
- [#28](https://github.com/dartsim1/DARTSimPro-Community/issues/28) — Remote app: Notifications for vital signs from the main app
- [#27](https://github.com/dartsim1/DARTSimPro-Community/issues/27) — Pacer function on remote to include all parameters
- [#23](https://github.com/dartsim1/DARTSimPro-Community/issues/23) — 30 days grace period when internet is not available after registration

**Bug fixes:**
- [#30](https://github.com/dartsim1/DARTSimPro-Community/issues/30) — Remote Media Toggling is not working on iOS (Windows is OK)
- [#25](https://github.com/dartsim1/DARTSimPro-Community/issues/25) — Auto-advance between consecutive timed tasks fails to restart the countdown timer on the second task
- [#24](https://github.com/dartsim1/DARTSimPro-Community/issues/24) — iOS: Meds units are not visible

**Remote Control mobile app:** [Android](https://play.google.com/store/apps/details?id=com.egc_simulator.dartsimpro.remote&hl=en_US) · [iOS](https://apps.apple.com/us/app/dart-sim-pro-remote/id6754192410)

---

### [Version 1.0.45](https://github.com/dartsim1/DARTSimPro-Community/issues/22) — released 2026‑03‑19
**Download:** [Windows](https://apps.microsoft.com/detail/9pjnl3kqpgpl?hl=en-US&gl=TR) · [iOS](https://apps.apple.com/tn/app/dart-sim-pro/id6749266877) · [Android](https://play.google.com/store/apps/details?id=com.ecgsimulator.dartsimpro&pcampaignid=web_share)

**Bug fixes:**
- [#19](https://github.com/dartsim1/DARTSimPro-Community/issues/19) — Filter out any white spaces in the entered key
- [#17](https://github.com/dartsim1/DARTSimPro-Community/issues/17) — 12 LEAD Transmit button is not working on Windows

**Features:**
- [#21](https://github.com/dartsim1/DARTSimPro-Community/issues/21) — Remote app: Time delays for vital sliders
- [#20](https://github.com/dartsim1/DARTSimPro-Community/issues/20) — Add In-App yearly subscription on iOS
- [#18](https://github.com/dartsim1/DARTSimPro-Community/issues/18) — Add In-App purchase or subscription (lifetime or annual) on iOS
- [#15](https://github.com/dartsim1/DARTSimPro-Community/issues/15) — Integrate air dartsim scenario to JSON converter tool to pro app
- [#6](https://github.com/dartsim1/DARTSimPro-Community/issues/6) — Please use Landscape mode on iPad for now

**Remote Control mobile app:** [Android](https://play.google.com/store/apps/details?id=com.egc_simulator.dartsimpro.remote&hl=en_US) · [iOS](https://apps.apple.com/us/app/dart-sim-pro-remote/id6754192410)

---

### [Version 1.0.35](https://github.com/dartsim1/DARTSimPro-Community/issues/16) — released 2025‑12‑10
**Download:** [Windows](https://apps.microsoft.com/detail/9pjnl3kqpgpl?hl=en-US&gl=TR) · [iOS](https://apps.apple.com/tn/app/dart-sim-pro/id6749266877) · [Android](https://play.google.com/store/apps/details?id=com.ecgsimulator.dartsimpro&pcampaignid=web_share)

**Bug fixes:**
- [#10](https://github.com/dartsim1/DARTSimPro-Community/issues/10) — Tablets: Only 1 scenario task can be added (Add button does not appear)

**Features:**
- [#11](https://github.com/dartsim1/DARTSimPro-Community/issues/11) — Add Android release
- [#12](https://github.com/dartsim1/DARTSimPro-Community/issues/12) — Add SimCPR ChestPad BLE device support
- [#13](https://github.com/dartsim1/DARTSimPro-Community/issues/13) — Add Remote Control mobile app (android and iOS)
- [#14](https://github.com/dartsim1/DARTSimPro-Community/issues/14) — License entry, keep the last entered value and cache it in case of failure to avoid extra typing or copy/paste

**Remote Control mobile app:** [Android](https://play.google.com/store/apps/details?id=com.egc_simulator.dartsimpro.remote&hl=en_US) · [iOS](https://apps.apple.com/us/app/dart-sim-pro-remote/id6754192410)

---

### [Version 1.0.24](https://github.com/dartsim1/DARTSimPro-Community/issues/9) — released 2025‑10‑30
**Download:** [Windows](https://apps.microsoft.com/detail/9pjnl3kqpgpl?hl=en-US&gl=TR) · [iOS](https://apps.apple.com/tn/app/dart-sim-pro/id6749266877)

**Bug fixes:**
- [#2](https://github.com/dartsim1/DARTSimPro-Community/issues/2) — Please reinstall the Windows app if you are updating from version 1.0.10 to version 1.0.19
- [#3](https://github.com/dartsim1/DARTSimPro-Community/issues/3) — Correct the Rhythms
- [#4](https://github.com/dartsim1/DARTSimPro-Community/issues/4) — You cannot change a rhythm while a scenario is running
- [#5](https://github.com/dartsim1/DARTSimPro-Community/issues/5) — New Custom Rhythms
- [#8](https://github.com/dartsim1/DARTSimPro-Community/issues/8) — SYNC Function after a shock needs to turn off

**New features:**
- [#7](https://github.com/dartsim1/DARTSimPro-Community/issues/7) — Define 2 segments for desktop full screen: low and high

---

### [Version 1.0.19](https://github.com/dartsim1/DARTSimPro-Community/issues/1) — released 2025‑09‑03
First release available on **Windows** and **iOS (iPad & iPhone)**.

**Download:** [Windows](https://apps.microsoft.com/detail/9PJNL3KQPGPL) · [iOS](https://apps.apple.com/us/app/dart-sim-pro/id6749266877)

**What's new:**
- Optimized performance — smoother, faster simulations
- Enhanced UI for easier navigation
- Bug fixes for improved stability
- Cross‑platform support (Windows and iOS)

---

> 📝 **For future releases:** add a new `### Version X — released YYYY‑MM‑DD` block at the **top** of the Releases list, in the same format (download links, Features, Bug fixes, Remote Control links). List each fixed/added item as a `#nnn` link followed by its issue title. No separate announcement issue is needed — this page is the record. *(Older entries link their heading to the announcement issue from when we used to post those; new entries don't need it.)*

---

➡️ Also see: [[Home]] · [[Installation]] · [[FAQ]]
