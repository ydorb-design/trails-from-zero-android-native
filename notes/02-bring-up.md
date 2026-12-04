# 02: Bring-up on the AYN Thor (2026-12-03 and 2026-12-04)

Test app `dev.nxnative.android.peanutstest` (`-PnxPackEngine=fake`), pack built on Linux. AYN Thor: Snapdragon 8 Gen 2 (Adreno 740), Android 13.

## Crash 1: not enough heap

- `SetHeapSize OOM: req 0xc9400000 > cap 0x8000000`, then the game aborted at `main+0x1fe8dc` in `nninitStartup`.
- The survey's layout left 128 MB for the heap; the game asks for 3.15 GB.
- Fix in `game.tsv`: `mem_alias 0x50000000` (was `0x118000000`), which leaves 3.25 GB. The total, `mem_reserve 0x140000000`, stays.

## Crash 2: the wrong physical device

- `CRASH sig=11 pc=0`, return address `libnxhost.so+0x3e45ac` = `guest_vkCreateSwapchainKHR`, `vka_guest.c:309`.
- The game makes two Vulkan instances and devices. The host kept only the last physical device. Likely the game had destroyed that instance; the log has no destroy line to prove it.
- Fix in shared code, `dm/gfx/vk_android/vka_guest.c`: remember the physical device of each device. Hades uses this code too.

## Runs after the fixes

| Game | Driver | Peanuts (plus the fix) | Length | Result |
|---|---|---|---|---|
| Trails from Zero | Turnip Gen8 V39-patched | `9a70c629` | about 10 min | 60 fps (p50 16.62 ms), no crash |
| Trails from Zero | Qualcomm system driver (build 69e13475cb) | `abd711af` (0.1.11) | about 5 min | 60 fps, no crash |
| Trails from Zero | Turnip | `abd711af` (0.1.11) | about 1 min | 60 fps, no crash |
| Hades | Turnip | `abd711af` (0.1.11) | about 5 min | 60 fps, no crash, Home and back fine |

## Not tested

Battles and Home and back in Trails from Zero, Hades on the system driver, frame-rate caps and game speed, memory peak.
