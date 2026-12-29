
**Color Space** (`item 0x82`: `0 = Auto`, `1 = Normal`, `2 = Native`, verified in OSD option table `0x2E4D8C`) drives **three** hardware color blocks in the Novatek NT68500 pipeline — with several surprising behaviors.

---

## TL;DR — Key Findings

1. **`Auto` does *not* inspect HDMI/DP colorimetry metadata (BT.709 vs DCI-P3 vs BT.2020).** It only checks a single boolean: **`IsHDR()`** (`0x1F4C68`).
   - **SDR + Auto:** Clamps the wide native QD-OLED gamut down toward **sRGB / Rec.709** via a 3×3 linear-light gamut matrix, with the 24-sector Hue/Saturation enhancer **OFF**.
   - **HDR + Auto:** Opens up to **~99% native panel gamut** (near-identity 3×3 matrix) with the 24-sector Hue/Saturation enhancer **OFF**.
2. **`Normal` is *not* an sRGB clamp.** It leaves ~96–97% of the native QD-OLED gamut wide open (a tiny 3–4% red/green cross-mix) **and turns ON Samsung's 24-sector Hue & Saturation Color Enhancer** (`HH`/`HS`) in most picture modes.
3. **`Native` is *not* untouched in most picture modes.** Its 3×3 matrix is pure identity, **but it still turns ON the exact same 24-sector Hue & Saturation enhancer (`HH`/`HS`) as `Normal`** — *except* in **Graphic** or **Eco** (with Contrast Enhancer = Off/Low), where `HH`/`HS` is disabled and you get a truly raw, unmanipulated panel gamut.
4. **The hardware 17×17×17 3D LUT is effectively a no-op on G50SF.** Non-identity gamut 3D LUTs exist in ROM, but the selector function can only ever pick `OFF` or two **100% pass-through identity LUTs**.

---

## Pipeline analysis

### 1. Stage A — Linear-Light 3×3 Gamut Matrix (`SecHalScaler_SetSRGBMatrix`)

Every time Color Space or White Balance updates (`0x1F43CC` → `0x1BC56C` → `0x1BD088` → `0x14F9E0` → `0x15EE2C`), the scaler programs a 3×3 matrix (`0xCF00E984..0xCF00E9A0`, Q0.8 fixed-point where `256 = 1.0`).

- **Linear-light execution:** `SecHalScaler_SetPreRevGamma` (`0x14FD1C`) brackets the 3×3 matrix with a hardcoded 32-point `PreGamma` ($x^{2.2}$, ROM `0x23FC7C`) and `RevGamma` ($x^{1/2.2}$, ROM `0x23FCBC`) in all modes.
- **Matrix table:** `ConfPQ_DefaultColorMapping[2][3][9]` lives in `.data` at RAM `0xA8034AD4` (loaded from ROM `SEC[4]` at `0x02BCF4`).
  - Index 1: `0 = SDR`, `1 = HDR` (`IsHDR()` at `0x1F4C68`; PIP/PBP forces `0`).
  - Index 2: `0 = Auto`, `1 = Normal`, `2 = Native`.
- **How the table turns into hardware coefficients:** `0x1BC56C` computes the base diagonal gains $G_R, G_G, G_B$ from White Balance, Color Tone, and Contrast (at default Contrast = 50 and neutral WB, $G_R = G_G = G_B = 256$), subtracts the table's diagonal entries (`table[0]`, `table[4]`, `table[8]`), and `0x14F9E0` transposes the off-diagonals when writing the hardware rows so every row sums to `256` (`1.000`, preserving D65 white):

| Mode | Signal | Raw Table (`0x02BCF4`) | Hardware Matrix at Neutral WB & Contrast 50 ($/256$) | Effect |
| :--- | :--- | :--- | :--- | :--- |
| **`Auto` (0)** | **SDR** | `[62, 9, 3 \| 60, 9, 15 \| 2, 0, 18]` | $R' = 0.758R + 0.234G + 0.008B$<br>$G' = 0.035R + 0.965G$<br>$B' = 0.012R + 0.059G + 0.930B$ | **True sRGB gamut clamp** (heavily desaturates QD-OLED's ultra-deep green & red) |
| **`Auto` (0)** | **HDR** | `[2, 0, 0 \| 2, 0, 0 \| 0, 0, 0]` | $R' = 0.992R + 0.008G$<br>$G' = 1.000G$, $B' = 1.000B$ | **~99% wide native gamut** (0.78% green-into-red tweak) |
| **`Normal` (1)** | **SDR** | `[8, 5, 0 \| 8, 5, 0 \| 0, 0, 0]` | $R' = 0.969R + 0.031G$<br>$G' = 0.020R + 0.980G$<br>$B' = 1.000B$ | **~97% wide native gamut** (slight R/G cross-mix; *not* sRGB) |
| **`Normal` (1)** | **HDR** | `[10, 5, 0 \| 10, 5, 0 \| 0, 0, 0]` | $R' = 0.961R + 0.039G$<br>$G' = 0.020R + 0.980G$<br>$B' = 1.000B$ | **~96% wide native gamut** (slight R/G cross-mix) |
| **`Native` (2)** | **SDR & HDR** | `[0, 0, 0 \| 0, 0, 0 \| 0, 0, 0]` | **Identity** ($R'=R,\ G'=G,\ B'=B$) | **100% native gamut matrix** *(see Sports quirk below)* |

- **Sports-mode quirk (`0x1BB9D0` → flag `4`):** In **Sports** Picture Mode (`PC[7]` or `AV[8]`) with **Color Space = `Native`** and **Eye Saver = `Off`** (`item 0x72 == 0`), `0x1BD088` and `0x1BCDE4` borrow the `m10` red-row cross-term from `Normal` (`8` in SDR, `10` in HDR), giving $R' = 0.969R + 0.031G$ (SDR) or $0.961R + 0.039G$ (HDR) while keeping $G'=G, B'=B$.
- *(Note: `0x1BB9D0` also returns flag `3` in `Original`, `Graphic`/`Eco` without `CE=High`, or `Eye Saver != Off` when on `Native`, which redirects to `.bss` `0xA8036FA0` — a zero-initialized 9-int array that is never written, producing the exact same identity matrix as `table[isHdr][2]`.)*

---

### 2. Stage B — 24-Sector Hue & Saturation Enhancer (`HH` / `HS`)

Right after programming the 3×3 matrix, `0x1F43CC` calls `SecHalScaler_SetColorEnhancer` (`0x14F6A8`), which writes two 24-sector hue-wheel LUTs to the scaler (`0x15E3FC` → `0xCF00EF30..0xCF00EF3C`):
- **`HH` (Hue shift per 15° sector, ROM `0x24FE94`):** `0x00` = neutral.
- **`HS` (Saturation gain per 15° sector, ROM `0x24FFAC`):** `0x80` (`1.0x`) = neutral.

Both `getHHIndex()` (`0x1BD6BC`) and `getHSIndex()` (`0x1BD524`) use identical selection logic:

| Color Space (`0x82`) | Condition | Table Index Selected | What It Does |
| :--- | :--- | :--- | :--- |
| **`Auto` (0)** | **All modes (SDR & HDR)** | **`HH[0]` / `HS[0]`** | **Completely neutral / OFF** (all `0x00` hue, all `0x80` saturation) |
| **`Normal` (1)** or **`Native` (2)** | **PC: `Graphic` or `Eco`** with **Contrast Enhancer (`0x7E`) ≠ High** (Off/Low) | **`HH[0]` / `HS[0]`** | **Completely neutral / OFF** |
| **`Normal` (1)** or **`Native` (2)** | **PC/AV: `Sports`** | **SDR: `HH[2]`/`HS[2]`**<br>**HDR: `HH[4]`/`HS[4]`** | Same hue shifts & saturation boosts as `[1]`/`[3]`, but with specific green/cyan sectors zeroed back to neutral |
| **`Normal` (1)** or **`Native` (2)** | **All other Picture Modes** (Entertain, Game Standard, RPG, RTS, FPS, **Original**, Custom, AV Dynamic/Standard/Movie, or Graphic/Eco with `CE = High`) | **SDR: `HH[1]`/`HS[1]`**<br>**HDR: `HH[3]`/`HS[3]`** | **Active non-linear hue shifts & selective saturation boosts** (e.g., SDR `HS[1]` boosts certain sectors up to `0xC0` = `+50%` and cuts others to `0x70` = `-12.5%`; HDR `HS[3]` boosts multiple sectors to `0x90`–`0xB0` = `+12.5%` to `+37.5%`) |

Notice an important side effect: in PC **Original** mode, the default Color Space is `Native` (`0x2800E8`), and `getHHIndex`/`getHSIndex` do **not** exempt `Original` (`8`) — so leaving `Original` on `Native` keeps `HH[1]`/`HS[1]` (SDR) or `HH[3]`/`HS[3]` (HDR) **active**. Switching to **`Auto`** turns `HH`/`HS` completely off.

---

### 3. Stage C — 17×17×17 Hardware 3D LUT (`0xCF00ECC0..0xCF00ED00`)

`SecHalScaler_SetColorEnhancer` (`0x14F6A8`) also calls `getColorSpaceLutTableIndex()` (`0x1BD43C`) to control the NT68500's 17×17×17 3D LUT (`FUN_0015b91c` loads it, `FUN_0015c314` toggles bit `0x80` of `0xCF00ED00`):

- **`Auto` (0):** Returns `7` → **3D LUT disabled**.
- **`Normal` (1) or `Native` (2):** Returns **`1` (HDR)** or **`4` (SDR)** (except PC modes other than `Graphic`/`Eco` with `CE=High`? Specifically: returns `1`/`4` in AV mode without PIP, or in PC `Graphic`/`Eco` when `CE == High`; otherwise returns `7` = disabled).
- **However, inspecting the pointer table at `0xA8034AA8` (ROM `0x02BCC8`):**
  - `LUT[1]` (HDR, ROM `0x270690`) and `LUT[4]` (SDR, ROM `0x25AD00`) have **0 out of 4,913 non-identity 6-bit entries** after the hardware `>> 2` shift in `FUN_0015b91c`. They are **exact 1:1 pass-through tables**.
  - Four real gamut-mapping 3D LUTs (`LUT[0]`, `LUT[2]`, `LUT[3]`, `LUT[5]`) sit in ROM (`0x2539D0..0x2779C0`), but `0x1BD43C` can mathematically only return `1`, `4`, or `7` — so those four LUTs are **unreachable dead data** on G50SF.

---

### 4. Why `Auto` Never Checks Input Colorimetry & Default Table Behavior

- `SecHalScaler_GetInputColorSpace` (`0x14EE04`) and `SecLibPicture_GetInputColorSpace` (`0x1F4300`) are **never called** by any Color Space function — their only functional caller in the entire firmware is `SecLibCommon_IsHdmiBLevelAvailable` (`0x1C9944`, checking RGB vs YCbCr to gray out HDMI Black Level).
- Leftover OSD/NVRAM fields for `Color Gamut` (`BT.709` / `DCI-P3` / `BT.2020`, `item 0x83`) and 6-axis `Custom` sliders (`item 0x84`) exist in storage (`0x2800E8`), but G50SF's OSD only exposes the 3 modes (`Auto`, `Normal`, `Native`), and none of the scaler color functions read `0x83`/`0x84`.
- **Factory defaults (`0x2800E8`):** Every single PC Picture Mode (both SDR and HDR) defaults to **`Native` (`2`)**. Only AV **`Movie`** defaults to **`Auto` (`0`)**.

---

## Design reasoning

Looking at the code and data tables together, Samsung’s design is probably a mix of **shared-platform engineering shortcuts**, **practical PC/console realities**, and **PQ tuning for retail "pop"**. Here is the likely reasoning behind each choice:

### 1. Shared Platform Code & Product Tiering (Why Dead 3D LUTs & Unused CMS Code Exist)
The G50SF firmware is clearly built from a shared Samsung Odyssey / Novatek NT68500 codebase used across multiple tiers:
- The ROM still carries the strings, NVRAM slots (`0x83`/`0x84`), and 4 real gamut-mapping 3D LUTs (`LUT[0,2,3,5]`) meant for higher-tier models (which expose `Custom` 6-axis CMS and selectable `BT.709 / DCI-P3 / BT.2020` gamuts).
- Rather than ripping out the 3D LUT pipeline and risking regressions, Samsung’s engineers simply **pointed the active slots (`LUT[1]` and `LUT[4]`) to 1:1 identity tables** and hid the `Custom` / `Color Gamut` OSD options. It’s cheap, safe, and maintains product segmentation against higher-end Odyssey OLEDs.

### 2. Why `Auto` Only Checks `IsHDR()` Instead of Input Colorimetry
In theory, `Auto` should read HDMI AVI InfoFrames or DisplayPort VSC/MSA colorimetry packets. In practice, on PCs and consoles:
- GPUs and OSes are notoriously sloppy with SDR colorimetry flags (frequently leaving them as "Default/Unspecified").
- Meanwhile, **~99% of SDR content is sRGB/Rec.709** and **~99% of HDR10 content targets wide gamut (DCI-P3 inside a BT.2020 container)**.
- Tying `Auto` strictly to `IsHDR()` is a bulletproof heuristic that never misfires on weird GPU metadata, requires minimal QA, and immediately gives SDR an sRGB clamp while letting HDR use the full panel gamut.

### 3. Why `Native` Is Default Everywhere — and Why `Native`/`Normal` Secretly Enable `HH`/`HS`
This is classic consumer-display PQ tuning:
- **Out-of-the-box "pop":** Most buyers expect an OLED to look vivid. Clamping SDR to sRGB (`Auto`) looks noticeably muted next to wide gamut, so Samsung defaults *every* PC Picture Mode to `Native` (and only puts AV `Movie` on `Auto`).
- **Taming raw QD-OLED primaries with `HH`/`HS`:** Stretching sRGB content across a raw QD-OLED panel (especially its hyper-saturated ~532 nm green and deep red) makes skin tones, reds, and foliage look neon or slightly off-hue. Instead of clamping the gamut, Samsung’s PQ team used the 24-sector Hue/Saturation enhancer (`HH`/`HS`) to **sculpt individual hue regions**—shifting/taming awkward hues while boosting others for perceived punch.
  - You can even see their intent in **`Sports` mode**: `HH[2]/HS[2]` and `HH[4]/HS[4]` deliberately zero out the green/cyan sectors so grass/fields stay intensely green!
- **Why `Normal` is only a 3–4% R/G cross-mix:** `Normal` isn't meant to be sRGB—it’s a "slightly tamed Native" that pulls back the most extreme red/green edge saturation by a few percent without looking as restrained as `Auto`.
- **Why `Graphic` / `Eco` disable `HH`/`HS`:** `Graphic` is intended as a clean creative/unprocessed mode (when Contrast Enhancer isn't forced to High), so PQ explicitly exempted `Graphic` (and `Eco`) from the 24-sector hue/sat sculpting.

### 4. Why `Original` Mode Still Gets `HH`/`HS` on `Native`
That one looks like a genuine **firmware oversight** (or an assumption that accuracy-focused users will switch to `Auto`):
- In `0x1BB9D0` (the 3×3 matrix mode helper), Samsung explicitly added a special-case check for `Original` (`PC[8]` / `AV[9]`).
- In `getHHIndex`/`getHSIndex` (`0x1BD524`/`0x1BD6BC`), they only exempted `Graphic` (`1`) and `Eco` (`2`) and forgot to exempt `Original`.

### 5. Why `PreGamma` ($x^{2.2}$) / `RevGamma` ($x^{1/2.2}$) Is Hardcoded Even in HDR
- A 3×3 gamut-compression matrix *must* run in linear light; otherwise, strong cross-channel mixing (like SDR `Auto`'s 23% green-to-red mix) causes severe hue and brightness errors.
- In HDR, the hardware only has a **32-point** Pre/Rev LUT—far too coarse to accurately linearize/re-encode a 10,000-nit PQ curve without terrible shadow banding. Because the HDR matrices are already 96–100% identity, leaving the $x^{2.2} \to \text{near-identity} \to x^{1/2.2}$ block alone is nearly lossless and avoids PQ quantization artifacts.

### Practical Summary for Using the Monitor

- **Accurate SDR (sRGB clamp, no color distortion):** Set **Color Space = `Auto`**. You get the linear-light sRGB 3×3 matrix and zero `HH`/`HS` hue/saturation manipulation.
- **Accurate HDR (wide gamut, no artificial hue/saturation boosts):** Set **Color Space = `Auto`**. You get a 99.2% native 3×3 matrix and `HH`/`HS` completely OFF.
- **100% raw, untouched native QD-OLED panel gamut (SDR or HDR):** Use **`Graphic`** or **`Eco`** picture mode + **Contrast Enhancer = Off/Low** + **Color Space = `Native`** (exact identity 3×3 matrix + `HH`/`HS` OFF + 3D LUT OFF).
- **`Normal` vs `Native` in any other Picture Mode:** Both turn ON the 24-sector Hue/Saturation enhancer (`HH`/`HS`); the only difference between them is `Normal`'s mild 3–4% red/green cross-mix in the 3×3 matrix vs `Native`'s identity matrix.