# 01: Survey (2026-12-03)

Base game v0 plus update v458752, imported into one `.nup`. Survey with `build_ipa_from_nsp.py --survey-only` on Linux.

## Code

| Module | What | Build ID | text / ro / data (MB) |
|---|---|---|---|
| `main` | the game | `98e40ed2f1636e1012850145fda41100` | 5.2 / 1.0 / 0.2 |
| `subsdk0` | NVIDIA's Vulkan (not loaded) | `0e912411b2ba45dde06c329df5cd0f24` | 38.0 / 10.1 / 3.7 |
| `subsdk1` | NVIDIA's OpenGL (not loaded) | `1c2c6f29c146dafda9274fbed19b53cb` | 38.7 / 10.5 / 3.9 |
| `subsdk2` | NintendoSDK_movie | `f8d104d0506dd81b8ded236fe0f9e9f2` | 3.4 / 1.8 / 0.2 |
| `sdk` | nnSdk | `7c061c742df3aab3f0d5522ea5cb89a2` | 6.6 / 4.8 / 0.3 |

- SDK 22.2.8. System resource 16 MB.
- RomFS: 36,579 files, 3.08 GB, 23,284 of them `.opus`.

## Graphics

- The survey says `main` imports no graphics API. It imports `vkGetInstanceProcAddr` and looks up every other Vulkan function through it, so the survey misses it.
- `main` contains DXVK 1.9.1, which turns Direct3D 11 into Vulkan.
- `pcshader/` holds DXBC shaders that DXVK turns into SPIR-V at run time. `p4shader/` and `p5shader/` look like leftover console shaders.
- So the profile uses `guest_vulkan`, as Hades does. No shader split and no shader library.
