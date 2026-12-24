

Despite its name (and OSD help text implying automatic contrast adjustment), **Contrast Enhancer on the G50SF is 100% static**—it does **not** use the frame histogram, Novatek's `ACE` (Adaptive Contrast Enhancement) block, or dynamic brightness/T-Con modulation.

Every read of the Contrast Enhancer user setting (`SecLibUserData` ID `0x7E`, values `0 = Off`, `1 = Low`, `2 = High`) in [M-F5027GGAA-1002.3[7DE5].img](file:///c:/Users/Patrick/Desktop/coding/odyssey-RE/M-F5027GGAA-1002.3[7DE5].img) routes through `SecLibPicture_AdjustContrastEnhancer` (`0x1F90B0`), which drives two real hardware effects:

1. **Always (all Picture Modes & Color Spaces):** Swaps a **static 12-bit 1D Gamma/EOTF tone curve (`CE[0..4]`)** into the scaler's composed 1D Gamma LUT.
2. **Only for `High` in `Graphic` or `Eco` Picture Modes:** Also unlocks an **extra vivid color-boost bundle** (higher global saturation base + active 24-sector Hue-vs-Hue and Hue-vs-Saturation tables) that is otherwise disabled in `Graphic`/`Eco` and already enabled in the other modes.

---

### 1. Primary Effect: Static 1D Gamma / PQ Tone Curve (`Low` vs `High`)

`SecLibPicture_AdjustContrastEnhancer` (`0x1F90B0`) calls `SecLibPicture_DriveGamma` (`0x1F8C60`), which calls `__getTargetGammaTableIndex` (`0x1F8950`) to pick a `CE` LUT index (`DAT_a803725c`):

| Setting (`0x7E`) | Signal | `CE` Index | ROM File Offset (`rt_addr`) | Behavior |
| :--- | :--- | :---: | :--- | :--- |
| **Off (`0`)** | SDR / HDR | `0` | `0x2CE3EC` (`0x2A150C`) | Exact 1:1 identity (`delta = 0` everywhere) |
| **Low (`1`)** | **SDR** | `1` | `0x2CC3EC` (`0x29F50C`) | Mild S-curve: tiny deep-shadow dip (`-5` max at code `32/4095`), then smooth lift up to **`+143`** (`+3.5%` full scale) |
| **High (`2`)** | **SDR** | `2` | `0x2CA3EC` (`0x29D50C`) | Strong shadow/midtone lift (essentially no shadow dip: `-1` min, already `+34` at code 64), peaking at **`+301`** (`+7.35%` full scale) |
| **Low (`1`)** | **HDR** | `3` | `0x2C83EC` (`0x29B50C`) | Pure monotonic PQ lift (`0` to **`+113`** codes), peaking around 55–65% PQ |
| **High (`2`)** | **HDR** | `4` | `0x2C63EC` (`0x29950C`) | Pure monotonic PQ lift (`0` to **`+227`** codes) — **literally `2×` the code-space delta of HDR Low** at every point |

`SecLibPicture_DriveGamma` (`0x1F8C60`) composes all 5 static LUT stages into a single 1024-entry (10-bit → 12-bit) hardware Gamma LUT (`0xA803B40A` → `SecLibFactory_GammaLoadTable` `0x1ED574`):
```text
out[i] = UserSub[ BlackEq[ ShadowDetail[ CE[ Factory[i] ] ] ] ]
```
*(Note: `ShadowDetail` and `BlackEq` only run when `CE[Factory[i]] < 2048`; upper-half values `2048..4095` bypass them via the identity table at `0x29750C` and go straight into `UserSub`.)*

#### What the Curves Do to Effective Gamma (SDR) and Luminance (HDR)

**SDR** (assuming a `2.20` base gamma):

| Input Level | `Low` (`CE[1]`) Effective Gamma / Lum | `High` (`CE[2]`) Effective Gamma / Lum |
| :---: | :---: | :---: |
| **5% IRE** | `2.14` (`1.18×`) | `1.85` (`2.89×`) |
| **10% IRE** | `2.10` (`1.26×`) | `1.86` (`2.19×`) |
| **30% IRE** | `2.04` (`1.22×`) | `1.83` (`1.56×`) |
| **50% IRE** | `1.99` (`1.16×`) | `1.77` (`1.35×`) |
| **70% IRE** | `1.93` (`1.10×`) | `1.65` (`1.22×`) |
| **90% IRE** | `1.84` (`1.04×`) | `1.49` (`1.08×`) |

- **SDR Low** slightly darkens near-black (`0–2.7%` signal) for perceived black depth, then lifts midtones ~15–25% (`~2.0` effective gamma).
- **SDR High** abandons the dark-end dip and aggressively lifts everything from near-black through midtones (`~1.8` effective gamma, almost `3×` brighter at 5% IRE), compressing highlights into the top end.

**HDR (ST.2084 PQ EOTF over-brightening):**

| Input PQ (Nits) | `Low` (`CE[3]`) Output Nits | `High` (`CE[4]`) Output Nits |
| :---: | :---: | :---: |
| **20% (`2.4 nits`)** | `3.1 nits` (**`1.28×`**) | `3.9 nits` (**`1.63×`**) |
| **30% (`10.0 nits`)** | `12.9 nits` (**`1.28×`**) | `16.4 nits` (**`1.64×`**) |
| **50% (`92.4 nits`)** | `120.3 nits` (**`1.30×`**) | `156.4 nits` (**`1.69×`**) |
| **58% (`201.6 nits`)** | `261.5 nits` (**`1.30×`**) | `339.1 nits` (**`1.68×`**) |
| **65% (`390.7 nits`)** | `501.6 nits` (**`1.28×`**) | `644.4 nits` (**`1.65×`**) |
| **75% (`982.8 nits`)** | `1221.2 nits` (**`1.24×`**) | `1520.8 nits` (**`1.55×`**) |
| **92% (`4700 nits`)** | `5124.6 nits` (**`1.09×`**) | `5589.2 nits` (**`1.19×`**) |

- **HDR Low** applies a nearly uniform **+28–30% brightness boost** across real-world content (`0.3–400 nits`), tapering gently toward the roll-off ceiling.
- **HDR High** applies a massive **+63–69% brightness boost** across `0.3–400 nits`, pushing midtones up much harder and causing highlights to clip earlier against the panel's peak brightness.

---

### 2. Hidden `High`-Only Color Overrides (Only in `Graphic` and `Eco` Modes)

`SecLibPicture_AdjustContrastEnhancer` (`0x1F90B0`) also calls `FUN_001f406c(0)` (saturation) and `FUN_001f43cc()` (color matrix + color enhancer). Inside those paths, the firmware checks whether you are in Picture Mode **`1` (`Graphic`)** or **`2` (`Eco`)** (with Eye Saver off):

| Subsystem | Function | `Off (0)` / `Low (1)` in `Graphic` or `Eco` | **`High (2)`** in `Graphic` or `Eco` | Other Modes (`Entertain`, `Game`, `FPS`, `Custom`, etc.) |
| :--- | :--- | :--- | :--- | :--- |
| **Global Saturation** | `SecHalScaler_SetSaturation` (`0x14E988`, checks `0x7E` at `0x14EDBC`/`0x14EDDC`) | Base = **`55`** → at default Color `25`, HW reg = **`128`** (`1.00×` neutral) | Base = **`60`** → at default Color `25`, HW reg = **`141`** (**`+10%` global saturation**) | Always Base = `60` (except `Original` = `55`) |
| **24-Sector Hue-vs-Hue (`HH`) & Hue-vs-Sat (`HS`)** *(when Color Space = `Normal` or `Native`)* | `SecHalScaler_SetColorEnhancer` (`0x14F6A8`) via `0x1BD6BC` (`HH`) & `0x1BD524` (`HS`) | **`HH[0]` / `HS[0]`** (all `0` / all `128` = **100% neutral bypass**) | **SDR:** `HH[1]` / `HS[1]` (hue shifts + up to **+50% sat** in greens/cyans/blues, `-12.5%` in warm/skin tones)<br>**HDR:** `HH[3]` / `HS[3]` (hue shifts + **+12.5% to +37.5% sat** across nearly all hues) | Already active (`HH[1]/HS[1]` in SDR, `HH[3]/HS[3]` in HDR; `Sports` uses `[2]`/`[4]`). Disabled in Color Space `Auto (0)`. |
| **17×17×17 3D Color LUT** *(when Color Space = `Normal` or `Native`)* | `getColorSpaceLutTableIndex` (`0x1BD43C`) → `FUN_0015b91c` / `FUN_0015c314` | Returns `7` → 3D LUT hardware block **disabled** | Enables 3D LUT with `LUT3D[4]` (SDR, `fo 0x25AD00`) or `LUT3D[1]` (HDR, `fo 0x270690`) — **effective no-op on G50SF** (all 4,913 nodes in both tables are 100% identity) | Same no-op / gamut tables depending on Color Space |
| **3×3 sRGB Matrix** *(when Color Space = `Native`)* | `0x1BB9D0` → `0x1BC56C` & `0x1BD088` → `SecHalScaler_SetSRGBMatrix` (`0x14F9E0`) | Returns `3` → reads BSS matrix `0xA8036FA0` (all zeros) | Returns `2` → reads `ConfPQ_DefaultColorMapping[isHDR][2]` (`0xA8034AD4`, also all zeros) — **effective no-op on G50SF** | Controlled by Color Space (`Auto` = active gamut clamp matrix) |

---

### 3. Proof It Is Not Dynamic (`ACE` / `DCR` / Histogram)

- All reads of Contrast Enhancer (`FUN_00206f5c(0x7E)`) in the entire image are accounted for: only the 1D LUT selector (`0x1F8A38`/`0x1F8B00`/`0x1F8B90`), `SecHalScaler_SetSaturation` (`0x14EDBC`/`0x14EDDC`), `` indexers (`0x1BD4CC`/`0x1BD678`/`0x1BD810`), 3×3 matrix selector (`0x1BBB4C`), preset defaults (`0x1F4810`+, `0x1F5AC0`+, `0x206058`), and OSD state sync (`0x1BA128`+).
- The Novatek hardware `ACE` (Adaptive Contrast Enhancement, `FUN_0015f6ec`/`FUN_0015f794`) is only initialized to a flat `0x80` bypass LUT at boot (`FUN_001abe6c`), and the histogram-driven `DCR` loop (`FUN_00186178`, gated by `DAT_a803aa97`) is only referenced by legacy Novatek reference-code handlers (`FUN_00140f64`/`FUN_00142608`), never by Samsung's `SecLibPicture` Contrast Enhancer path.

### Summary Takeaway
- **Off:** Strictly neutral 1D curve (`CE[0]`). In `Graphic`/`Eco`, color saturation (`128`) and `HH`/`HS` color enhancer also stay neutral.
- **Low:** Only applies the gentler static 1D brightening curve (`CE[1]` in SDR ≈ gamma `2.0`; `CE[3]` in HDR ≈ `1.3×` nits). Keeps `Graphic`/`Eco` color accuracy intact.
- **High:** Applies a heavy static 1D brightening curve (`CE[2]` in SDR ≈ gamma `1.75–1.85`; `CE[4]` in HDR ≈ `1.65×` nits, exact `2×` delta of Low) **and**, if you are in `Graphic` or `Eco` mode, silently switches on the `+10%` global saturation boost and aggressive 24-sector `HH`/`HS` color manipulation (unless Color Space is set to `Auto`, which blocks `HH`/`HS` but still allows the `+10%` saturation boost).

The background string-table scan completed and corroborated the exact `0..9` Picture Mode enum table at `0x2E4C6C` (`0: Entertain`, `1: Graphic`, `2: Eco`, `3: Game Standard`, `4: RPG`, `5: RTS`, `6: FPS`, `7: Sports`, `8: Original`, `9: Custom`). Everything in the summary above stands as verified.

---

**TL;DR:**

- **Not dynamic at all.** Contrast Enhancer doesn't analyze the image or change brightness dynamically — it just swaps in a **static 1D brightness/gamma curve** (baked into ROM).
- **Off:** Neutral 1:1 curve.
- **Low:**
  - **SDR:** Slight deep-black dip + mild midtone lift (effective gamma drops from `2.2` → `~2.0`, ~15–25% brighter).
  - **HDR:** Uniform **~1.3× (+30%)** nit boost across shadows and midtones (`0.3–400 nits`).
- **High:**
  - **SDR:** Strong shadow & midtone lift (effective gamma drops to `~1.8`, up to ~2–3× brighter in darks), compressing highlights.
  - **HDR:** Exact **2×** the PQ curve push of Low → **~1.65× (+65%)** nit boost across `0.3–400 nits`, clipping highlights much earlier.
  - **Hidden quirk:** In **Graphic** or **Eco** Picture Modes only, **High** also turns on **+10% global saturation** and aggressive **24-hue-sector color shifting/saturation boosts** (matching the vivid/game modes), whereas **Off** and **Low** keep colors neutral in those two modes.