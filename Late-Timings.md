## 48K models

The ULA emits the INT signal one T-state earlier if /RFSH is low during the T-state immediately preceding the one in which the INT signal would normally begin. This causes an unprefixed instruction of 4 T-states, or a prefixed instruction of 8 T-states, that ends 14,338 T-states before the first VRAM pixel, to be immediately followed by the INT response, which then starts 14,337 T-states before the first VRAM pixel.

This was discovered by [Marta Sevillano Mancilla](https://github.com/MartianGirl) (AKA MartianGirl and TheMartian).

Please note that the interaction between the /RFSH line of the Z80 CPU and the ULA may not be the cause of this behavior, but it serves to describe the conditions under which late timings occur on 48K models. Additionally, this behavior is temperature-dependent. Some machines tend to exhibit late timings when cold and shift to early timings as they warm up. 

## 128K models

The ULA emits the INT signal one T-state earlier. This is common on ZX Spectrum +2 (grey) models. Also, ZX Spectrum +128K (toastrack) models can sometimes exhibit this behavior, possibly due to temperature.
