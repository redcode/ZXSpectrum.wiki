**Author:** Rak, Patrik  
**License:** GPL

<table>
	<tr>
		<th>Version</th>
		<th>Release date</th>
		<th>Links</th>
		<th>Download</th>
	<tr>
	<tr>
		<td>v0.3</td>
		<td>2013-12-09</td>
		<td><a href="https://worldofspectrum.org/forums/discussion/comment/757503/#Comment_757503">Forum post</a></td>
		<td>
			<a href="https://zxe.io/depot/software/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%5B%21%5D.zip">zip</a>
			<sub><sup>(hosted)</sup></sub> -
			<a href="http://zxds.raxoft.cz/taps/misc/timingtest-0.3.zip">zip</a>
			<sub><sup>(original URL)</sup></sub>
		</td>
	</tr>
	<tr>
		<td>v0.2</td>
		<td>2007-09-25</td>
		<td>
			<a href="https://worldofspectrum.org/forums/discussion/comment/214825/#Comment_214825">Forum post 1</a>,
			<a href="https://worldofspectrum.org/forums/discussion/comment/215794/#Comment_215794">Forum post 2</a>
		</td>
		<td>
			<a href="https://zxe.io/depot/software/ZX%20Spectrum/Timing%20Test%20v0.2%20%282007-09-25%29%28Rak%2C%20Patrik%29%5B%21%5D.zip">zip</a>
			<sub><sup>(hosted)</sup></sub> -
			<a href="http://zxds.raxoft.cz/taps/misc/timingtest-0.2.zip">zip</a>
			<sub><sup>(original URL)</sup></sub>
		</td>
	</tr>
</table>

## Description

## Expected results

### v0.3

<table>
	<tr><th colspan="2" rowspan="2">ZX Spectrum 48K</th></tr><tr></tr>
	<tr>
		<td align="center" valign="top">Frame duration</td>
		<td align="center">0: contended NOP</td>
	</tr>
	<tr>
		<td align="center" valign="top">
			Early and late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%2048K%20Early%20Timings%20-%20Frame%20Duration.gif">
		</td>
		<td align="center">
			Early timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%2048K%20Early%20Timings%20-%200%20-%20Contended%20NOP.gif"><br>
			Late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%2048K%20Late%20Timings%20-%200%20-%20Contended%20NOP.gif">
		</td>
	</tr>
	<tr>
		<td align="center" valign="top">1: snow effect NOP</td>
		<td align="center" valign="top">2: IN #00FE IO</td>
	</tr>
	<tr>
		<td align="center" valign="top">
			Early timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%2048K%20Early%20Timings%20-%201%20-%20Snow%20Effect%20NOP.gif"><br>
			Late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%2048K%20Late%20Timings%20-%201%20-%20Snow%20Effect%20NOP.gif">
		</td>
		<td align="center" valign="top">
			Early timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%2048K%20Early%20Timings%20-%202%20-%20IN%20%2300FE%20IO.gif"><br>
			Late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%2048K%20Late%20Timings%20-%202%20-%20IN%20%2300FE%20IO.gif">
		</td>
	</tr>
	<tr>
		<td align="center" valign="top">3: IN #00FF IO</td>
		<td align="center" valign="top">4: IN #7FFE IO</td>
	</tr>
	<tr>
		<td align="center" valign="top">
			Early and late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%2048K%20-%203%20-%20IN%20%2300FF%20IO.gif">
		</td>
		<td align="center" valign="top">
			Early timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%2048K%20Early%20Timings%20-%204%20-%20IN%20%237FFE%20IO.gif"><br>
			Late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%2048K%20Late%20Timings%20-%204%20-%20IN%20%237FFE%20IO.gif">
		</td>
	</tr>
	<tr>
		<td align="center" valign="top">5: IN #7FFF IO</td>
		<td align="center" valign="top">6: IN #FFFE IO</td>
	</tr>
	<tr>
		<td align="center" valign="top">
			Early timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%2048K%20Early%20Timings%20-%205%20-%20IN%20%237FFF%20IO.gif"><br>
			Late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%2048K%20Late%20Timings%20-%205%20-%20IN%20%237FFF%20IO.gif">
		</td>
		<td align="center" valign="top">
			Early timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%2048K%20Early%20Timings%20-%206%20-%20IN%20%23FFFE%20IO.gif"><br>
			Late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%2048K%20Late%20Timings%20-%206%20-%20IN%20%23FFFE%20IO.gif">
		</td>
	</tr>
	<tr>
		<td align="center" valign="top">7: IN #FFFF IO</td>
		<td align="center" valign="top">8: 128k page RET</td>
	</tr>
	<tr>
		<td align="center" valign="top">
			Early and late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%2048K%20-%207%20-%20IN%20%23FFFF%20IO.gif">
		</td>
		<td align="center" valign="top">
			Early and late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%2048K%20-%208%20-%20128K%20Page%20RET.gif">
		</td>
	</tr>
	<tr><th colspan="2" rowspan="2">ZX Spectrum + 128K / +2 (any mode)</th></tr><tr></tr>
	<tr>
		<td align="center" valign="top">Frame duration</td>
		<td align="center" valign="top">0: contended NOP</td>
	</tr>
	<tr>
		<td align="center" valign="top">
			Early and late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20128K%20-%20Frame%20Duration.gif">
		</td>
		<td align="center" valign="top">
			Early timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20128K%20Early%20Timings%20-%200%20-%20Contended%20NOP.gif"><br>
			Late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20128K%20Late%20Timings%20-%200%20-%20Contended%20NOP.gif"><br>
		</td>
	</tr>
	<tr>
		<td align="center" valign="top">1: snow effect NOP</td>
		<td align="center" valign="top">2: IN #00FE IO</td>
	</tr>
	<tr>
		<td align="center" valign="top">
			Early timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20128K%20Early%20Timings%20-%201%20-%20Snow%20Effect%20NOP.gif"><br>
			Late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20128K%20Late%20Timings%20-%201%20-%20Snow%20Effect%20NOP.gif">
		</td>
		<td align="center" valign="top">
			Early timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20128K%20Early%20Timings%20-%202%20-%20IN%20%2300FE%20IO.gif"><br>
			Late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20128K%20Late%20Timings%20-%202%20-%20IN%20%2300FE%20IO.gif">
		</td>
	</tr>
	<tr>
		<td align="center" valign="top">3: IN #00FF IO</td>
		<td align="center" valign="top">4: IN #7FFE IO</td>
	</tr>
	<tr>
		<td align="center" valign="top">
			Early and late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20128K%20-%203%20-%20IN%20%2300FF%20IO.gif">
		</td>
		<td align="center" valign="top">
			Early timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20128K%20Early%20Timings%20-%204%20-%20IN%20%237FFE%20IO.gif"><br>
			Late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20128K%20Late%20Timings%20-%204%20-%20IN%20%237FFE%20IO.gif">
		</td>
	</tr>
	<tr>
		<td align="center" valign="top">5: IN #7FFF IO</td>
		<td align="center" valign="top">6: IN #FFFE IO</td>
	</tr>
	<tr>
		<td align="center" valign="top">
			Early timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20128K%20Early%20Timings%20-%205%20-%20IN%20%237FFF%20IO.gif"><br>
			Late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20128K%20Late%20Timings%20-%205%20-%20IN%20%237FFF%20IO.gif">
		</td>
		<td align="center" valign="top">
			Early timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20128K%20Early%20Timings%20-%206%20-%20IN%20%23FFFE%20IO.gif"><br>
			Late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20128K%20Late%20Timings%20-%206%20-%20IN%20%23FFFE%20IO.gif">
		</td>
	</tr>
	<tr>
		<td align="center">7: IN #FFFF IO</td>
		<td align="center">8: 128k page RET</td>
	</tr>
	<tr>
		<td align="center" valign="top">
			Early and late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20128K%20-%207%20-%20IN%20%23FFFF%20IO.gif">
		</td>
		<td align="center" valign="top">
			Early and late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20128K%20-%208%20-%20128K%20Page%20RET.gif">
		</td>
	</tr>
	<tr><th colspan="2" rowspan="2">ZX Spectrum +2A / +2B / +3 / +3B (any mode)</th></tr><tr></tr>
	<tr>
		<td align="center" valign="top">Frame duration</td>
		<td align="center" valign="top">0: contended NOP</td>
	</tr>
	<tr>
		<td align="center" valign="top"><img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20+3%20-%20Frame%20Duration.gif"></td>
		<td align="center" valign="top"><img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20+3%20-%200%20-%20Contended%20NOP.gif"></td>
	</tr>
	<tr>
		<td align="center" valign="top">1: snow effect NOP</td>
		<td align="center" valign="top">2: IN #00FE IO</td>
	</tr>
	<tr>
		<td align="center" valign="top"><img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20+3%20-%201%20-%20Snow%20Effect%20NOP%20-%20Snow%20OFF.gif"></td>
		<td align="center" valign="top"><img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20+3%20-%202%20-%20IN%20%2300FE%20IO.gif"></td>
	</tr>
	<tr>
		<td align="center" valign="top">3: IN #00FF IO</td>
		<td align="center" valign="top">4: IN #7FFE IO</td>
	</tr>
	<tr>
		<td align="center" valign="top"><img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20+3%20-%203%20-%20IN%20%2300FF%20IO.gif"></td>
		<td align="center" valign="top"><img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20+3%20-%204%20-%20IN%20%237FFE%20IO.gif"></td>
	</tr>
	<tr>
		<td align="center" valign="top">5: IN #7FFF IO</td>
		<td align="center" valign="top">6: IN #FFFE IO</td>
	</tr>
	<tr>
		<td align="center" valign="top"><img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20+3%20-%205%20-%20IN%20%237FFF%20IO.gif"></td>
		<td align="center" valign="top"><img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20+3%20-%206%20-%20IN%20%23FFFE%20IO.gif"></td>
	</tr>
	<tr>
		<td align="center" valign="top">7: IN #FFFF IO</td>
		<td align="center" valign="top">8: 128k page RET</td>
	</tr>
	<tr>
		<td align="center" valign="top"><img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20+3%20-%207%20-%20IN%20%23FFFF%20IO.gif"></td>
		<td align="center" valign="top"><img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20+3%20-%208%20-%20128K%20Page%20RET.gif"></td>
	</tr>
</table>

### v0.2

<table>
	<tr><th colspan="2" rowspan="2">ZX Spectrum 48K</th></tr><tr></tr>
	<tr>
		<td align="center" valign="top">Frame duration</td>
		<td align="center" valign="top">0: contended NOP</td>
	</tr>
	<tr>
		<td align="center" valign="top">
			Early and late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.2%20%282007-09-25%29%28Rak,%20Patrik%29%20-%2048K%20-%20Frame%20Duration.gif">
		</td>
		<td align="center" valign="top">
			Early timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.2%20%282007-09-25%29%28Rak,%20Patrik%29%20-%2048K%20Early%20Timings%20-%200%20-%20Contended%20NOP.gif"><br>
			Late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.2%20%282007-09-25%29%28Rak,%20Patrik%29%20-%2048K%20Late%20Timings%20-%200%20-%20Contended%20NOP.gif">
		</td>
	</tr>
	<tr>
		<td align="center" valign="top">1: snow effect NOP</td>
		<td align="center" valign="top">2: IN #00FE IO</td>
	</tr>
	<tr>
		<td align="center" valign="top">
			Early timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.2%20%282007-09-25%29%28Rak,%20Patrik%29%20-%2048K%20Early%20Timings%20-%201%20-%20Snow%20Effect%20NOP.gif"><br>
			Late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.2%20%282007-09-25%29%28Rak,%20Patrik%29%20-%2048K%20Late%20Timings%20-%201%20-%20Snow%20Effect%20NOP.gif">
		</td>
		<td align="center" valign="top">
			Early timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.2%20%282007-09-25%29%28Rak,%20Patrik%29%20-%2048K%20Early%20Timings%20-%202%20-%20IN%20%2300FE%20IO.gif"><br>
			Late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.2%20%282007-09-25%29%28Rak,%20Patrik%29%20-%2048K%20Late%20Timings%20-%202%20-%20IN%20%2300FE%20IO.gif">
		</td>
	</tr>
	<tr>
		<td align="center" valign="top">3: IN #00FF IO</td>
		<td align="center" valign="top">4: IN #7FFE IO</td>
	</tr>
	<tr>
		<td align="center" valign="top">
			Early and late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.2%20%282007-09-25%29%28Rak,%20Patrik%29%20-%2048K%20-%203%20-%20IN%20%2300FF%20IO.gif">
		</td>
		<td align="center" valign="top">
			Early timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.2%20%282007-09-25%29%28Rak,%20Patrik%29%20-%2048K%20Early%20Timings%20-%204%20-%20IN%20%237FFE%20IO.gif"><br>
			Late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.2%20%282007-09-25%29%28Rak,%20Patrik%29%20-%2048K%20Late%20Timings%20-%204%20-%20IN%20%237FFE%20IO.gif">
		</td>
	</tr>
	<tr>
		<td align="center" valign="top">5: IN #7FFF IO</td>
		<td align="center" valign="top">6: IN #FFFE IO</td>
	</tr>
	<tr>
		<td align="center" valign="top">
			Early timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.2%20%282007-09-25%29%28Rak,%20Patrik%29%20-%2048K%20Early%20Timings%20-%205%20-%20IN%20%237FFF%20IO.gif"><br>
			Late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.2%20%282007-09-25%29%28Rak,%20Patrik%29%20-%2048K%20Late%20Timings%20-%205%20-%20IN%20%237FFF%20IO.gif">
		</td>
		<td align="center" valign="top">
			Early timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.2%20%282007-09-25%29%28Rak,%20Patrik%29%20-%2048K%20Early%20Timings%20-%206%20-%20IN%20%23FFFE%20IO.gif"><br>
			Late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.2%20%282007-09-25%29%28Rak,%20Patrik%29%20-%2048K%20Late%20Timings%20-%206%20-%20IN%20%23FFFE%20IO.gif">
		</td>
	</tr>
	<tr>
		<td align="center" valign="top">7: IN #FFFF IO</td>
		<td align="center" valign="top">8: 128k page RET</td>
	</tr>
	<tr>
		<td align="center" valign="top">
			Early and late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.2%20%282007-09-25%29%28Rak,%20Patrik%29%20-%2048K%20-%207%20-%20IN%20%23FFFF%20IO.gif">
		</td>
		<td align="center" valign="top">
			Early and late timings<br>
			<img src="https://zxe.io/depot/software/ZX%20Spectrum/screenshots/Timing%20Test%20v0.2%20%282007-09-25%29%28Rak,%20Patrik%29%20-%2048K%20-%208%20-%20128K%20Page%20RET.gif">
		</td>
	</tr>
</table>

## Results on real hardware

### v0.3: ZX Spectrum +2 (ES)

_Tested by Víctor Iborra_

<table>
	<tr><th colspan="2" rowspan="2">128K mode</th></tr><tr></tr>
	<tr>
		<td align="center">Frame duration</td>
		<td align="center">0: contended NOP</td>
	</tr>
	<tr>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2023-07-05%7D%7BIborra,%20Víctor%7D%7BZX%20Spectrum%20+2%20ES%7D%20128K%20mode%20-%20Frame%20Duration%20%5Bsmall%5D.jpg"></td>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2023-07-05%7D%7BIborra,%20Víctor%7D%7BZX%20Spectrum%20+2%20ES%7D%20128K%20mode%20-%200%20-%20Contended%20NOP%20%5Bsmall%5D.jpg"></td>
	</tr>
	<tr>
		<td align="center">1: snow effect NOP</td>
		<td align="center">2: IN #00FE IO</td>
	</tr>
	<tr>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2023-07-05%7D%7BIborra,%20Víctor%7D%7BZX%20Spectrum%20+2%20ES%7D%20128K%20mode%20-%201%20-%20Snow%20Effect%20NOP%20%5Bsmall%5D.jpg"></td>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2023-07-05%7D%7BIborra,%20Víctor%7D%7BZX%20Spectrum%20+2%20ES%7D%20128K%20mode%20-%202%20-%20IN%20%2300FE%20IO%20%5Bsmall%5D.jpg"></td>
	</tr>
	<tr>
		<td align="center">3: IN #00FF IO</td>
		<td align="center">4: IN #7FFE IO</td>
	</tr>
	<tr>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2023-07-05%7D%7BIborra,%20Víctor%7D%7BZX%20Spectrum%20+2%20ES%7D%20128K%20mode%20-%203%20-%20IN%20%2300FF%20IO%20%5Bsmall%5D.jpg"></td>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2023-07-05%7D%7BIborra,%20Víctor%7D%7BZX%20Spectrum%20+2%20ES%7D%20128K%20mode%20-%204%20-%20IN%20%237FFE%20IO%20%5Bsmall%5D.jpg"></td>
	</tr>
	<tr>
		<td align="center">5: IN #7FFF IO</td>
		<td align="center">6: IN #FFFE IO</td>
	</tr>
	<tr>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2023-07-05%7D%7BIborra,%20Víctor%7D%7BZX%20Spectrum%20+2%20ES%7D%20128K%20mode%20-%205%20-%20IN%20%237FFF%20IO%20%5Bsmall%5D.jpg"></td>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2023-07-05%7D%7BIborra,%20Víctor%7D%7BZX%20Spectrum%20+2%20ES%7D%20128K%20mode%20-%206%20-%20IN%20%23FFFE%20IO%20%5Bsmall%5D.jpg"></td>
	</tr>
	<tr>
		<td align="center">7: IN #FFFF IO</td>
		<td align="center">8: 128k page RET</td>
	</tr>
	<tr>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2023-07-05%7D%7BIborra,%20Víctor%7D%7BZX%20Spectrum%20+2%20ES%7D%20128K%20mode%20-%207%20-%20IN%20%23FFFF%20IO%20%5Bsmall%5D.jpg"></td>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2023-07-05%7D%7BIborra,%20Víctor%7D%7BZX%20Spectrum%20+2%20ES%7D%20128K%20mode%20-%208%20-%20128K%20Page%20RET%20%5Bsmall%5D.jpg"></td>
	</tr>
</table>

### v0.3: ZX Spectrum +3
 
[_Tested by ZXGuesser_](https://discord.com/channels/654774470652723220/689220116801650811/1120404815315476531)

<table>
	<tr><th colspan="2" rowspan="2">48K mode</th></tr><tr></tr>
	<tr>
		<td align="center">Frame duration</td>
		<td align="center">0: contended NOP</td>
	</tr>
	<tr>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2023-06-19%7D%7BGuesser%7D%7BZX%20Spectrum%20+3%7D%2048K%20mode%20-%20Frame%20Duration.png"></td>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2023-06-19%7D%7BGuesser%7D%7BZX%20Spectrum%20+3%7D%2048K%20mode%20-%200%20-%20Contended%20NOP.png"></td>
	</tr>
	<tr>
		<td align="center">1: snow effect NOP</td>
		<td align="center">2: IN #00FE IO</td>
	</tr>
	<tr>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2023-06-19%7D%7BGuesser%7D%7BZX%20Spectrum%20+3%7D%2048K%20mode%20-%201%20-%20Snow%20Effect%20NOP.png"></td>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2023-06-19%7D%7BGuesser%7D%7BZX%20Spectrum%20+3%7D%2048K%20mode%20-%202%20-%20IN%20%2300FE%20IO.png"></td>
	</tr>
	<tr>
		<td align="center">3: IN #00FF IO</td>
		<td align="center">4: IN #7FFE IO</td>
	</tr>
	<tr>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2023-06-19%7D%7BGuesser%7D%7BZX%20Spectrum%20+3%7D%2048K%20mode%20-%203%20-%20IN%20%2300FF%20IO.png"></td>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2023-06-19%7D%7BGuesser%7D%7BZX%20Spectrum%20+3%7D%2048K%20mode%20-%204%20-%20IN%20%237FFE%20IO.png"></td>
	</tr>
	<tr>
		<td align="center">5: IN #7FFF IO</td>
		<td align="center">6: IN #FFFE IO</td>
	</tr>
	<tr>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2023-06-19%7D%7BGuesser%7D%7BZX%20Spectrum%20+3%7D%2048K%20mode%20-%205%20-%20IN%20%237FFF%20IO.png"></td>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2023-06-19%7D%7BGuesser%7D%7BZX%20Spectrum%20+3%7D%2048K%20mode%20-%206%20-%20IN%20%23FFFE%20IO.png"></td>
	</tr>
	<tr>
		<td align="center">7: IN #FFFF IO</td>
		<td align="center">8: 128k page RET</td>
	</tr>
	<tr>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2023-06-19%7D%7BGuesser%7D%7BZX%20Spectrum%20+3%7D%2048K%20mode%20-%207%20-%20IN%20%23FFFF%20IO.png"></td>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2023-06-19%7D%7BGuesser%7D%7BZX%20Spectrum%20+3%7D%2048K%20mode%20-%208%20-%20128K%20Page%20RET.png"></td>
	</tr>
</table>

### v0.3: ZX Spectrum +2A (ES)
 
_Tested by Ricardo Martínez Cantero_

<table>
	<tr><th colspan="2" rowspan="2">48K mode</th></tr><tr></tr>
	<tr>
		<td align="center">Frame duration</td>
		<td align="center">0: contended NOP</td>
	</tr>
	<tr>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2025-07-04%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%20+2A%20ES%7D%2048K%20mode%20-%20Frame%20Duration.png"></td>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2025-07-04%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%20+2A%20ES%7D%2048K%20mode%20-%200%20-%20Contended%20NOP.png"></td>
	</tr>
	<tr>
		<td align="center">1: snow effect NOP</td>
		<td align="center">2: IN #00FE IO</td>
	</tr>
	<tr>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2025-07-04%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%20+2A%20ES%7D%2048K%20mode%20-%201%20-%20Snow%20Effect%20NOP.png"></td>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2025-07-04%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%20+2A%20ES%7D%2048K%20mode%20-%202%20-%20IN%20%2300FE%20IO.png"></td>
	</tr>
	<tr>
		<td align="center">3: IN #00FF IO</td>
		<td align="center">4: IN #7FFE IO</td>
	</tr>
	<tr>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2025-07-04%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%20+2A%20ES%7D%2048K%20mode%20-%203%20-%20IN%20%2300FF%20IO.png"></td>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2025-07-04%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%20+2A%20ES%7D%2048K%20mode%20-%204%20-%20IN%20%237FFE%20IO.png"></td>
	</tr>
	<tr>
		<td align="center">5: IN #7FFF IO</td>
		<td align="center">6: IN #FFFE IO</td>
	</tr>
	<tr>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2025-07-04%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%20+2A%20ES%7D%2048K%20mode%20-%205%20-%20IN%20%237FFF%20IO.png"></td>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2025-07-04%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%20+2A%20ES%7D%2048K%20mode%20-%206%20-%20IN%20%23FFFE%20IO.png"></td>
	</tr>
	<tr>
		<td align="center">7: IN #FFFF IO</td>
		<td align="center">8: 128k page RET</td>
	</tr>
	<tr>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2025-07-04%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%20+2A%20ES%7D%2048K%20mode%20-%207%20-%20IN%20%23FFFF%20IO.png"></td>
		<td align="center"><img src="https://zxe.io/depot/testing/ZX%20Spectrum/Timing%20Test%20v0.3%20%282013-12-09%29%28Rak,%20Patrik%29%20-%20Testing%20%7B2025-07-04%7D%7BMartínez%20Cantero,%20Ricardo%7D%7BZX%20Spectrum%20+2A%20ES%7D%2048K%20mode%20-%208%20-%20128K%20Page%20RET.png"></td>
	</tr>
</table>
