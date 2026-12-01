# Changelog

## 0.6.0 — Monas Granum HD
- Renamed from "Unofficial SuperParasites HD" to **Monas Granum HD** (displayed name only). Plug-in code `SPHD`, manufacturer code `Ptdt`, AU type `aumf`, parameter ids and saved-state format are unchanged, so saved projects still find the plug-in. Delete the old "Unofficial SuperParasites HD" files by hand (the easy installer removes the old `.component`).
- New panel in the Anamnesis "gold sections" look (916 x 656, no zoom menu). The same 20 controls in the same order with the same ranges; the sound is unchanged. Buffer Length sits in the Recording buffer frame, Engine Rate in its own frame under Quality; the note about the selected mode moved into its own frame, with the same words.
- New `check/` program (MonasGranumHDCheck) and golden files written from the unchanged 0.5.0 processor; the build runs it on every push, plus a check that the AU identity is unchanged.

## 0.5.0
- Waveform display with a Position marker.

## 0.4.0
- Pitch Snap.

## 0.3.0
- Limiter switch.

## 0.2.0
- Output Level (+9.03 dB default) and a soft limiter.
