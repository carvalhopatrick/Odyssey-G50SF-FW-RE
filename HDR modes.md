# HDR Tone Mapping analysis - Static vs. Active

## Summary

Despite the name, in **Active** mode the monitor is not analyzing your games or movies scene-by-scene in real time. Switching between **Static** and **Active** only does two simple things:

### 1. The main thing you actually see: a fixed brightness/contrast filter
- **Static** leaves the image mostly untouched (a straight, accurate curve).
- **Active** slaps a **fixed S-curve** on top of the whole image:
  - It makes dark shadows slightly darker.
  - It boosts midtones and bright areas by roughly **10–14%**.

That's why turning on **Active** instantly makes the picture look brighter and "pop" more—it's basically a static contrast/brightness boost, not smart dynamic tone mapping.

### 2. A hidden limit for ultra-bright HDR metadata (rarely matters)
When an HDR signal tells the monitor how bright the content was mastered for (e.g., 1,000 nits, 4,000 nits, or 10,000 nits), the monitor squishes those highlights down to fit what the OLED panel can actually display:
- **Static** caps that calculation at **4,000 nits**. If a movie or game claims to be mastered at 10,000 nits, the monitor ignores anything above 4,000 nits so the rest of the picture doesn't get overly dimmed.
- **Active** removes that 4,000-nit cap, letting it try to roll off highlights all the way up to **10,000 nits**.

*(Bonus quirk: because of a small firmware oversight, changing Static ↔ Active in the menu doesn't even recalculate that 4,000 vs 10,000 nit part until you toggle Peak Brightness or switch HDR off and on again—so in the moment, literally the only thing changing on screen is the fixed S-curve.)*

---

**TL;DR:**
- Want **accurate HDR** (closest to creator intent / HGIG-like)? Use **Static**.
- Want a **brighter, punchier image** (at the cost of slightly crushed dark shadows and over-brightened midtones)? Use **Active**.

## Deep dive

In the G50SF firmware, **HDR Tone Mapping** (`Static` = `0`, `Active` = `1`, UserData ID `0x7F`) does **not** perform real-time frame-by-frame or histogram-based tone mapping, does **not** touch the T-Con over I2C, and is completely separate from HDR10+ Dynamic HDR (`FUN_0034a828`, which only activates on incoming SMPTE ST 2094-40 metadata with IEEE OUI `0x90848B`).

Instead, toggling `Static` ↔ `Active` (OSD handlers at `0x1F8308` / `0x1F851C`, or the `LOG` debug menu prompt `HDR TMO OnOff [Static => 0 Active => 1]` at `0x1E4198`) calls **`FUN_0014f570(mode)`**, which does **two exact things** — one on **Leon2M** and one on **Leon2S**:

```c
// FUN_0014f570 (Leon2M)
void SetHdrToneMapping(uint8_t mode) {
    FUN_001980c0(mode); // 1. Mailbox cmd 0xA3 -> Leon2S (_DAT_a80775f0 = mode ? 1 : 0)
    FUN_001f8c60();     // 2. SecLibPicture_DriveGamma() -> rebuild & upload 12-bit Post-Gamma LUT
}
```

---

### 1. The Main Visible Difference (Leon2M): Swapping a Fixed Post-Gamma LUT (`FactoryGamma[6]` vs `FactoryGamma[5]`)

`FUN_001f8c60` (`SecLibPicture_DriveGamma`) composes five cascaded LUTs (`Factory` → `CE` → `ShadowDetail` → `BE` → `User+Sub`) into a 1024-entry, 12-bit (`0..4095`) table and writes it directly to the Novatek NT68500 Post-Gamma hardware registers (`0xCF011780..0xCF01178C` via `FUN_001ed574` → `FUN_0014fce4` → `FUN_0016fab8`).

Inside `__getTargetGammaTableIndex` (`FUN_001f8950`, at `0x1F8A2C`), after choosing the default `FactoryGamma` index (`6` from `0x27F96A`, or `0` linear in specific picture modes), it passes that index through **`FUN_0014f588`**:

```c
// FUN_0014f588 (Leon2M)
uint8_t ApplyHdrToneMappingGamma(uint8_t factoryGammaIdx) {
    if (GetUserData(0x7F /* HDR_TONE_MAPPING */) == 1 /* Active */) {
        // Logs: "Gamma_Index setting 5"
        return 5;
    }
    return factoryGammaIdx; // Static (0): keeps FactoryGamma[6] (or [0])
}
```

Comparing the actual 1024-entry tables from the pointer array at `0x294330` (runtime `0x267450`):

| Input Code (10-bit) | Linear `FactoryGamma[0]` (`0x2D33EC`) | **Static** `FactoryGamma[6]` (`0x2D03EC`) | **Active** `FactoryGamma[5]` (`0x2D0BEC`) | Delta (`Active - Static`) | Ratio (`Active / Static`) |
|---:|---:|---:|---:|---:|---:|
| `0` | `0` | `0` | `0` | `0` | `1.000×` |
| `32` | `128` | `82` | `66` | `-16` | `0.805×` |
| `64` | `256` | `186` | `165` | `-21` | `0.887×` |
| `128` | `512` | `443` | `414` | `-29` | `0.935×` |
| `256` | `1024` | `978` | `974` | `-4` | `0.996×` |
| `384` | `1536` | `1507` | `1565` | `+58` | `1.039×` |
| `512` | `2048` | `2031` | `2144` | `+113` | `1.056×` |
| `640` | `2560` | `2552` | `2704` | `+152` | `1.060×` |
| `672` | `2688` | `2681` | `2834` | `+153` | `1.057×` |
| `768` | `3072` | `3069` | `3195` | `+126` | `1.041×` |
| `896` | `3584` | `3584` | `3653` | `+69` | `1.019×` |
| `1023` | `4092` | `4092` | `4092` | `0` | `1.000×` |

- **`Static` (`FactoryGamma[6]`)**: Mild near-black shaping below code `256`, then essentially **1:1 linear** from `256` to `1023`.
- **`Active` (`FactoryGamma[5]`)**: A **fixed S-curve** — deepens dark shadows below code `~268` (up to `-19.5%` at code `32`), then lifts midtones and upper-midtones across `288..992`, peaking at **`+6.0%` code value** around `640–672` (roughly a **+13–14% luminance boost** in panel gamma space). That static S-curve is why `Active` looks brighter and punchier immediately when toggled.

---

### 2. The Hardware HDR Block Difference (Leon2S): A `4,000`-Nit Mastering Luminance Clamp

On **Leon2S**, the Novatek HDR hardware pipeline (`0xD0013Fxx`: EOTF → 257-entry TMO LUT `0xD0013F60..6C` → Gain `0xD0013F50` → 3×3 Matrix `0xD0013F18..28`) always runs with Custom EOTF/TMO enabled (`DAT_a8076606 = 1`, set by `SecLibPicture_DrivePeakBrightness` → `FUN_0014e920(1)` → Mailbox `0x7A` + `0x7B`).

When Leon2S applies Static HDR metadata in **`FUN_0036a110`**, it builds a 257-entry Bezier roll-off curve (`FUN_0034a9ec`) from `PanelMaxLum` (`_DAT_a8076608`, configured via Mailbox `0x76` / `SecHalScaler_SetHDRMaxLum`, base `400` nits from `0x27FC08`) and the incoming HDR10 InfoFrame's **`u16Max_MasterLum`** (`_DAT_a80798a8`, Mastering Display Maximum Luminance — note that `u16MaxCLL` is logged but unused in this curve calculation):

```c
// FUN_0036a110 (Leon2S)
if (DAT_a8076606 == 1) {
    uint32_t targetMasterLum = g_HDR_Info.u16Max_MasterLum;
    if ((_DAT_a80775f0 == 0) && (targetMasterLum > 4000)) { // 0xFA0
        targetMasterLum = 4000;
    }
    if (targetMasterLum <= PanelMaxLum) {
        FUN_003694e4(); // Flat 0x400 (1.0x) unity TMO LUT -> no roll-off
    } else {
        FUN_0034a9ec(PanelMaxLum, targetMasterLum, g_usRealTMO); // Bezier roll-off
    }
}
```

Mailbox command **`0xA3`** (`0x375850` → `0x36A9C4`) sets **`_DAT_a80775f0 = (mode != 0) ? 1 : 0`**, and `FUN_0036a110` is the **only** place in Leon2S that reads `_DAT_a80775f0`:

- **`Static` (`_DAT_a80775f0 == 0`)**: Clamps `u16Max_MasterLum` to **`4,000` nits** before selecting the EOTF (`DAT_a80775f9` / `u16HDRGain`) and interpolating the 7-row Bezier TMO anchor table (`0x246B4C`, copied to shared SRAM `0xA803D100` / `0x9F079100`, with ratio rows for `600, 800, 1000, 2000, 3000, 4000, 10000` at `PanelMaxLum = 500`). For `≤ 4,000`-nit mastered signals, Leon2S produces the **exact same TMO LUT** in both Static and Active.
- **`Active` (`_DAT_a80775f0 == 1`)**: Removes the `4,000`-nit clamp, allowing `> 4,000`-nit metadata (e.g., `10,000`-nit mastered sources) to select the `10,000`-nit EOTF (`u8EOTFMode = 0xB`) and interpolate down to Row 6 (`knee_point_x = 30` instead of `150`) so highlights up to `10,000` nits roll off instead of clipping at `4,000` nits.

#### Firmware Quirk Spotted
Mailbox `0xA3` (`0x375850`) updates `_DAT_a80775f0`, but neither sets the Static HDR reapply flag (`DAT_a80775f4 = 1`) nor is `_DAT_a80775f0` checked in `FUN_00369aa8`'s dirty check (`EOTF`, `Max_MasterLum`, `PanelMaxLum`). As a result:
- Toggling `Static` ↔ `Active` in the OSD **immediately** swaps the Leon2M Post-Gamma curve (`FactoryGamma[6]` ↔ `FactoryGamma[5]`).
- The Leon2S `4,000`-nit clamp change only takes effect on the next HDR re-apply (e.g., HDR signal/metadata change or toggling `Peak Brightness`, which triggers Mailbox `0x7B`).

---

### Summary of differences

| Component | `Static` (`0`) | `Active` (`1`) |
|---|---|---|
| **Leon2M Post-Gamma LUT** (`FUN_0014f588` → `0xCF01178C`) | `FactoryGamma[6]` (tracks ~1:1 linear above code 256) | `FactoryGamma[5]` (fixed S-curve: darker near-black, up to `+6.0%` code / `~+13–14%` luminance boost in mid/upper tones) |
| **Leon2S Static HDR Bezier TMO** (`FUN_0036a110`) | Clamps `Max_MasterLum` at **`4,000` nits** | Allows `Max_MasterLum` up to **`10,000` nits** |
| **Real-time histogram / dynamic scene analysis** | None | None |
| **HDR10+ (`ST 2094-40`)** | Independent (triggered only by `0x90848B` metadata) | Independent |
| **T-Con I2C commands** | None | None |

