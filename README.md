# Samsung Odyssey G5 OLED (G50SF) — 240 Hz Firmware Reverse-Engineering Findings

Here I'll share some of my findings while reverse-engineering and trying to patch the Odyssey G5 OLED (G50SF) into supporting 240 Hz (or anything higher than the stock 180 Hz).

> [!NOTE]
> **TL;DR:** True **240 Hz (`1,111.4 MHz`) cannot be enabled on the Samsung Odyssey G5 OLED (G50SF) by modifying the Novatek NT68500 scaler firmware alone.**  
> Even after completely unlocking the NT68500 scaler to pass `>180 Hz` in true 1:1 bypass (zero frame skipping verified up to **`183.0 Hz`**), the panel's **`HCF25731A` T-Con** silently blanks the display (no OSD, zero `ERR_DET` / `ReadRErrorStatus` errors) whenever **`Out Dclk > ~841–844 MHz`** or **`Out VTotal < 1600`**.

As a bonus, since I couldn't reach the goal, I deviced to patch the stock OSD shortcuts, so one of the **THREE (!)** fixed shortcuts to open the Source selection menu could be something more useful, because Samsung thought it would be a good idea to leave us with just one customizable shortcut (seriously, who designed this?!).

---

## 1. Hardware & Stock Firmware Overview

| Item | Value |
|---|---|
| **Monitor** | Samsung Odyssey G5 OLED (G50SF, LS27FG500S****, 27" `2560 × 1440` 3rd-gen QD-OLED, stock `180 Hz`) |
| **Stock Scaler Firmware** | `M-F5027GGAA-1002.3[7DE5].img` (`3,656,000` bytes) |
| **Stock SHA-256** | `CCB59CC7185B74ABBBD3D5793F7CC5021CEEE98AE93424A684681F5C56E0B0EA` |
| **Scaler SoC** | **Novatek NT68500** (`Leon2M` main MCU + `Leon2S` DP/eDP sub-MCU + 8051 bootloader) |
| **Panel Interface** | **2-port × 4-lane eDP** (8-bit, `eDP Portnum: 2`) |
| **T-Con FW / Data** | `HCF25731A` / `H27AKANF22208050` |
| **Panel / PBA Cell ID** | `1EQC03LS1F` |

---

## 2. Method

For this project, parts of the stock firmware (officially available for [download from Samsung](https://www.samsung.com/support/model/LS27FG502SCXXK/#downloads) was decompiled and analyzed, with the help of an LLM connected to [Ghidra](https://github.com/nationalsecurityagency/ghidra) via [ghidraMCP](https://github.com/lauriewired/ghidramcp).

The official firmware was compared to the one from the 240 Hz Odyssey G6 G61SD (`M-D6127GGAA-1004.2[2E0C].img`) to check for difference register values, timing tables, and any software limitation that would lock refresh rates greater than 180 Hz. One major difference is that the G61SD drives a **V-by-One 10-bit** panel output, whereas the G50SF driver **2 x 4-lane eDP 8-bit** (yes, it does use FRC for 10-bit).

Also, as an reference for the general system architecture, flashing process and safety guards, the very well documented MSI MPG321URX byte-perfect [FW decompilation by Cainam-git](https://github.com/Cainam-git/MPG321URX-FW-DECOMP) was used. All these three monitors share a very similar architecture.

To inspect logs and interact with the monitor's UART, a USB to 3.3V TTL adapter based on CH340 was used.

---

## 3. Firmware Container (`NVTSC_IMG`) & Ghidra Setup

The `.img` file is a `3,656,000`-byte `NVTSC_IMG` container with a `0x20`-byte file header followed by 10 sections (each with a `0x20`-byte section header: `dst`, `size`, `sum16`, ...):

| Section | File Offset Range | Runtime Base / Mapping | Checksum (`+0x08`) | Contents |
|---|---|---|---|---|
| `[0]–[4]` | `0x000020..0x02CEA0` | 8051 bootloader / banks | Active `Sum16` (`PASS`) | **Protected — never modify** |
| `[5]` | `0x02CEA0..0x21CEC0` | `rt = file - 0x02CEC0` | `0xFFFFFFFF` (disabled) | `Leon2M` code (`SPARC:BE:32:default`) |
| `[6]` | `0x21CEC0..0x347680` | `rt = file - 0x02CEE0` | `0xFFFFFFFF` (disabled) | `Leon2M` data / strings / Panel Struct |
| `[7]` | `0x347680..0x37B780` | `rt = file + 0x9FD18960` | `0x00002E79` (active) | `Leon2S` DP/eDP sub-MCU (`SPARC:BE:32`) |
| `[8]–[9]` | `0x37B780..0x37C940` | Misc / tail | Active `Sum16` (`PASS`) | **Protected — never modify** |

### Ghidra Language & Loading
- **Processor / Language:** `SPARC:BE:32:default`
- Load `Leon2M` from sections `[5]` + `[6]` at base `0x00000000` (data starts at `0x1F0000`).
- Load `Leon2S` from section `[7]` (`0x3476A0..0x37B780`) at `0xA0060000`.

### Checksum, USB Version Checking, and Rollback Rules

1. **Whole-file `Sum16`:** The USB updater checks that `Sum16(0..EOF)` equals both the `[XXXX]` suffix in the filename and `LE16(0x12CED7..0x12CED8)` inside the `CHK` block (`0x12CEC0..0x12CEDF`; stock bytes: `AA 55 77 88 43 48 4B ... E5 7D 00`). You can satisfy `Sum16 == LE16(0x12CED7..8)` using a single padding byte at `0x12CED9`.
2. **Why any higher filename version flashes (`__CompareVersion` @ `rt=0x152CB0`):**
   - The USB updater parses the numeric version from the **USB filename** (`*pUsbVer`, e.g., `1002.4` → `10024`) and compares it against the **running firmware's internal version string** (`M-F5027GGAA-1002.3` at `f=0x28F778`, parsed as `10023`).
   - Exact return values of `__CompareVersion` (`rt=0x152CF4..0x152D20`):
     - `0` when `usb_ver == 0` (`rt=0x152CF8: cmp %o2, 0; be 0x152D20`) → **version check bypassed (force-flash / downgrade)**.
     - `1` when `current_ver < usb_ver` (`rt=0x152D08: cmp %o1, %o2`) → **accepted (newer version)**.
     - `2` when `current_ver >= usb_ver` → **rejected (same or older version)**.
     - `3` on parse error (`CHECK_VERSION_ERROR`).
   - Because we deliberately leave the internal `M-F5027GGAA-1002.3` string untouched in patched builds, the monitor continues reporting `1002.3` internally (`[Com] F/W Version M-F5027GGAA-1002.3` in UART logs). Any filename with a higher version (`1002.4`, `1002.5`, `1002.6`, `1002.7`, etc.) passes `current_ver < usb_ver` (incrementing monotonically also avoids colliding with any cached version).
   - Crucially, the `[XXXX]` checksum in the filename is checked against `Sum16(0..EOF)` and `LE16(0x12CED7..8)`, **not** against the version digits in the filename — which is why stock `M-F5027GGAA-1002.3[7DE5].img` can be rolled back simply by renaming it to `M-F5027GGAA-1002.7[7DE5].img` without modifying a single byte inside the file.
3. **`0000.0` Force-Flash Possibility:**
   - Naming a valid image `M-F5027GGAA-0000.0[XXXX].img` hits the explicit `usb_ver == 0` bypass in `__CompareVersion` (`rt=0x152CF8`), allowing flashing or downgrading regardless of the installed version (the firmware also logs `[USBCop] UPDATE_FORCE. Skip the Version Check` at `rt=0x153C14`).
   - *Note:* The `0000.0` bypass is **verified via disassembly** and was not live-tested on our unit because bumping the minor version (`1002.4` → `1002.5` → `1002.6`) worked cleanly on every flash.

---

## 4. Live UART Debug Process

### Step 1 — Entering the Service Menu
1. In the regular monitor OSD, set **Brightness = `0`** and **Contrast = `0`**.
2. Open the OSD and navigate to **Support → Information** (or keep the regular OSD open).
3. Press and hold the physical Jog button **down/center for ~5 seconds** to open the `Service Function` OSD.
   - *Caution:* Avoid holding **left** on `Panel Ch. No.` inside the Service Menu — it increments a factory service counter.

### Step 2 — `USB PORT` Modes (`SecHalBoard_UsbSwitch` @ `FUN_001448f8`)
In the Service Menu, `USB PORT` multiplexes the rear **`SERVICE`** USB-A port (`D+` / `D-` lines, 3.3V TTL in UART modes):

| `USB PORT` Option | Target / Behavior Observed on G50SF |
|---|---|
| `UPDATE` | Standard USB host mode for FAT32 firmware flashing. **Automatically resets back to `UPDATE` on every power cycle or firmware flash.** |
| `LOG` | **`Leon2M` main UART (`115200 8N1`)** — the **interactive console** where the two-stage unlock password works. |
| `DEBUG` | Outputs **`Leon2S` boot/PHY messages** (`NT68500 Leon2S system compiled under Linux`, `Welcome to User's Command Line Debug`); does **not** accept the `Leon2M` unlock code and ignores `help`/`?`. |
| `SUB UART` | **`Leon2S` runtime DP RX / eDP TX logs (`115200 8N1`)** — prints `DP(0) ModeChange`, `usLINKHtotal/Vtotal/Clk`, `BW = 1E lane = 84`, and `DPTX_SetBrilliantMode`. |
| `DSU` | Routes the LEON2 hardware Debug Support Unit onto `D+`/`D-` (also resets to `UPDATE` on power cycle; did not respond to our serial probe). |
| `FANET` / `FANET LOG` | Samsung factory calibration UART (`9600 8N1`). |
| `Off` | Disables the service port. |

### Step 3 — Connecting to PC & Windows Driver Troubleshooting
1. Connect the monitor's `SERVICE` USB-A port to a 3.3V USB-to-TTL adapter (in `LOG`/`DEBUG`/`SUB UART` mode). In Windows Device Manager it appears under *Other devices* as **`USB2.0-Ser!`** (WCH **CH340/CH341**, `VID_1A86&PID_7523`).
2. **Fixing Windows `Error 31`:** Newer WCH `CH341SER` drivers (**v3.8 / v3.9+, 2023+**) fail to open clone CH340 chips with `Configuring serial port: Error 31: A device attached to the system is not functioning`. Uninstall the newer driver and install **CH341SER v3.5 (2019)**.
3. **Serial settings:** **`115200` baud, `8N1`, Flow control = `None`**.
4. **PuTTY `^E` Answerback quirk:** Stray `0x05` bytes on the serial line trigger PuTTY's default `"PuTTY"` answerback string into menu prompts, causing menus to reject input and loop. Clear **Terminal → Answerback to `^E`** in PuTTY.

### Step 4 — Unlocking UART Input / Writing (`FUN_001e08f0`, bytes at `0x285DB0`)
With `USB PORT` set to **`LOG`** (not `DEBUG`) and a serial terminal connected at `115200 8N1`:
1. Type **`20102011`** (exact 8 digits, no Enter required). `Leon2M` prints each accepted digit (`1 th key is 2` ... `8 th key is 1`) followed by `BINGO!!! MAGICKEY!!!! unlock serial input.` (sets `DAT_a80371ae = 1`).
2. Type **`20089999`** + **Enter** → opens **`[Monitor debug Menu]`**:
   - `1. Formal Menu` (`2`: SEC System State, `3`: Vendor System State / DP RX link & sync state, `9`: `NvramMap`)
   - `2. SecLib Menu` (including `9. T-Con`)
   - `3. SecHal Menu`
   - `4. SecAPP Menu`
   - `5. Custom Menu`
   - `97. Print On/Off`
   - `98. Shell mode` (`help`, `reboot`, `service`, `factory`, `remote`, `panel`, `exit`)
   - `99. Exit Menu`

### Useful Debug Commandsas
- **`98. Shell mode` → `factory`**: Opens the extended Factory OSD showing `TCON FW Ver`, `TCON Data Ver`, `Panel/PBA Cell ID`, temperature, and OLED compensation/ISP/pixel-shift controls.
- **`2. SecLib` → `9. T-Con`**:
  - `9`: `ReadBootStatus`
  - `14`: `GetTconFWVersion` / `GetTconDataVersion`
  - `29` / `30`: Write / Read Control Register (`0xF300`)
  - `40`: Print live status (`AC_DET`, `ERR_DET`, `SDONE`, `BootStatus`, `ModeStatus`, `PowerOnStatus`, `TempSensor`, `ReadRErrorStatus`, `ELVDD`)
  - `46`: Read Status Register (`0xF380`)
  - *(Note: `6. T-Con Flash Dump` is stubbed out in `Leon2M`.)*
- **Avoid `2 → 4 → 2` and `2 → 3 → 9` panel info OSD options:** Both black-screen the monitor and hang the shell until the physical power button is pressed.
- **`97. Print On/Off`:** Avoid enabling `8. tcon` (it floods UART). If logs flood the console, open the regular monitor OSD to pause log output and run `97 → 25` (`clear All save eerpom`). Enable `4. inputTiming` → `1` (`SECLIB_SLOG_D1_LV`) for clean mode-switch diagnostics.

---

## 5. Scaler Reverse-Engineering Findings

### A. Panel Timing Struct (`Row 0 @ 0x2469F8`, `Row 2 @ 0x246A80`)
Stock Row 0 & Row 2 values:
- `dclk_min..dclk_max`: `824,830,000 .. 840,300,000 Hz` (`0x3129E830 .. 0x3215F5E0`)
- `htotal_min / typ / max`: `2864 / 2880 / 2896`
- `vtotal_min / typ / max`: `1600 / 1608 / 6163` (`0x0640 / 0x0648 / 0x1813`)
- `hfreq_max`: `2903` (`290.3 kHz`)
- `vfreq_max`: `1809` (`180.9 Hz`)

In `Display_SetupTiming` (`rt=0x13EC60..0x13ED28`), for native `2560 × 1440` inputs, the scaler always starts `Out HTT = (panel->htotal_min & ~7) + 8 = 2872` and steps by `+8` up to `htotal_max (2896)` until `Dclk > panel->dclk_min (824.83 MHz)`. If `Dclk < dclk_min` or `VTotal < vtotal_min`, it falls back to FRC.

### B. Eight Hardcoded 180.9–182.1 Hz Scaler Gates (`Leon2M`)
Verified 1-to-1 against G61SD (`240 Hz`):
1. **6 × range predicates `cmp reg, 0x53C`** (`(uint16_t)(vfreq - 469) <= 1340` → `46.9–180.9 Hz`; G61SD uses `0x794` = `242.0 Hz`):
   - `rt=0x101EEC` (`f=0x12EDAC`), `rt=0x101F58` (`f=0x12EE18`) — `Output SyncInOutLock`
   - `rt=0x1023B4` (`f=0x12F274`), `rt=0x10251C` (`f=0x12F3DC`) — `SYSAPI_ConfigSystemPostFRCLockMode`
   - `rt=0x1028C8` (`f=0x12F788`), `rt=0x1029EC` (`f=0x12F8AC`) — `SYSAPI_ConfigSystemPostFRCMainBypass`
2. **`rt=0x13C890` (`f=0x169750`, `Check_input_V_lock`)**: `cmp %g1, 0x712` (`181.0 Hz`; G61SD uses `0x96A` = `241.0 Hz`) selecting V-lock register `0x55 = 5` vs fallback `3`.
3. **`rt=0x16F1A8` (`f=0x19C068`)**: `cmp %o2, 0x71D` (`182.1 Hz`; G61SD uses `0x975` = `242.1 Hz`) gating Post-FRC register `0xCF011A8C`.
4. Plus `FUN_0016af64` (`rt=0x13E294..0x13E340` `vtotal_max`/`clk_max`) and `FUN_001bdba0` (`rt=0x190CE4` OOR cap `180 -> 240 Hz`).

### C. Why Adaptive-Sync OFF Always Frame-Skips Above 180 Hz
Callback `0xA8036B7C` (`Sec_APPCustomerFRCControl @ 0x1019E0`) checks `NVRAM[0x35]` (OSD Adaptive-Sync ON/OFF). Whenever Adaptive-Sync is **OFF**, it unconditionally sets `*pEnFrc = 1`, forcing `FRCConfigPostFRC(0, 1800, 1)` (`drv_GetFramerate_forTcon(1)` → `180 Hz` output, `833 MHz`). Only **Adaptive-Sync ON** enables true 1:1 bypass (`drv_GetFramerate_forTcon(0)`).

### D. DPLL0 VCO Gear 1 Ceiling (`940.0 MHz`)
G50SF (`rt=0x1211A0`) hardcodes `0xCF014740[7:6] = 0x40` (Gear 1) and `SetDPLL` (`rt=0x13A4BC`) computes `clk * 0x10000 / 12M` (valid up to `940.0 MHz`). By contrast, G61SD (`f=0x0A68B4`) dynamically switches `0xCF014740` between Gear 0 (`≤470 MHz`), Gear 1 (`470–940 MHz`), and Gear 2 (`940–1870 MHz`). Above `~940 MHz` (e.g. `239 Hz` = `1,045 MHz`), G50SF output tangles.

### E. `Leon2S` eDP TX (`DPTX_SetBrilliantMode @ 0xA0075094..0xA007537C`)
`Leon2S` dynamically computes eDP Transfer Unit (`TU`) size for RBR/HBR1/HBR2/HBR3; its only pixel-clock threshold is `0x2BB` (`699 MHz` per port = `1,398 MHz` total). There is no `420 MHz` or `840 MHz` cap in `Leon2S`, and live `SUB UART` logs confirm eDP stays trained (`no DPTX Training Lost`) above `840 MHz`.

---

## 6. Safely modify & flash builds

All builds followed the Novatek NT68500 safety rules and verification checklist in [MODIFYING.md](MODIFYING.md), adapted from the MSI MPG321URX firmware reverse-engineering project ([Cainam-git/MPG321URX-FW-DECOMP](https://github.com/Cainam-git/MPG321URX-FW-DECOMP/blob/master/docs/MODIFYING.md)), which documents the same NT68500 8051 + dual-LEON2 boot architecture (where breaking the main-loop startup path disables the USB update channel with no built-in recovery).

All builds were derived from stock `1002.3`, kept `0x000000..0x02CEBF` and checksummed sections `[0]–[4]`/`[7]–[9]` untouched (`0` diffs), and passed read-back/disassembly verification:

| Build | SHA-256 | Diffs vs Stock | Purpose & Outcome |
|---|---|---|---|
| `M-F5027GGAA-1002.4[7DE6].img` | — | 30 bytes | Raised Panel Struct Row 0/2 + `FUN_0016af64` + OOR cap (`180→240 Hz`). Enabled `>180 Hz` input, but scaler gates forced FRC frame-skipping + top-edge glitches. |
| `M-F5027GGAA-1002.5[80E7].img` | `F910FFA4DAB68668BC56262D33ECE551AEAD42798E3379ACFE6D9A8489AF25D3` | 47 bytes | Added all 8 scaler gate unlocks (`241–242.1 Hz`). Achieved **true 1:1 bypass (`Output SyncInOutLock : 1`, `Check_input_V_lock = 5`, zero frame skipping) up to `183.0 Hz @ 2880×1600` (`840.9 MHz`)**. |
| `M-F5027GGAA-1002.6[8100].img` | `C5D2088CF33DD3B519762B3A80D9862C0ED509C6DD5CBED959B09A47A4F6D9A8` | 51 bytes | Lowered `vtotal_min` (`1600 → 1464`) in Panel Struct Row 0/2. Proved `HCF25731A` T-Con also rejects `VTotal < 1600` in 1:1 bypass. |
| `M-F5027GGAA-1002.7[7C00].img` | `ADCA6B7FD1EF5826AD3289020AF598EACF8F8DAA2C22648ADA0B025676A2B5F0` | 26 bytes | **Stock `1002.3` timing + OSD QoL mod:** remaps OSD-closed `Right` jog key from duplicate Input Switch to **Picture → Picture Mode**, and patches Service Function 5s Left-hold to reset `Panel Ch. No.` to `0` without wiping `Panel On Time`. |

---

## 7. Hardware Test Matrix

All 1:1 bypass tests below were run with **Adaptive-Sync ON** unless noted:

| Mode / CRU Timing | Out Dclk | Out VTotal | Result | What It Proved |
|---|---|---|---|---|
| `180 Hz @ 2880×1608` (stock) | `833.6 MHz` | `1608` | **Works** (0 skip) | Baseline |
| `182 Hz @ 2880×1608` (`1002.5`) | `840.3 MHz` | `1608` | **Works** (0 skip) | True `>180 Hz` 1:1 bypass works |
| `182.5 Hz @ 2880×1600` (`1002.5`) | `838.6 MHz` | `1600` | **Works** (0 skip) | `VTotal = 1600` works |
| **`183.0 Hz @ 2880×1600`** (`1002.5`) | **`840.9 MHz`** | **`1600`** | **Works** (0 skip) | **Max achieved** (`HFreq = 292.8 kHz`) |
| `183.0 Hz @ 2880×1608` (`1002.5`) | `845.0 MHz` | `1608` | **Black** (no OSD) | `SUB UART`: eDP trained (`422` MHz/port), no `Training Lost` |
| `185.0 Hz @ 2880×1608` (`1002.5`) | `855.8 MHz` | `1608` | **Black** (no OSD) | T-Con `ERR_DET=0`, `ReadRErrorStatus=00 00 00 00`, `ELVDD OK` |
| `180.0 Hz @ 2880×1660` (`1002.5`) | `858.2 MHz` | `1660` | **Black** (no OSD) | **Cliff is `Dclk > ~841–844 MHz`, NOT `VFreq > 182 Hz`** |
| `185.0 Hz @ 2880×1560` (`1002.6`) | `830.3 MHz` | `1560` | **Black** | Fails despite `Dclk < 833 MHz` and `HFreq = 289.2 kHz` |
| `183.0 Hz @ 2880×1580` (`1002.6`) | `830.3 MHz` | `1580` | **Black** | **T-Con requires `VTotal ≥ 1600`** (OLED V-blank sensing window) |
| `180.0 Hz @ 2880×1560` (`1002.6`) | `812.6 MHz` | `1560→1608` | **Works** (FRC) | Fell below `dclk_min (824.83M)`, triggered `FRCConfigPostFRC(1800)` |
| `190.0 Hz @ 2720×1600` (`1002.6`) | `~873 MHz` | `1600` | **Black** | Scaler stretches `Out HTT` back to `2872` (`htotal_min = 2864`) |
| `200–210 Hz` (Adaptive-Sync **OFF**) | `833 MHz` | `1608` | **Skips frames** | `Sec_APPCustomerFRCControl` forces `180 Hz` FRC |
| `239 Hz` (Adaptive-Sync **OFF**) | `1,045 MHz` | `1608` | **Tangled** (cold boot) | Exceeds DPLL0 Gear 1 `940 MHz` ceiling |

---

## 8. Bonus: Practical OSD Mod (`1002.7`): Right-Key Picture Mode Shortcut & `Panel Ch. No.` Reset

Even without 240 Hz, the `Leon2M` disassembly enables clean, zero-new-code quality-of-life mods that strictly obey [MODIFYING.md](MODIFYING.md).

### A. Remapping the Redundant `Right` Jog Shortcut to Picture Mode
In stock firmware, three separate shortcuts open the Input Switch menu (`0x1F3044`): `Left` (OSD closed), `Right` (OSD closed), and `Center → Left` (`QuickMenu[2]` @ `0x1DEC40`).

The OSD key dispatcher (`rt=0x1F8114`) indexes a 2D function-pointer table `KeyActionTable[state][5]` at `rt=0x002C5438` (`f=0x2F2318`), with keys `[0]=Left, [1]=Down, [2]=Up, [3]=Center, [4]=Right`. In `State 0` (OSD closed, plus idle/banner states `13, 15, 21`):
- `key[0]` (`Left`) calls `0x1E74B0` → tail-calls `0x1F3044` (Input Switch).
- `key[4]` (`Right`) calls `0x1E74C0` → an identical 4-instruction stub that also tail-calls `0x1F3044`.

Replacing the 4 instructions of `0x1E74C0..0x1E74CC` (`f=0x214380..0x21438F`) in-place:
```asm
; Stock 0x1E74C0 (Right, OSD closed -> Input Switch):
0x1E74C0: or   %o7, %g0, %g1
0x1E74C4: call 0x1F3044
0x1E74C8: or   %g1, %g0, %o7
0x1E74CC: nop

; Patched 0x1E74C0 (Right, OSD closed -> Main Menu -> Picture -> Picture Mode):
0x1E74C0: sethi 0xA803A800, %g1     ; 03 2A 00 EA
0x1E74C4: mov   0x5, %o0            ; 90 10 20 05  (0x05 = MAGICBRIGHT / Picture Mode)
0x1E74C8: ba    0x1E7DF8            ; 10 80 02 4C  (tail-jump, preserves %o7)
0x1E74CC: stb   %o0, [%g1+0x37E]    ; D0 28 63 7E  (gCurrentItem = 5, delay slot)
```
- **How it works:** `0x1E7DF8` switches on `gCurrentItem == 5` → `0x1E7E50`, sets `gOsdMenuState = 3`, and calls `0x1E7038(2, 5)`, which initializes the Main Menu OSD window, enables the OSD layer (`0x1FBDA8`), and focuses directly on **Picture → Picture Mode**. In HDR mode (where row 0 is `HDR_PICTUREMODE = 0x69`), `0x1FD280(5)` falls back to row `0` and `0x1E4A94` refreshes `gCurrentItem` from row `0`, so it lands cleanly on **HDR Picture Mode** as well.
- **Safety & No-Signal behavior:** `Left` (`0x1E74B0`) remains Input Switch, `Center → Right` still uses the OSD Custom Key setting (`UserData[0x29]`), and in No-Signal `0x189130` routes `Right` directly to `0x1F29B8` (Input Switch) without calling `0x1E74C0`.

### B. Resetting `Panel Ch. No.` to `0` Without Wiping Factory Data
In the Service Function menu, holding `Left` for ~5 seconds runs `0x1FB85C`, which is Samsung's technician "Panel Replaced" shortcut: it increments `Panel Ch. No.` (`FactoryData[0x10]`, NVRAM `0x0120`) and calls `0x1D8A80(0x0F, 1)` to zero `Panel On Time`. `Panel Ch. No.` is purely a warranty counter (nothing in timing, T-Con, PQ, or pixel refresh reads it). Do **not** run `SecLib → Factory → 15. SecLibUserData_InitFactoryData()`, as it overwrites all `0x86` bytes of `ADDR_OF_SEC_FACTORY_DATA`.

Two in-place 4-byte patches in `0x1FB85C` turn the 5-second Left-hold into a clean `Panel Ch. No. → 0` reset:
- `rt=0x1FB86C` (`f=0x22874C`): `add %o2, 0x1, %o1` (`92 02 A0 01`) → `mov 0x0, %o1` (`92 10 20 00`) — stores `0` instead of incrementing.
- `rt=0x1FB878` (`f=0x228758`): `call 0x1D8A80` (`7F FF 74 82`) → `nop` (`01 00 00 00`) — skips resetting `Panel On Time` (`id = 0x0F`), while `0x1FB884` still calls `0x1D8A80(0x10, 0)` to save `Panel Ch. No. = 0` to NVRAM.

---

## 9. Notes for Future Researchers

1. **Why 240 Hz requires T-Con work:** The `HCF25731A` T-Con silently blanks whenever `Out Dclk > ~841–844 MHz` or `Out VTotal < 1600`. Achieving `2880 × 1608 @ 240 Hz` (`1,111.4 MHz`) requires:
   - **T-Con:** Dumping and reversing the `HCF25731A` SPI flash externally (using an SPI clip/programmer on the T-Con PCB) or sourcing a 240 Hz 2-port eDP T-Con firmware/data image.
   - **Scaler (`Leon2M`):** Implementing G61SD-style dynamic DPLL0 Gear 1/Gear 2 switching (`0xCF014740`, `>940 MHz`), plus optionally patching `Sec_APPCustomerFRCControl` (`0x1019E0`) so Adaptive-Sync OFF does not force `180 Hz` FRC.
2. **Untested minor scaler experiment (`~195–199 Hz` theoretical):** Lowering `Panel Struct` `htotal_min` (`2864 → ~2640`) + `dclk_min` while keeping `vtotal_min = 1600`. Only works if the `HCF25731A` T-Con tolerates narrower horizontal blanking and `HFreq > 293 kHz` (still nowhere near `240 Hz`), and carries a risk of black-screening all PC inputs until you roll back via USB using the No-Signal / Freerun OSD (`htotal_typ = 2880`).
3. **Clean USB Rollback:**
   - **Back to Stock (`1002.3`):** Copy `M-F5027GGAA-1002.3[7DE5].img` to a FAT32 USB drive and rename it to `M-F5027GGAA-1002.7[7DE5].img` (or any minor `.X` higher than the currently flashed version).
   - **Back to `1002.5` (keeps `vtotal_min = 1600` + `183.0 Hz @ 2880×1600`):** Rename `M-F5027GGAA-1002.5[80E7].img` to `M-F5027GGAA-1002.7[80E7].img`.
