![img](https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Issue%202%20Test%20%282023-06-09%29%28Weiv%29.gif)

**Author:** Weiv  
**Release date:** 2023-06-09  
**Links:** [Discord post](https://discord.com/channels/654774470652723220/689220116801650811/1116682610215759922)  
**Download:**
[tap](https://zxe.io/depot/software/ZX%20Spectrum/Issue%202%20Test%20%282023-06-09%29%28Weiv%29%5B%21%5D.tap)
<sub><sup>(hosted)</sup></sub> -
[tap](https://cdn.discordapp.com/attachments/689220116801650811/1116682609867620363/issue2test.tap)
<sub><sup>(Discord post)</sup></sub>

## Description

This test shows the difference between Issue 2 and Issue 3 versions of Spectrum 48 and the need for this option in emulators. It sets the state of the input bit `EAR = 1`  by outputting to the output `EAR = 0` and `MIC = 1` bits. On Issue 3, in this case, the input `EAR` bit will be `0`, and the program, directly checking the state of port `FEh` for the given values, will not work on Issue 3, but only on Issue 2 -  you can control the position of the X character by pressing any of the outer buttons of the semi-rows (for example, 1-2), but only on Issue 2.

## Results on real hardware

[_Tested by ZXGuesser_](https://discord.com/channels/654774470652723220/689220116801650811/1116777284318273658)

* **ZX Spectrum 48K (Issue 2, CPU Zilog Z8400APS, ULA 5C112E):** The user can move the `X`.
* **ZX Spectrum 48K (Issue 6A, CPU SGS Z8400AB1):** The user cannot move the `X`.
