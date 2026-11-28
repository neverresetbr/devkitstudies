# What the game does on PC — measured observations

Everything here comes from the translator's own logs, counters added for this study, and frame captures, taken on the
test rig (Ryzen 7 9800X3D · RTX 5070 12 GB · 32 GB). No console documentation is reproduced.

---

## 1 · Frame budget

Where one rendered frame goes, in the world, with frame generation on (vitrine run, 3 minutes):

| Stage | Time per frame |
|---|---:|
| Preparing submissions (CPU) | 23–27 ms |
|  ↳ of which memory copies (40–65 MB a frame) | 9–12 ms |
| GPU work | 5–10 ms |
| Copying GPU results back to the game's memory | 8–15 ms |

> **Takeaway:** the frame is bound by the translator's own memory traffic, not by the GPU. The card waits on the CPU.

### Frame rate across today's runs

| Run | Setting | Median fps | p10 |
|:---:|---|---:|---:|
| 2 | Baseline (defaults) | **20.0** | 14.6 |
| 4 | Every GPU write returned to the game | 14.0 | — |
| 5 | Defaults + mask counters | 21.8 | 15.5 |

---

## 2 · Memory

| Observation | Value |
|---|---:|
| Write-combined memory the game reserves | ~2.2 GB |
| Coherent graphics memory the game reserves | ~2.9 GB |
| Write-combined ranges whose GPU writes stay on the card (default) | 73 ranges · ~596 MB |
| GPU writes left on the card over one ~6-minute run (cumulative) | ~45 GB |
| Peak system commit (baseline) | 87 % |
| Peak video memory (baseline) | 10.1 GB |

**Why it matters.** By default, GPU writes into large write-combined ranges are *not* copied back to the game's
memory, on the assumption that the game's CPU never reads them. That saves ~6 fps (run 4 vs baseline), but anything
the CPU *does* read there arrives stale — the leading suspect for the black sand.

---

## 3 · Texture budget on the card

| Observation | Value |
|---|---:|
| Card budget reported by the driver | 10,701 MB |
| Line textures may use with frame generation on (80 %) | 8,561 MB |
| Weighed use when the line is hit | ~9.8 GB |
| "No room, new textures wait" warnings | 449 in 9 min (from minute 1) |
| Texture slots waiting at worst (earlier runs) | 11,581 |
| Oldest slot still waiting (earlier runs) | 1,009 frames |

> **Takeaway:** on a 12 GB card with frame generation on, the texture queue is full almost all the time. Waiting
> slots first read empty, then a grey placeholder — consistent with green vehicles/trees and texture pop.

---

## 4 · Pipelines and shaders

| Observation | Value |
|---|---:|
| Pipelines the game creates in a typical session (known list) | 83,645 → 84,856 |
| Full pre-build ("warm") of that list | 28 min |
| Shaders translated | 25,760 |
| Shaders that do not translate | 225 |
| Compute programs that never translate (wave64 forms) | 3 |
| Prebuilt pipeline requests at start, through two device methods the translator does not implement | graphics: 16,384–32,767 · compute: 2,048–4,095 |
| …all made within | < 1 s, ~2–3 s after the device is created |

**Prebuilt compute pipelines (run 1).** When served, ~1–2k were accepted and ~1k refused (an unknown root-parameter
type). Of those accepted, ~320 failed translation. Reasons, by count:

| Translation failure | Count |
|---|---:|
| An address not from a root parameter | 116 |
| An image store of some channels | 52 |
| An address with two computed terms | 40 |
| A typed buffer store of some channels or at an offset | 24 |
| A structured buffer of unknown stride | 17 |
| A lane mask whose lanes depend on its own value | 11 |
| A lane mask exchanged where not every lane runs | 11 |
| The thread-group info register | 10 |

Serving them turned the world grey, so the feature is off by default.

---

## 5 · The per-pixel dither mask

A command-list method the translator used to ignore turned out to carry a **64-bit mask: 16 bits for each pixel of a
2×2 quad**. Counted over a run:

| Observation | Value |
|---|---:|
| Calls | 262,144 |
| All-on (no effect) | 114,826 (44 %) |
| Distinct masks | 10 |

Most frequent masks (each a set of whole quad pixels, and each with its complement also in the list):

```
0x0000ffffffff0000   ×21,087      0xffff00000000ffff   ×20,975
0xffffffffffff0000   ×15,955      0xffffffff0000ffff   ×…
0xffff0000ffffffff   ×…           0x0000ffffffffffff   ×…
```

Mask/complement pairs are the signature of a **dithered cross-fade between two levels of detail**: each version draws
the quad pixels the other leaves out. Drawn whole on PC, both versions overlap and fight → flicker.

Where the masks end up before the next pipeline change (run 7):

| Fate | Count |
|---|---:|
| Reset by a pipeline change before any draw | 18,075 |
| Met by a direct draw | 0 |
| Met by an **indirect** draw batch | 21,382 |

> **Takeaway:** the masked geometry is drawn through indirect execution. Any imitation has to act there.

---

## 6 · Terrain virtual texture (black sand)

- Frame capture: the surface colour is already black in the G-buffer near the camera, correct in the distance.
- Page-write passes ran early in the session and none in the captured frames, even while moving.
- Run 4 (all GPU writes returned): square blocks of detail started appearing on the sea floor; with defaults (run 5)
  none did.
- Run 7 (writes ≤ 256 KB returned): no change → the request data lives in a larger write.
