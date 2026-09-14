# Scenarios

Scenarios are guided, timed training cases. Each one steps the patient through a sequence of states — changing the rhythm, vital signs and capnography as it goes, and optionally showing an X-ray, lab result, video or sound at the right moment.

DART Sim Pro ships with **around 200 ready-to-run scenarios** across ACLS, PALS and NRP, and you can build your own — see [[Creating Your Own Content]].

---

## The stock scenario library

| Group | Scenarios | What it covers |
|---|---|---|
| **ACLS** | 83 | The main adult library — bradycardia, stable/unstable SVT and V-Tach, VF, PEA, asystole, airway, post-shock care, ICU, LVAD and OB cases, across pre-hospital, ED and in-hospital settings |
| **ACLS 2025 Cases** | 58 | Case set aligned to the newer guidance |
| **ACLS 2025 MegaCode Practice** | 13 | Full MegaCode run-throughs for exam practice |
| **ACLS 2020** | 12 | Retained cases from the previous guideline set |
| **PALS** | 30 | Paediatric — airway, shock (distributive, cardiogenic, obstructive), asystole, PEA, brady, SVT and V-Tach, split into **Practice** and **Testing** sets |
| **NRP** | 10 | Neonatal — fetal distress with abruptio, prolapsed cord, meconium aspiration, prematurity at 25 weeks, chorioamnionitis |

> 💡 PALS is deliberately split into **Practice** and **Testing** variants of the same cases, so an instructor can teach with one and assess with the other.

---

## What a scenario step contains

Each step of a scenario captures a complete patient state, held for a set duration:

- **Rhythm** — any of the [[ECG Rhythms]]
- **Heart rate**
- **Blood pressure** — systolic and diastolic
- **SpO₂**
- **Capnography** — pattern, EtCO₂ value and respiratory rate ([[Capnography]])
- **Temperature** — in °F or °C
- **Attached media** — an image (X-ray, lab sheet), an audio clip (e.g. lung sounds) or a video

When a step's duration elapses, the scenario advances to the next state automatically. Steps with no duration wait for the instructor to advance them.

---

## Running a scenario

1. Open the scenario list and choose a group (ACLS, PALS, NRP…), then a case.
2. **Start** the scenario — the monitor takes on the first step's rhythm and vitals.
3. Let steps advance on their timers, or **step forward/back manually** to control the pace of teaching.
4. **Stop** the scenario at any point to return to manual control.

You can drive all of this from the [[Remote Control App]], so the instructor can stand with the learners rather than at the device.

> ⚠️ **Navigating with shortcut keys** through your own saved scenarios was fixed in **26.09.04** — see [[Release Notes]].

---

## Medications, labs and imaging

During a scenario you can apply **medications** from a library of 38 drugs with realistic routes and dose units (IV/IO, infusion pump, oral, endotracheal, gastric tube), and every administration is recorded in a **medication log** you can review in the debrief.

The bundled media library includes **X-rays**, **lab results**, **lung sounds** and case **videos**, organised by ACLS/PALS and pre-hospital/in-hospital context.

---

## Building your own

You can save your own scenarios — including custom rhythms and your own images, audio and video — and move them between devices with [[Backup and Restore]]. See [[Creating Your Own Content]].

---
➡️ Also see: [[ECG Rhythms]] · [[Monitor Defibrillator]] · [[Creating Your Own Content]] · [[Remote Control App]]
