# FINSTA PREAMP (iRig HD2 Shine) v2.0

Allokationsfreier 10-stufiger **USB-Mic Studio Channel & Preamp** (VST3 & Standalone) von **FINSTA AUDIOWORKS**.

## Signalkette (`Source/PreampDSP.h`)
1. **Input Conditioning:** DC-Blocker, **Smart Mono Sum** (kein −6-dB-Verlust bei einseitigen USB-Mics), Phase Invert & geglätteter Input Gain (−12 bis +36 dB)
2. **24 dB/Okt Butterworth HPF + Dynamischer Plosive-Tamer (`De-Pop`):** trennt Sub-Vocal (20–130 Hz) und dämpft nur echte Pop-Laute bis −12 dB
3. **Adaptiver USB-Noise-Suppressor (`De-Noise`) + Downward-Expander-Gate:** 4 dB Hysterese, 65 ms Hold, weiche 2,5:1-Abwärtsexpansion bis −30 dB
4. **Mic-Type-Kompensation & Tone Sculpt:** *Condenser USB*, *Dynamic USB*, *Bright / Headset*, *Flat / Neutral*; `Body` (140 Hz), `De-Box` (320 Hz), `Presence` (3,2 kHz) + dynamischer Harshness-Tamer (3,4 kHz)
5. **Dual-Stage Vocal Compressor:** schneller FET-Peak-Catcher (4:1, 6 dB Soft Knee) → weicher Opto-RMS-Leveller (8 dB Soft Knee, programmabhängiges Release) mit geglättetem Auto-Makeup
6. **Split-Band Relative De-Esser:** allokationsfrei, ohne Zipper-Noise (6,6 / 7,4 kHz)
7. **2×-Oversampled Analog-Sättigung:** 4 Preamp-Modelle (*Clean Studio*, *Tube Valve*, *Neve Iron*, *API Punch*) + Post-DC-Blocker
8. **Silky Shine (`12 kHz` Air-Shelf) + Ultraschall-Roll-Off (`18,5 kHz`):** mehr Luft ohne USB-ADC-Rauschen
9. **Output Trim & True-Peak-Lookahead-Limiter:** 1,5 ms Lookahead, −0,5 dBTP Ceiling, konstante Latenzmeldung (auch im Bypass)
10. **`AUTO SET`-Kalibrierung (2,5 s):** misst Rauschboden, Sprachpegel, Boxiness, Sibilanz & Dynamik und setzt *Gain*, *Gate*, *De-Noise*, *De-Box*, *De-Esser*, *Comp* und *Low Cut* automatisch

Enthält **19 Parameter** (alle 14 v1-Parameter-IDs abwärtskompatibel) und **8 USB-Mic-Presets**.

## Bauen
```bash
cmake -S . -B build -DIRIG_JUCE_DIR=/pfad/zu/JUCE
cmake --build build --config Release --parallel
```
Ohne `IRIG_JUCE_DIR` / `JUCE_DIR` lädt CMake JUCE 9.0.7 automatisch per `FetchContent`.
