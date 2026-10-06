![img](https://zxe.io/depot/software/ZX%20Spectrum/screenshots/ULA%20vs%20SJS%20v1.1%20%282023-04-22%29%28Helcmanovsky,%20Peter%29.gif)

**Author:** Helcmanovsky, Peter  
**License:** MIT  
**Links:** [GitHub](https://github.com/MrKWatkins/ZXSpectrumNextTests)

<table>
	<tr>
		<th>Version</th>
		<th>Release date</th>
		<th>Links</th>
		<th>Download</th>
	<tr>
	<tr>
		<td>v1.1</td>
		<td>2026-06-03</td>
		<td>
			<a href="https://github.com/MrKWatkins/ZXSpectrumNextTests/tree/6042ebdad1a4ece44fa0ff7feee5bbd1d122dd54">GitHub commit</a>
		</td>
		<td>
			<a href="https://zxe.io/depot/software/ZX%20Spectrum/ULA%20vs%20SJS%20v1.1%20%282026-06-03%29%28Helcmanovsky,%20Peter%29%5BGitHub%206042ebdad1a4ece44fa0ff7feee5bbd1d122dd54%5D%5Be%5D.tar.xz">tar.xz</a>
			<sub><sup>(hosted)</sup></sub> -
			<a href="https://codeload.github.com/MrKWatkins/ZXSpectrumNextTests/zip/6042ebdad1a4ece44fa0ff7feee5bbd1d122dd54">zip</a>
			<sub><sup>(GitHub)</sup></sub>
		</td>
	</tr>
	<tr>
		<td>v1.1</td>
		<td>2023-04-22</td>
		<td>
			<a href="https://discord.com/channels/654774470652723220/654776387118563379/1099369570545967104">Discord post</a>,
			<a href="https://github.com/MrKWatkins/ZXSpectrumNextTests/tree/d8c779acd86f042f3a7e156ed3b2c15ebf6526b3">GitHub commit</a>
		</td>
		<td>
			<a href="https://zxe.io/depot/software/ZX%20Spectrum/ULA%20vs%20SJS%20v1.1%20%282023-04-22%29%28Helcmanovsky,%20Peter%29%5B%21%5D.zip">zip</a>,
			<a href="https://zxe.io/depot/software/ZX%20Spectrum/ULA%20vs%20SJS%20v1.1%20%282023-04-22%29%28Helcmanovsky,%20Peter%29%5BGitHub%20d8c779acd86f042f3a7e156ed3b2c15ebf6526b3%5D%5Be%5D.tar.xz">tar.xz</a>
			<sub><sup>(hosted)</sup></sub> -
			<a href="https://cdn.discordapp.com/attachments/654776387118563379/1099369570109767760/ULAvsSJS_v1.1.zip">zip</a>
			<sub><sup>(Discord post)</sup></sub> -
			<a href="https://codeload.github.com/MrKWatkins/ZXSpectrumNextTests/zip/d8c779acd86f042f3a7e156ed3b2c15ebf6526b3">zip</a>
			<sub><sup>(GitHub)</sup></sub>
		</td>
	</tr>
	<tr>
		<td>v1.0</td>
		<td>2023-04-20</td>
		<td><a href="https://discord.com/channels/654774470652723220/654776387118563379/1098716581921562716">Discord post</a></td>
		<td>
			<a href="https://zxe.io/depot/software/ZX%20Spectrum/ULA%20vs%20SJS%20v1.0%20%282023-04-20%29%28Helcmanovsky,%20Peter%29%5B%21%5D.tap">tap</a>
			<sub><sup>(hosted)</sup></sub> -
			<a href="https://cdn.discordapp.com/attachments/654776387118563379/1098716581548261376/ULAvsSJS.tap">tap</a>
			<sub><sup>(Discord post)</sup></sub>
		</td>
	</tr>
	<tr>
		<td>v1.0-beta</td>
		<td>2023-04-19</td>
		<td><a href="https://discord.com/channels/654774470652723220/654776387118563379/1098341710918058106">Discord post</a></td>
		<td>
			<a href="https://zxe.io/depot/software/ZX%20Spectrum/ULA%20vs%20SJS%20v1.0-beta%20%282023-04-19%29%28Helcmanovsky,%20Peter%29%5B%21%5D.tap">tap</a>,
			<a href="https://zxe.io/depot/software/ZX%20Spectrum/ULA%20vs%20SJS%20v1.0-beta%20%282023-04-19%29%28Helcmanovsky,%20Peter%29%5B%21%5D.sna">sna</a>,
			<a href="https://zxe.io/depot/software/ZX%20Spectrum/ULA%20vs%20SJS%20v1.0-beta%20%282023-04-19%29%28Helcmanovsky,%20Peter%29%5B%21%5D.asm">asm</a>
			<sub><sup>(hosted)</sup></sub> -
			<a href="https://cdn.discordapp.com/attachments/654776387118563379/1098341709424898169/ULAvsSJS.tap">tap</a>,
			<a href="https://cdn.discordapp.com/attachments/654776387118563379/1098341710335066202/ULAvsSJS.sna">sna</a>,
			<a href="https://cdn.discordapp.com/attachments/654776387118563379/1098341710641246258/ulavssjs.asm">asm</a>
			<sub><sup>(Discord post)</sup></sub>
		</td>
	</tr>
</table>

## Description

Test keyboard/sinclair joystick reading on ports `00FEh`, `EFFEh` and `F7FEh`.

It was reported by XoRRoX that grey +2 machine does not mix SJS inputs into the whole 8x5 matrix reading at port `00FEh`, only mixes them into more specific port readings like `EFFEh` and `F7FEh` (maybe even more of them, but not `00FEh`).

If such reading is detected by the test (joy input is only on specific port), the extra message "difference detected" is shown and all ports difference.

On regular ZX just pressing keys should never display any difference, as anything read at `EFFEh` and `7FFEh` should be included also in `00FEh` reading.