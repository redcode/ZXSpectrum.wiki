**Author:** Woodmass, Mark

<table>
	<tr>
		<th>Release date</th>
		<th>Links</th>
		<th>Download</th>
	<tr>
	<tr>
		<td>2023-02-28</td>
		<td><a href="https://discord.com/channels/654774470652723220/689220116801650811/1080030257119240222">Discord post</a></td>
		<td>
			<a href="https://zxe.io/depot/software/ZX%20Spectrum/FloatFFD%20%282023-02-28%29%28Woodmass%2C%20Mark%29%5B%21%5D.zip">zip</a>
			<sub><sup>(hosted)</sup></sub> -
			<a href="https://cdn.discordapp.com/attachments/689220116801650811/1080030256712400896/Float7ffd.zip">zip</a>
			<sub><sup>(Discord post)</sup></sub>
		</td>
	</tr>
	<tr>
		<td>2018-02-24 <sup><i>(unreleased, provided by the author)</i></sup></td>
		<td><a href="https://discord.com/channels/654774470652723220/689220116801650811/892709164051230801">Discord post</a></td>
		<td>
			<a href="https://zxe.io/depot/software/ZX%20Spectrum/FloatFFD%20%282018-02-24%29%28Woodmass%2C%20Mark%29%5B%21%5D.tap">tap</a>
			<sub><sup>(hosted)</sup></sub> -
			<a href="https://cdn.discordapp.com/attachments/689220116801650811/892709164256755723/floatffd.zip">zip</a>
			<sub><sup>(Discord post)</sup></sub>
		</td>
	</tr>
</table>

## Description
_FloatFFD_ tests HAL bug on 128K/+2 Spectrums described [in Sinclair wiki](https://sinclair.wiki.zxnet.co.uk/wiki/ZX_Spectrum_128#HAL_bugs):

_Reads from port 0x7ffd cause a crash, as the 128's HAL10H8 chip does not distinguish between reads and writes to this port, resulting in a floating data bus being used to set the paging registers._

Note that this bug appears on 128K/+2 only, it does not appear on +2A/+3.

## Expected results

Spectrum 128K, Spectrum +2:  
![FloatFFD_128K_expected](https://github.com/redcode/ZXSpectrum/assets/7780451/217a3958-41db-448a-95e3-f9e1e16bd5b4)
