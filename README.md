# CubeSat Structural Strain Monitor

Team Project 2 · KMITL Space & Geospatial Engineering · Feb 2026

A 1U CubeSat frame fitted with strain gauges that measures how much the structure is being stretched or squeezed, raises an alarm above a set threshold, and logs everything to an SD card.

**My role:** Project Lead of a 5-person team. I also owned the power design.

## What we built

| Part | Details |
|---|---|
| Structure | 1U CubeSat frame, about 3,200 THB in total |
| Sensing | Strain gauge signal of only 1–2 mV, amplified ~172× with an INA122 instrumentation amplifier |
| Reference | 1.65 V mid-point reference, so the 3.3 V ADC can read both tension and compression |
| Power | 7.4 V battery stepped down to 5 V and 3.3 V on regulator boards, simulated in Proteus, then bench-tested |
| Logging | ESP32-S3 records strain, GPS position, time and photos to an SD card |
| Output | Logged strain shown as a 3D heatmap in MATLAB |

## Documents

- [Design report (PDF, Thai, 58 pages)](CubeSat_Strain_Gauge_Report.pdf): group report by the whole team.
