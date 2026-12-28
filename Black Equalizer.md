Ran find all Black Equalizer 0x7D references and analyze all 11 BE LUTs
Ran verify Black Equalizer OSD mapping, power-law curve fit, and SDR/HDR luminance effects
Ran verify ShadowDetail equivalence, OSD Black Equalizer range/help text, and 0x1F6570
Ran confirm Black Equalizer OSD range (0..10 vs 1..10) and direction

**Black Equalizer** (`SecLibUserData` ID `0x7D`, OSD range `0–10`, default `5`) is even simpler and cleaner than Contrast Enhancer:

- **100% static 1D LUT only.** `SecLibPicture_AdjustBlackEqualizer` (`0x1F8F28`) only calls `SecLibPicture_DriveGamma` (`0x1F8C60`). Unlike Contrast Enhancer `High`, it **never** touches saturation, hue/color enhancer (`HH`/`HS`), 3D LUT, 3×3 matrix, brightness/backlight, or any dynamic/histogram engine. *(Despite the OSD help string at `0x33CC10` saying "the brighter the backlight will be", that is leftover LCD copy.)*
- **Identical in SDR and HDR.** `__getTargetGammaTableIndex` (`0x1F8A6C`) passes `0x7D` straight into `DAT_a80350c1` with no SDR/HDR branch.

---

### 1. Exact Mathematical Curve (Lower 50% of Signal Only)

The 11 ROM tables `BE[0..10]` (pointer table at `0x002674AC`, file `0x2B83EC`–`0x2AE3EC`) only have **2,048 entries** (`0..2047` out of the 12-bit `0..4095` range):

- **Upper half (`2048..4095`, i.e., 50%–100% signal):** **Completely untouched** (`y = x`). Highlights and bright midtones—everything above **50% IRE in SDR** or **92.4 nits in HDR PQ**—are unaffected.
- **Lower half (`0..2047`, i.e., 0%–50% signal):** Applies a pure power-law curve anchored at both `0 → 0` and `2047 → 2047`:

$$y(x) = 2047 \cdot \left(\frac{x}{2047}\right)^{p_k}, \quad p_k = \frac{2.2 + 0.1 \cdot (5 - k)}{2.2}$$

*(Matches every single ROM LUT entry across all 11 tables within ≤ 2 codes out of 2,047.)*

In practical terms, **every 1-step click shifts lower-half SDR gamma by exactly `±0.10`** around the `2.20` baseline:

| OSD Value (`k`) | Exponent $p_k$ | Effective Lower-Half Gamma (vs 2.2) | Max 12-bit Code Delta | 2% IRE Lum | 5% IRE Lum | 10% IRE Lum | 30% IRE Lum | ≥50% IRE Lum |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`0`** (Darkest) | `1.227` | **`2.70`** | `-155` | `0.19×` | `0.31×` | `0.45×` | `0.77×` | `1.00×` |
| **`2`** | `1.136` | **`2.50`** | `-97` | `0.37×` | `0.50×` | `0.62×` | `0.86×` | `1.00×` |
| **`4`** | `1.045` | **`2.30`** | `-34` | `0.71×` | `0.79×` | `0.85×` | `0.95×` | `1.00×` |
| **`5` (Default)** | **`1.000`** | **`2.20` (Bypass)** | **`0`** | **`1.00×`** | **`1.00×`** | **`1.00×`** | **`1.00×`** | **`1.00×`** |
| **`6`** | `0.955` | **`2.10`** | `+34` | `1.35×` | `1.25×` | `1.17×` | `1.05×` | `1.00×` |
| **`8`** | `0.864` | **`1.90`** | `+110` | `2.62×` | `1.99×` | `1.62×` | `1.16×` | `1.00×` |
| **`10`** (Brightest) | `0.773` | **`1.70`** | `+193` | **`4.97×`** | **`3.14×`** | **`2.23×`** | `1.29×` | `1.00×` |

**HDR PQ effect (same LUT applied to PQ code values `0..2047`):**
- Only alters shadows up to **~92.4 nits (50% PQ)**; everything brighter than 92.4 nits is untouched.
- At **`10`**, dark HDR content gets boosted heavily (`0.3 nits → 0.9 nits` [`2.73×`], `2.4 nits → 4.9 nits` [`2.01×`], `10 nits → 15.7 nits` [`1.57×`], `32.4 nits → 40.5 nits` [`1.25×`]).
- At **`0`**, dark HDR content is crushed (`0.3 nits → 0.1 nits` [`0.40×`], `2.4 nits → 1.3 nits` [`0.52×`], `10 nits → 6.5 nits` [`0.65×`]).

---

### 2. Notable Quirks Found in the Code

1. **True OLED black (`0`) is preserved:** Every table `BE[0..10]` maps `0 → 0`, so raising Black Equalizer does **not** raise the pure-black floor (`RGB 0,0,0` stays completely off). However, near-black steps jump sharply at `10` (12-bit code `1 → 5`, `4 → 16`, `16 → 48`), which makes dark compression/banding much more visible; conversely, at `0`, 12-bit codes `1..4` crush down to `0`.
2. **`Shadow Detail` (`-5..+5`) uses the exact same 11 LUTs:** All 11 `ShadowDetail` tables (`0x00267480`, file `0x2B93EC`–`0x2C33EC`) are **100% byte-for-byte identical** to `BE[0..10]`. Because `SecLibPicture_DriveGamma` chains them back-to-back (`BE[ ShadowDetail[ CE[ Factory[i] ] ] ]`):
   - `Black Equalizer = 10, Shadow Detail = 0` produces the **exact same LUT** as `Black Equalizer = 5, Shadow Detail = +5`.
   - Adjusting both compounds their exponents multiplicatively ($p_{\text{total}} = p_{\text{Shadow}} \times p_{\text{BE}}$) across `0..2047` (e.g., maxing both pushes effective lower-half gamma all the way down to `~1.31`).
3. **Order vs Contrast Enhancer:** Because `CE` runs *before* `Black Equalizer`, enabling Contrast Enhancer lifts input codes past `2048` earlier—slightly lowering the input brightness level where Black Equalizer stops acting (from `50%` down to `~46%` with CE Low or `~42%` with CE High in SDR).