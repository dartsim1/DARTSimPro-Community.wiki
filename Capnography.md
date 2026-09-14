# Capnography

DART Sim Pro includes a full **capnography (EtCO₂)** channel with **19 selectable patterns**, so learners can practise reading the capnogram alongside the ECG — confirming tube placement, spotting obstruction, and recognising deterioration.

Capnography can be driven manually or changed automatically by a [[Scenarios|scenario]] step.

---

## What you can set

For the capnography channel you control:

| Setting | What it does |
|---|---|
| **Waveform pattern** | The shape of the capnogram (see the library below) |
| **EtCO₂ value (mmHg)** | The numeric end-tidal reading shown on the monitor |
| **Respiratory rate** | Breaths per minute driving the waveform |

Setting the pattern to **None** removes the capnography trace entirely — useful for a patient who isn't yet intubated or monitored.

---

## The waveform library

### Baseline
- **Normal** — normal square-shouldered capnogram
- **Flat** — no waveform with the channel still active
- **None** — capnography off

### Ventilation changes
- **Hyperventilation** — low EtCO₂, rapid rate
- **Hypoventilation** — high EtCO₂, slow rate
- **Increasing EtCO₂ level** — rising trend
- **Decreasing EtCO₂ level** — falling trend
- **Apnea / loss of waveform** — sudden loss of trace

### Airway & circuit problems
- **Obstruction** — classic obstructive "shark-fin" pattern
- **Obstruction in breathing circuit or airway**
- **Endotracheal tube in esophagus** — the critical mis-placement pattern
- **Inadequate seal** — leak around the airway device
- **Faulty ventilator exhalation valve**
- **Rebreathing** — baseline fails to return to zero

### Waveform signs & artifacts
- **Curare cleft** — notch indicating returning spontaneous effort
- **Cardiogenic oscillations** — small oscillations on the downstroke

### Bronchospasm / asthma
- **Mild attack**
- **Moderate attack**
- **Severe attack**

---

## Using capnography in training

Capnography pairs naturally with airway and arrest teaching:

- **Confirming tube placement** — contrast **Normal** against **Endotracheal tube in esophagus**.
- **Recognising obstruction** — the shark-fin patterns and the three asthma severities let learners grade a bronchospasm.
- **Detecting ROSC** — a sudden rise in EtCO₂ during an arrest scenario is a classic teaching moment; drive it with **Increasing EtCO₂ level**.
- **Spotting circuit faults** — rebreathing, inadequate seal and exhalation-valve failure cover the equipment side.

Many stock [[Scenarios]] — particularly the ACLS airway cases and PALS respiratory cases — already change the capnogram as they run.

---
➡️ Also see: [[Monitor Defibrillator]] · [[ECG Rhythms]] · [[Scenarios]]
