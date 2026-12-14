# Monitor / Defibrillator

DART Sim Pro turns your device into a realistic **cardiac monitor and defibrillator** — the screen the learner reads, and the controls the instructor drives.

---

## Device looks

You can choose how the monitor looks in **Settings → Device look**: **Classic DART Sim Pro**, or one of 17 looks styled after well-known defibrillators and patient monitors (LIFEPAK-, ZOLL-, Philips-, Schiller-, corpuls-, MEDUCORE-, BeneHeart-, cardiolife- and GE CARESCAPE-style). The looks work on tablets, computers and phones; on a phone a device look opens in landscape, while Classic stays in portrait.

- The new look opens the **next time the app starts**.
- Each look has its own energy steps, pacer ranges and controls, and an unused charge disarms itself after 60 seconds.
- On the patient-monitor looks, defibrillation and pacing are opened from the instructor menu.
- The rest of this page describes the Classic look; the clinical behaviour is the same in every look.

*The product names used to describe the device looks are trademarks of their respective owners. DART Sim Pro is not affiliated with, sponsored or endorsed by them. The device looks are simulations for training only. The full notice is in the app's Settings and Help, and in the [[Release Notes]].*

---

## The monitor display

The monitor shows the live patient state:

| Channel | Notes |
|---|---|
| **ECG rhythm strip** | Any of the 37 [[ECG Rhythms]] |
| **Heart rate** | Derived from the running rhythm |
| **SpO₂** | With pulse waveform. During VF and asystole the pulse stays flat automatically, whatever heart rate is set |
| **Blood pressure** | Continuous trace plus **NIBP** measurement on demand |
| **Capnography (EtCO₂)** | Waveform, numeric value and respiratory rate — see [[Capnography]] |
| **Temperature** | In °F or °C |
| **12-lead** | Full 12-lead view, which can be transmitted during a case |

### Alarms

Alarm limits can be set per channel, and the monitor sounds when a value moves out of range — heart rate, SpO₂, blood pressure and EtCO₂ each have their own alarm. Alarms are part of what makes a deteriorating scenario feel real, and learners have to recognise and respond to them.

---

## Defibrillation

The defibrillator supports the full teaching sequence:

- **Energy selection** — from **1 to 360 J** in the Classic look, covering adult and paediatric practice (each device look uses its own energy steps)
- **Charge** — with the charging tone learners expect
- **Shock** — delivered to the patient, with the rhythm responding accordingly. The shock shows on the ECG trace, in every look.
- **Synchronised cardioversion** — sync mode with the marker tone on the R wave
- **AED-style prompts** — "analysing heart rhythm", "shock advised" / "no shock advised", "press shock button" voice prompts for BLS-level teaching

A **shock-standby rhythm** can be set, so the instructor decides in advance what the patient converts to when a shock lands — the basis of realistic post-shock teaching.

---

## Pacing

Transcutaneous pacing is fully modelled:

- Set the **pacer rate** and **output**
- **Pacer spikes** show on the ECG trace, in every look
- Watch for **electrical and mechanical capture**
- Practise pacing an unstable bradycardia through to a perfusing rhythm

Pacing parameters can also be driven from the [[Remote Control App]].

---

## CPR

CPR can be run either as a simulated waveform or driven by real **[[CPR training hardware|CPR Hardware and Bluetooth]]**, giving live compression feedback with a metronome.

---

## Medications

A library of **38 medications** is available with realistic administration routes and dose units:

- **IV / IO** — mg, g, mcg, units, mL
- **Infusion pump** — mg/min, mcg/min, mcg/kg/min, mL/hr, L/min
- **Oral** — mg, mg/kg
- **Endotracheal** and **gastric tube**

Everything administered is captured in a **medication log** for the debrief.

<details>
<summary><b>Full medication list (38)</b></summary>

Adenosine · Albuterol · Amiodarone · Antibiotics · Antipyretics · Aspirin · Atropine · Calcium Chloride · Charcoal · Dexamethasone · Diltiazem · Diphenhydramine · Dopamine · Epinephrine · Fibrinolytics · Flumazenil · Glucose D10 · Glucose D25 · Glucose D50 · Heparin · Hydrocortisone · Lactated Ringer's Solution · Lidocaine · Magnesium Sulfate · Methylprednisolone · Metoprolol · Milrinone · Morphine · Naloxone · Nitroglycerin · Norepinephrine · Procainamide · Racemic Epinephrine · Saline · Sodium Bicarbonate · Standard Sedation · Vasopressin · Versed

</details>

### Medication groups

The Meds window is organised into **folder-style tabs**:

- **Stock** — every built-in medication. It's **read-only**: nothing on it can change or delete a medication, so it's safe to use during a running scenario.
- **Your groups** — one tab per group you create: an ACLS tab, a PALS tab, one per profession, whatever suits how you teach.

Create, rename and remove groups with the **Groups** key on the Meds window (in every device look), or in **Settings → Medication Groups → Manage**. For each group, tick which built-in medications it should show — the same medication can sit in as many groups as you like, so Epinephrine can be in ACLS and PALS at once.

You can also add **your own medications** from a group's tab; they belong to that group and are highlighted so you can tell them apart from the built-in ones — see [[Creating Your Own Content]]. Groups are included in [[backups|Backup and Restore]].

---

## Patient information

Each case can carry **patient details** (and a hospital/unit context), so learners see who they're treating rather than an anonymous waveform.

---
➡️ Also see: [[ECG Rhythms]] · [[Capnography]] · [[Scenarios]] · [[Remote Control App]]
