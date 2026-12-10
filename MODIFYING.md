# Modifying Samsung Odyssey G5 OLED (G50SF) Firmware

*Adapted from the Novatek NT68500 safety guide in [Cainam-git/MPG321URX-FW-DECOMP](https://github.com/Cainam-git/MPG321URX-FW-DECOMP) for the Samsung Odyssey G5 OLED (G50SF).*

A mistake in a modified firmware can make the monitor unusable, and in the worst case the monitor can no longer receive a new firmware over USB. This guide explains why, which changes are safe on the G50SF (`Novatek NT68500`), and how to build and verify a modified `.img` step by step.

## Why some mistakes cannot be undone

New firmware reaches the monitor through a FAT32 USB drive plugged into the rear **`SERVICE`** USB-A port (**Support → Software Update** in the OSD, with `USB PORT` set to `UPDATE`). That update path only works while the monitor boots normally:

1. The helper processor (8051) starts first and starts the main processor (`Leon2M`) and sub-processor (`Leon2S`).
2. `Leon2M` runs its start-up code, initializes hardware/OSD, and enters its main loop.
3. Only the main loop drives the OSD and triggers the USB update routine (`__CompareVersion` / USB copier).
4. If `Leon2M` hangs or crashes **before reaching its main loop**, the OSD and USB update path never come up.

There is no blind hardware button combo or secondary fallback slot to recover from a boot failure — recovering a monitor whose `Leon2M` never reaches its main loop requires writing the SPI flash externally with a hardware flash programmer.

A change that only affects the main loop (for example, OSD key handling or display timing selection) is far safer: even if the PC video output goes black, disconnecting the video cable lets the monitor boot into its No-Signal / Freerun OSD so you can flash stock firmware back via USB.

## Rules for safe changes

These rules apply to in-place binary patches on the stock G50SF firmware (`M-F5027GGAA-1002.3[7DE5].img`):

| Rule | Why |
|---|---|
| **Change existing values/instructions in place.** Modify constants, table entries, or instructions inside functions whose behavior is fully understood, at their original location. | Surrounding code and layout stay intact, and the exact effect can be verified by side-by-side disassembly. |
| **Never add code.** No new code in unused areas of the file, no code caves, no hooks. | Added code requires extra jumps and risks corrupting unmapped or checksummed regions. |
| **Stay off the start-up path.** Leave functions that run before the main loop unchanged, unless the change provably gives the same result during start-up. | A fault during start-up takes down the USB update path (see above). |
| **Keep the no-signal behaviour.** When a changed function can run without a video signal, its result with no input connected must stay identical to stock. | Ensures you can always unplug video cables, open the OSD, and flash back to stock. |
| **Never touch the boot loader or checksummed sections.** Keep the `NVTSC_IMG` file header (`0x000000..0x00001F`), 8051 bootloader/banks (`Sections [0]–[4]`, `0x000020..0x02CE9F`), `Leon2M` reset/startup vectors (`0x02CEC0..0x02DFFF`), `Leon2S` (`Section [7]`, `0x347680..0x37B77F`), and tail sections (`[8]–[9]`, `0x37B780..0x37C93F`) byte-identical unless deliberately updating their section checksums. | Sections `[0]–[4]` and `[7]–[9]` have active per-section checksums, and `[0]–[4]` control how the monitor boots. |
| **Use CPU runtime addresses for branches.** Compute SPARC branch/call displacements from runtime addresses, not file offsets:<br>• `Leon2M` Section `[5]` (`0x02CEC0..0x21CEBF`): `rt = file - 0x02CEC0`<br>• `Leon2M` Section `[6]` (`0x21CEE0..0x34767F`): `rt = file - 0x02CEE0`<br>• `Leon2S` Section `[7]` (`0x3476A0..0x37B77F`): `rt = file + 0x9FD18960` | A branch computed from file offsets jumps to the wrong address. |
| **Do not cross processor address spaces.** | `Leon2M`, `Leon2S`, and the 8051 have separate address maps. |
| **Never cross-flash other models.** | For example, Odyssey G6 (`M-D6127GGAA`) uses **Vx1 10-bit** panel output, whereas G50SF (`M-F5027GGAA`) uses **2-port × 4-lane eDP 8-bit**. |

## Building a modified file

Work through every step for every build:

1. **Start from the official stock file.** Use an unmodified copy of `M-F5027GGAA-1002.3[7DE5].img` and verify:
   - Size: **`3,656,000` bytes**
   - SHA-256: **`CCB59CC7185B74ABBBD3D5793F7CC5021CEEE98AE93424A684681F5C56E0B0EA`**
2. **Check before changing.** Assert that every byte you are about to modify matches its expected stock value (including the `CHK` bytes `E5 7D 00` at `0x12CED7..0x12CED9`).
3. **Update the `CHK` block and whole-file checksum.**
   - Solve `S` (`0x0000..0xFFFF`) and the single padding byte at `0x12CED9` (`0x00..0xFF`) so that `LE16(0x12CED7..0x12CED8) == Sum16(0..EOF) == S`.
   - Leave the internal version string `M-F5027GGAA-1002.3` (`f=0x28F778`) untouched so future updates and stock rollbacks remain accepted.
4. **Compare the whole file.** Diff stock against the output byte-by-byte; only the exact planned instruction/data bytes and `0x12CED7..0x12CED9` may differ.
5. **Check the protected areas.** Confirm `0x000000..0x02DFFF` (header, 8051 bootloader/banks, `Leon2M` startup vectors), `0x28F770..0x28F79F` (internal version string), and all active-checksum `NVTSC_IMG` sections (`[0]–[4]`, `[7]–[9]`) have `0` diffs and passing section checksums.
6. **Read back and disassemble.** Disassemble every modified site from both stock and patched files. Verify that only the intended instructions changed, every branch/call target resolves to the exact CPU runtime address, and delay slots are valid.
7. **Name the file.** Samsung's USB updater expects `M-F5027GGAA-1002.X[XXXX].img`, where:
   - `XXXX` is `Sum16(0..EOF)` in uppercase 4-digit hex (matching `LE16(0x12CED7..8)`).
   - `1002.X` is higher than the running firmware's internal version (`1002.3`, e.g. `1002.4`, `1002.5`, `1002.7`).
8. **Run an independent verification pass.** Re-run steps 1–7 from the two `.img` files alone using a separate verification script before flashing.

## Flashing and recovery

- **USB port mode:** Ensure `USB PORT` in the Service Menu is set to `UPDATE` (it resets to `UPDATE` automatically after a power cycle).
- **Never interrupt power while flashing.** Power loss mid-write leaves the SPI flash partially written with no recovery path.
- **Rolling back to stock `1002.3`:** Keep an unmodified copy of `M-F5027GGAA-1002.3[7DE5].img` on hand. Because `__CompareVersion` (`rt=0x152CB0`) compares the USB filename version against the internal `1002.3` string and checks `[XXXX]` only against `Sum16(0..EOF)` / `LE16(0x12CED7..8)`, you can roll back cleanly by copying stock `1002.3` to the USB drive and renaming it to a higher minor version such as `M-F5027GGAA-1002.8[7DE5].img` (no bytes inside the file need to change).
  - *(Disassembly at `rt=0x152CF8` also shows that naming a valid image `M-F5027GGAA-0000.0[XXXX].img` bypasses the version check, though this was not live-tested on our unit.)*
- **If a video timing patch gives a black screen:** Unplug all DisplayPort/HDMI cables, power-cycle the monitor so it enters No-Signal / Freerun mode, and flash stock via USB.

## Examples in this repository

See [G50SF-240Hz-RE-Findings.md](G50SF-240Hz-RE-Findings.md) for full details of builds verified against these rules:
- `M-F5027GGAA-1002.5[80E7].img` (47-byte diff): Unlocked scaler `180 Hz` gates and Panel Struct limits (`183.0 Hz @ 2880×1600` zero-frame-skip verified).
- `M-F5027GGAA-1002.7[7C00].img` (26-byte diff): Stock `1002.3` timing with the OSD-closed `Right` jog key remapped from duplicate Input Switch to **Picture → Picture Mode** (`0x1E74C0..0x1E74CC`) and Service Function 5-second Left-hold patched to reset `Panel Ch. No.` to `0` (`0x1FB86C`, `0x1FB878`).
