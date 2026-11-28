# devkitstudies

> Field notes from **ICONIC**, an experimental PC port built on top of VIctory-NVIDIA, the translation layer that
> runs an Xbox Series title on Windows from the user's own dump.

This repository holds **the study only**: what was tested, what was measured, what worked and what did not.

| | |
|---|---|
| **Base** | VIctory-NVIDIA `63b902f` |
| **Test rig** | Ryzen 7 9800X3D · RTX 5070 12 GB · 32 GB DDR5 · Windows 11 |
| **Test setup** | Series X profile · 1440p · DLSS Performance · frame generation 2x · uncapped · fullscreen |
| **Method** | one change at a time, same save, same spot, ~3 minutes per run, numbers from the program's own log |

---

## Status

| Issue | Status | Lead |
|---|:---:|---|
| Black sand / ground near the camera | 🔴 open | The terrain's virtual-texture page requests never reach the game's CPU |
| Flickering textures (world and player) | 🔴 open | A per-pixel dither mask the translator ignored, or a full texture budget on the card |
| Green vehicles and trees | 🔴 open | Most likely the full texture budget (placeholder texture shown instead of the real one) |
| Grey world with prebuilt compute pipelines | 🟢 contained | The change is off by default until it can be checked pipeline by pipeline |

## Baseline

Same save, same spot, ~9 minutes, no experimental changes.

| Metric | Value |
|---|---:|
| Rendered frames per second (median) | **20.0** |
| 10th / 90th percentile | 14.6 / 26.8 |
| Peak system commit | 87 % |
| Peak video memory | 10.1 GB |

## Read more

| | |
|---|---|
| 📄 **[Runs, one by one](study/2026-11-28-iconic.md)** | the seven test runs of 2026-11-28: change, outcome, next step |
| 📊 **[What the game does on PC](study/observations.md)** | measured observations: frame budget, memory, texture budget, pipelines, the dither mask, the terrain |

---

<sub>No game files, code or assets are included. Console documentation was used only as a behavioural reference and is
not reproduced here; everything below is described in our own words from tests on PC.</sub>
