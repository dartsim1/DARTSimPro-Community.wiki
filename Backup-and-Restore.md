# Backup and Restore

*Added in **version 26.09.04** — see [[Release Notes]].*

If you've built your own rhythms, scenarios, medications or media, **back them up**. A backup is a single file you can store somewhere safe and restore onto any device running DART Sim Pro.

This is the supported way to:

- **Protect your work** against a lost, replaced or wiped device
- **Move your content to a new device**
- **Share a content set** with colleagues or across a training department

> ⚠️ **Reinstalling the app removes your custom content.** Stock rhythms and scenarios come back automatically, but anything *you* created does not. Take a backup before reinstalling, changing devices, or any major device maintenance.

---

## What's included

A backup captures the content **you created** — not the stock library (which the app restores by itself):

| Included | Notes |
|---|---|
| **Custom rhythms** | Including the waveform/beat-shape images they depend on, so a restored rhythm draws correctly |
| **Custom scenarios** | Your saved cases and their steps |
| **Custom medications** | Drugs you added, with their routes and dose units |
| **Medication groups** | Your medication tabs and which built-in medications each one shows. Restoring adds to your existing groups rather than replacing them |
| **Custom media** | Images, audio and video you imported (X-rays, lab sheets, lung sounds, case videos) |

Your **license is not part of a backup** — activation is handled separately. See [[Activation and Licensing]].

---

## Creating a backup

1. Open **Settings**.
2. Find the **Backup & Restore** section.
3. Choose:
   - **Save Backup** — write the backup file to a location you pick (recommended: cloud storage or a location that syncs off the device)
   - **Share Backup** — send it straight to another app, email, or a colleague

Store the file somewhere that isn't the device itself — a backup sitting only on the tablet you lose isn't a backup.

---

## Restoring a backup

1. Open **Settings** → **Backup & Restore**.
2. Choose **Restore**.
3. Select your backup file.
4. The app reports what was restored when it finishes.

### Restores are additive — nothing is overwritten

Restoring **adds** the content from the backup alongside what's already on the device. It never replaces or deletes your existing rhythms, scenarios, medications or media.

That means restoring the same backup twice results in duplicate entries rather than lost work. It's deliberately the safe direction: you can always delete a duplicate, but you can't recover something that was overwritten.

---

## Prompts you may see

DART Sim Pro will occasionally nudge you, so a backup doesn't get forgotten:

- **On a device with no custom content** — for example right after a reinstall or on a new device — the app offers to **restore from a backup**. Dismiss it if you're starting fresh; it reappears if you're ever in that situation again.
- **When you have custom content that hasn't been backed up recently** — a reminder to take a backup. It won't nag: it appears only occasionally and only when a backup is genuinely overdue.

Both prompts appear once the app has started and your license has been checked, so they won't interrupt activation.

---

## Good practice

- **Back up after a session where you built something.** New scenario or rhythm → new backup.
- **Back up before reinstalling or switching devices.** This is the moment content is lost.
- **Keep the file off the device** — cloud storage, a shared drive, or email it to yourself.
- **For a department**, keep one "master" backup of your agreed content set and restore it onto each new device, so everyone teaches from the same material.

---

## Troubleshooting

| Problem | What to do |
|---|---|
| **Can't pick a file** | Make sure the backup file is somewhere the file picker can reach — a local folder or a synced cloud folder that's actually downloaded to the device |
| **Restored a rhythm but it looks wrong** | Backups made in **26.09.04 or later** include each custom rhythm's waveform images. Re-take the backup with a current version if it was made with an older build |
| **Duplicates after restoring** | Expected — restores are additive. Delete the copies you don't want |
| **Something else** | See [[Troubleshooting]] or [[Reporting a Bug]] |

---
➡️ Also see: [[Creating Your Own Content]] · [[Activation and Licensing]] · [[Troubleshooting]]
