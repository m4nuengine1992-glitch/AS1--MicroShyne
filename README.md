# iRig HD2 Shine

9-stufiger Vocal- und USB-Mic-Preamp (VST3 & Standalone) von **FINSTA AUDIOWORKS**.

## Signalkette (`Source/PreampDSP.h`)
1. Input Gain (−12 bis +24 dB), Mono-Summe & Phase Invert
2. Rumble / Proximity High-Pass (20–250 Hz, TPT SVF)
3. Smart Noise Gate / Expander
4. Body (+0..6 dB @ 140 Hz) & Box-Cut (−0..6 dB @ 320 Hz)
5. Optical/FET Vocal Compressor
6. Dynamic De-Esser (@ 6,5 kHz)
7. Analog Warmth (asymmetrische Sättigung)
8. Silky Air / Shine (@ 10,5 kHz)
9. Output Trim & Safety Limiter

## Bauen
```bash
cmake -S . -B build -DJUCE_DIR=/pfad/zu/JUCE
cmake --build build --config Release --parallel
```
Ohne `JUCE_DIR` lädt CMake JUCE 9.0.7 automatisch per `FetchContent`.

