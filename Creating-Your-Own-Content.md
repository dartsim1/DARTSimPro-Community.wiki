# Creating Your Own Content

DART Sim Pro isn't limited to the content it ships with. You can build your own **rhythms**, **12-lead sets**, **scenarios**, **medications** and **media library** — so the simulator matches the way *you* teach, and the cases your learners actually need.

> 💾 **Back up anything you create.** Custom content is removed if the app is reinstalled. See [[Backup and Restore]].

---

## Custom rhythms

Beyond the 37 stock [[ECG Rhythms]], you can create your own:

- **Build a rhythm from beats** — assemble a rhythm from individual beat shapes, controlling the sequence and timing.
- **Draw or import a waveform** — supply your own beat-shape image to reproduce a morphology the stock library doesn't cover.
- **Set the rate reference** so the rhythm scales correctly as heart rate changes.
- **Organise rhythms into groups** so your custom set stays tidy and easy to find.

This is how you create teaching-specific patterns — a local protocol's example tracing, an unusual morphology, or a rhythm from a real (de-identified) case.

---

## 12-lead sets

You can build and edit **12-lead** views to accompany a rhythm, so learners can practise interpreting the full 12-lead rather than a single strip — and you can transmit it during a case as you would in the field.

---

## Custom scenarios

Build your own cases from scratch, or save a modified version of a stock one.

A scenario is a sequence of **steps**. Each step holds a complete patient state:

| Per step you set | |
|---|---|
| **Rhythm** | Stock or your own |
| **Heart rate** | |
| **Blood pressure** | Systolic / diastolic |
| **SpO₂** | |
| **Capnography** | Pattern, EtCO₂ value, respiratory rate |
| **Temperature** | °F or °C |
| **Duration** | How long the step holds before advancing automatically — or leave it open so you advance manually |
| **Media** | An image, audio clip or video to present at that moment |

Chain the steps together and you have a case that deteriorates, responds to treatment, or arrests on cue.

**Tips for building good scenarios**

- Start from a **stock case** that's close to what you want and save your own version — faster than starting empty.
- Use **open-ended steps** (no duration) at decision points, so the case waits for the learner to act.
- Attach an **X-ray or lab result** at the moment the team would realistically receive it.
- Keep steps short around a deterioration so the change is visible on the monitor.

---

## Custom medications

Add drugs beyond the 38 stock medications, each with its own administration routes and dose units — IV/IO, infusion pump, oral, endotracheal or gastric tube. Useful for local formulary differences or drugs specific to your curriculum.

Everything given during a case, stock or custom, appears in the **medication log** for the debrief.

---

## Custom media

Import your own **images, audio and video** into the media library and organise them into groups:

- **Images** — X-rays, 12-lead printouts, lab sheets, scene photos
- **Audio** — lung sounds, heart sounds, scene audio
- **Video** — case footage, procedural clips

Once imported, media can be attached to any scenario step and presented at the right moment.

> 🔒 **Use de-identified material only.** Never import content containing real patient identifiers.

---

## Patient details

Cases can carry **patient information** and a hospital/unit context, so a scenario presents as a named patient in a setting rather than an anonymous monitor.

---

## Moving your content between devices

Everything on this page travels in a backup file:

1. Build your content on one device.
2. **Settings → Backup & Restore → Save Backup**.
3. **Restore** it on any other device running DART Sim Pro.

Restores are **additive** — they add to a device without overwriting what's already there, so you can safely combine a department's content set. See [[Backup and Restore]].

---

## Sharing with the community

Built something other instructors would find useful, or hit a limitation while building? [Tell us](https://github.com/dartsim1/DARTSimPro-Community/issues/new/choose) — content and editor improvements are driven largely by what instructors ask for. See [[Requesting a Feature]].

---
➡️ Also see: [[Backup and Restore]] · [[ECG Rhythms]] · [[Scenarios]] · [[Monitor Defibrillator]]
