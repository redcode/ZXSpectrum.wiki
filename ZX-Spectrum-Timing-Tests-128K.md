**Author:** Butler, Richard; Butler, Tim  
**Release date:** 2015-03-30  
**Links:**
[Website](https://www.zxspectrum4.net/op_timing.php),
[Download page](https://web.archive.org/web/20160605155338/http://www.zxspectrum4.net/downloads/timing_tests/)  
**Download:**
[szx](https://zxe.io/depot/software/ZX%20Spectrum/ZX%20Spectrum%20Timing%20Tests%20-%20128K%20v1.0%20%282015-03-30%29%28Butler%2C%20Richard%3B%20Butler%2C%20Tim%29%5B%21%5D.szx),
[wav](https://zxe.io/depot/software/ZX%20Spectrum/ZX%20Spectrum%20Timing%20Tests%20-%20128K%20v1.0%20%282015-03-30%29%28Butler%2C%20Richard%3B%20Butler%2C%20Tim%29%5B%21%5D.wav)
<sub><sup>(hosted)</sup></sub> -
[szx](https://web.archive.org/web/20171130113325id_/http://www.zxspectrum4.net:80/downloads/timing_tests/Timing_Tests-128k_v1.0.szx),
[wav](https://web.archive.org/web/20180704172648id_/http://www.zxspectrum4.net:80/downloads/timing_tests/Timing_Tests-128k_v1.0.wav)
<sub><sup>(original URL)</sup></sub>

## Description

## Expected results

> [!NOTE]
> This test was likely written on a ZX Spectrum +2, a model that, unlike the ZX Spectrum + 128K (Toastrack), typically has late timings. This explains why it fails with early timings.
>
> The errors shown in the early timings screenshot are normal and consistent with those observed on real hardware in Toastrack models with early timings.

<table>
	<tr>
		<td>Early timings</td>
		<td>Late timings</td>
	</tr>
	<tr>
		<td valign="top"><img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/ZX%20Spectrum%20Timing%20Tests%20-%20128K%20v1.0%20%282015-03-30%29%28Butler%2C%20Richard%3B%20Butler%2C%20Tim%29%20-%20Early%20Timings.gif"></td>
		<td valign="top"><img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/ZX%20Spectrum%20Timing%20Tests%20-%20128K%20v1.0%20%282015-03-30%29%28Butler%2C%20Richard%3B%20Butler%2C%20Tim%29%20-%20Late%20Timings.gif"></td>
	</tr>
</table>

## Results on real hardware

### ZX Spectrum + 128K (Issue 6K, CPU SGS Z4800AB1/8406, ULA 7K010E5)

_Tested by Brendon Alford_

```
Timing Tests Failed (48K Mode):
Test 4 (Contended) R=6 loop=174 sp=23305
Test 17 (Contended) R=22 loop=203 sp=23335
Test 18 (Contended) R=22 loop=203 sp=23335
Test 26 (Contended) R=75 loop=147 sp=23345
Test 33 (Contended) R=119 loop=196 sp=23315
```

### ZX Spectrum + 128K (Issue 6U, CPU Zilog Z8400APS/8609, ULA 7K010E5)

_Tested by Brendon Alford_

```
Timing Tests Failed (48K Mode):
Test 4 (Contended) R=6 loop=174 sp=23305
Test 17 (Contended) R=22 loop=203 sp=23335
Test 18 (Contended) R=22 loop=203 sp=23335
Test 26 (Contended) R=75 loop=147 sp=23345
Test 33 (Contended) R=119 loop=196 sp=23315
```

### ZX Spectrum + 128K (ES, Version 2-1, CPU GSS Z8400APS/8511, ULA 7K010E5) 

_Tested by Marta Sevillano Mancilla_

```
Timing Tests Failed (48K Mode):
Test 4 (Contended) R=6 loop=174 sp=23305
Test 17 (Contended) R=22 sp=23335
Test 18 (Contended) R=22 sp=23335
Test 26 (Contended) R=75 sp=23345
Test 33 (Contended) R=119 sp=23315
```

### ZX Spectrum +2 (0500 Iss 3, CPU Zilog Z8400APS/8622, ULA Amstrad 40056)

_Tested by Brendon Alford_

```
Timing Tests Failed (48K Mode): None
```

### ZX Spectrum +2 (ES, Z70500 Iss 3, CPU Zilog Z8400APS/8622)

_Tested by Marta Sevillano Mancilla_

```
Timing Tests Failed (48K Mode): None
```

### ZX Spectrum +2 (ES)

[_Tested by Víctor Iborra_](https://discord.com/channels/654774470652723220/689220116801650811/1126131298436657182)

```
Timing Tests Failed (48K Mode): None
```
