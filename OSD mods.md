## Practical OSD Mod: Right-Key Picture Mode Shortcut & `Panel Ch. No.` Reset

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
