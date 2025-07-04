**Author:** Hikaru

<table>
	<tr>
		<th>Version</th>
		<th>Release date</th>
		<th>Links</th>
		<th>Download</th>
	<tr>
	<tr>
		<td>v1.2</td>
		<td>2017-09-15</td>
		<td><a href="https://worldofspectrum.org/forums/discussion/comment/921791/#Comment_921791">Forum post</a></td>
		<td>
			<a href="https://zxe.io/depot/software/ZX%20Spectrum/+2A-+3%20Floating%20Bus%20Test%20v1.2%20%282017-09-15%29%28Hikaru%29%5B%21%5D.tap">tap</a>
			<sub><sup>(hosted)</sup></sub> -
			<strike><a href="https://drive.google.com/open?id=0B-KEeni1WXmobnJkVl93YmZHdVU">tap</a></strike>
			<sub><sup>(original URL)</sup></sub>
		</td>
	</tr>
	<tr>
		<td>v1.2</td>
		<td>2017-09-13</td>
		<td><a href="https://worldofspectrum.org/forums/discussion/comment/921625/#Comment_921625">Forum post</a></td>
		<td>
			<a href="https://zxe.io/depot/software/ZX%20Spectrum/+2A-+3%20Floating%20Bus%20Test%20v1.2%20%282017-09-13%29%28Hikaru%29%5B%21%5D.tap">tap</a>
			<sub><sup>(hosted)</sup></sub> -
			<strike><a href="https://drive.google.com/open?id=0B-KEeni1WXmobnJkVl93YmZHdVU">tap</a></strike>
			<sub><sup>(original URL)</sup></sub>
		</td>
	</tr>
</table>

## Description

| 48K   | 128K  | +3    | ULA bus  |
| ----- |------ | ----- | -------- |
| 14338 | 14364 | 14367 | (0x4000) |
| 14339 | 14365 | 14368 | (0x5800) |
| 14340 | 14366 | 14369 | (0x4001) |
| 14341 | 14367 | 14370 | (0x5801) |
| 14342 | 14368 | 14371 |   IDLE   |
| 14343 | 14369 | 14372 |   IDLE   |
| 14344 | 14370 | 14373 |   IDLE   |
| 14345 | 14371 | 14374 |   IDLE   |

During idle cycles the 48K and 128K ULAs will return `FFh` for port reads from unattached ports whereas the +2A and +3 ASIC, when memory paging is enabled, will return the most recently cached value from a display byte (see the above table) or a byte read from or written to contended memory by the Z80, but with bit 0 set in all cases, assuming no Centronics printer is connected. The +2A/+3 floating bytes will appear on all ports following the Centronics port decoding (`0000 ---- ---- --0-`). With paging disabled the +2A/+3 will always return `FFh`.

All timings are relative to the ULA/ASIC asserting the $\overline{\texttt{INTREQ}}$ line.

## Results on real hardware

### 2017-09-15: ZX Spectrum +2A (ES)
 
_Tested by Ricardo Martínez Cantero_

![img](https://zxe.io/depot/testing/ZX%20Spectrum/+2A-+3%20Floating%20Bus%20Test%20v1.2%20%282017-09-15%29%28Hikaru%29%20-%20Testing%20%7B2025-07-04%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%20+2A%20ES%7D.png)