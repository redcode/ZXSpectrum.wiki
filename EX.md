**Author:** Woodmass, Mark  
**Release date:** 2009-05-23 <sup>_(unreleased, provided by the author)_</sup>  
**Links:** [Discord post](https://discord.com/channels/654774470652723220/689220116801650811/959883808465895484)  
**Download:**
[tap](https://zxe.io/depot/software/ZX%20Spectrum/EX%20%282009-05-23%29%28Woodmass%2C%20Mark%29%5B%21%5D.tap)
<sub><sup>(hosted)</sup></sub> -
[zip](https://cdn.discordapp.com/attachments/689220116801650811/959883808281333810/EX.zip)
<sub><sup>(Discord post)</sup></sub>

## Description

Puts the SP at `3FFFh` and `7FFFh` so contention affects the results differently depending on memory write order of <code>ex&nbsp;(sp),{hl|iy}</code>.

## Expected Results

![img](https://zxe.io/depot/software/ZX%20Spectrum/screenshots/EX%20%282009-05-23%29%28Woodmass%2C%20Mark%29.gif)

## Results on real hardware

### ZX Spectrum 48K

[_Tested by Richard Chandler_](https://discord.com/channels/654774470652723220/689220116801650811/1104380308759003216)

Loaded with DivMMC:  
![img](https://zxe.io/depot/testing/ZX%20Spectrum/EX%20%282009-05-23%29%28Woodmass,%20Mark%29%20-%20Testing%20%7B2023-05-06%7D%7BChandler,%20Richard%7D%7BZX%20Spectrum%2048K%7D%20loaded%20with%20DivMMC.jpg)

Loaded with audio:  
![img](https://zxe.io/depot/testing/ZX%20Spectrum/EX%20%282009-05-23%29%28Woodmass,%20Mark%29%20-%20Testing%20%7B2023-05-06%7D%7BChandler,%20Richard%7D%7BZX%20Spectrum%2048K%7D.jpg)
