## About this collection

This page indexes the ZX Spectrum test collection. The collection is the result of an ongoing effort to gather test programs from forums, Discord servers, websites, and other sources; some of those pages disappeared long ago, and their tests could only be recovered through the [Internet Archive](https://web.archive.org). It is, or at least aims to be, the largest more or less organised collection of ZX Spectrum tests on the Internet.

The authors of these tests rarely paid much attention to the names or versions of their programs. We have therefore made our best effort to rename every file according to the [TOSEC Naming Convention](https://www.tosecdev.org/tosec-naming-convention), to determine each test's publication date, author, and the original website or URL where it was posted, as well as to preserve the original file modification dates. All of this is done for historical and preservation purposes.

For CPU-specific or primarily CPU-oriented tests, see the [Z80 Wiki](https://github.com/redcode/Z80/wiki/Tests).

## Download and installation

The full collection can be downloaded directly or installed through a package manager. AI agents and anyone who wants to integrate the tests into CI pipelines, scripts, or build systems should consider the Linux and macOS packages. The package managers install the tests to `/opt/homebrew/share/emudev/ZX Spectrum/Software` on macOS and `/usr/share/emudev/ZX Spectrum/Software` on Linux.

### :package: Direct download

[**ZX Spectrum - Tests (2026-10-09).7z**](https://zxe.io/depot/download/ZX%20Spectrum%20-%20Tests%20(2026-10-09).7z) (21.1 MiB).  
[**ZX Spectrum - Tests (2026-10-09).zip**](https://zxe.io/depot/download/ZX%20Spectrum%20-%20Tests%20(2026-10-09).zip) (32.4 MiB).

The latest version is always available at  
[`https://zxe.io/depot/download/ZX%20Spectrum%20-%20Tests.7z`](https://zxe.io/depot/download/ZX%20Spectrum%20-%20Tests.7z)  
[`https://zxe.io/depot/download/ZX%20Spectrum%20-%20Tests.zip`](https://zxe.io/depot/download/ZX%20Spectrum%20-%20Tests.zip)

### :beer: Homebrew
```shell
brew install redcode/zxe/emudev-zxspectrum-tests
```
### :penguin: Debian/Ubuntu
```shell
curl -L https://zxe.io/scripts/add-zxe-apt-repo.sh | sudo sh
sudo apt update
sudo apt install emudev-zxspectrum-tests
```
### :cow: Gentoo
```shell
eselect repository add zxe git https://github.com/redcode/zxe-gentoo-overlay.git
emaint sync --repo zxe
emerge dev-util/emudev-zxspectrum-tests
```

The package managers install the tests to `/opt/homebrew/share/emudev/ZX Spectrum/Software` on macOS and `/usr/share/emudev/ZX Spectrum/Software` on Linux.

## Master List

| Emoji  |  Meaning |
| ------ | ---------------- |
| :star: | Recommended minimal set |
| :vertical_traffic_light: | Memory and I/O contention |
| :bus: | [[Floating bus]] |
| :snowman_with_snow: | [[Snow effect]] |
| :black_square_button: | NMOS/CMOS differences |
| :joystick: | Input |
| :tv: | Video artifacts |
| :sound: | Sound |
| :octocat: | GitHub repo or Gist link |
| :earth_africa: | Website link |

* [[+2A/+3 Floating Bus Test|2A 3 Floating Bus Test]] <sup>+2A/+3</sup> &nbsp; :bus:
* [[+2A/+3 Paging Tests|2A 3 Paging Tests]] <sup>+2A/+3</sup>
* [[+2A/+3 Screen Switch Test|2A 3 Screen Switch Test]] <sup>+2A/+3</sup>
* [[48K NEC Contention Test Suite]] <sup>48K</sup> &nbsp; :star: :vertical_traffic_light:
* [[Aline]] &nbsp;[:octocat:](https://github.com/Liniya/intenseofficial-mirror) [:earth_africa:](https://intenseofficial.blogspot.com/2017/09/aline-colors-in-sync.html)
* [[AMP16K]] &nbsp; :sound:
* [[AY and CPU Detection]]
* [[AY Detection]] &nbsp; [:earth_africa:](https://www.bytedelight.com/?p=6327)
* [[AY Undocumented Test]]
* [[AY/YM Test]] <sup>128K</sup>
* [[AYtest]] &nbsp; :sound:
* [[BASIC Border]] <sup>48K</sup>
* [[BBG]] &nbsp; [:earth_africa:](https://zx48.8bitchip.info/zxse.php)
* [[Border Time]]
* [[Border Test 2020]]
* [[Bright Miner]] &nbsp; :tv:
* [[Colour Panels]] &nbsp; [:earth_africa:](http://torinak.com/~jb/zx/)
* [[Contention]] &nbsp; :vertical_traffic_light:
* [[Crap1]] <sup>48K</sup>
* [[Currah uSpeech Tests]] &nbsp; [:octocat:](https://github.com/maziac/currah_uspeech_tests)
* [[DiagROM]] &nbsp; [:earth_africa:](https://retroleum.co.uk/diagrom)
* [[DRAMfade]]
* [[Errors]] &nbsp; [:earth_africa:](http://www.formauri.es/personal/pgimeno/spec/spec.html)
* [[EX]] <sup>48K</sup>
* [[FE Delay]]
* [[Float+3]] <sup>+2A/+3</sup> &nbsp; :bus:
* [[Float128K]] <sup>128K</sup> &nbsp; :bus:
* [[Float48K]] <sup>48K</sup> &nbsp; :bus:
* [[FloatFFD]] <sup>128K</sup> &nbsp; :bus:
* [[Floating Spy]] &nbsp; :star: :bus:
* [[FPGA 48K]] &nbsp; :black_square_button:
* [[FPGA 128K]]
* [[Frame]] <sup>48K</sup>
* [[Frame Test]]
* [[Fuse Test]]
* [[IM0-2]] <sup>48K</sup> &nbsp; :bus:
* [[InFF]]
* [[INT Tester]]
* [[Interrupt Retriggering Test]]
* [[IO Contend]] &nbsp; :vertical_traffic_light:
* [[IR Contention]] <sup>48K</sup> &nbsp; :vertical_traffic_light: :snowman_with_snow: :black_square_button:
* [[IR Contention 128]] <sup>128K/+2</sup> &nbsp; :vertical_traffic_light: :snowman_with_snow:
* [[Issue 2 Test]] <sup>48K</sup>
* [[Issue 2-3]] <sup>48K</sup>
* [[Issue 2-3 (BASIC)]] <sup>48K</sup>
* [[Keyboard]] &nbsp; :joystick: [:earth_africa:](https://web.archive.org/web/20170605043142/http://wizard.ae.krakow.pl:80/~jb/qaop/tests.html)
* [[KeyJoyTest]] &nbsp; :joystick:
* [[Keyview]]
* [[Latency]]
* [[ld-bytes-emu-tests for ZX Spectrum 48 emulators]] &nbsp; [:octocat:](https://gitlab.com/jankos-projects/zx48k/-/tree/main/ld-bytes-emu-tests)
* [[LDIR-LDDR]] <sup>48K</sup> &nbsp; :vertical_traffic_light:
* [[MCTest2]]
* [[MemTest+3]] <sup>+3</sup>
* [[Micromira Electrónica]] <sup>48K</sup>
* [[Minfo]]
* [[Multicolor]]
* [[Non-Standard Tape Test]]
* [[OTIR-OTDR]] <sup>48K</sup> &nbsp; :vertical_traffic_light:
* [[Out48K]] <sup>48K</sup>
* [[Out7FFC]] <sup>128K</sup>
* [[OUTI Time]] <sup>128K</sup>
* [[Pattern]] <sup>128K</sup>
* [Port Demonstration](https://zxart.ee/eng/software/system-software/programming/testy/port-demonstration/) &nbsp; :joystick:
* [[Prefixes]]
* [Quick & Dirty Benchmark](Quick-&-Dirty-Benchmark)
* [[ROM Boundary Test]]
* [[RST 38h]]
* [[Screen Time]]
* [[Scroll2017]] <sup>128K</sup> &nbsp; :black_square_button:
* [[SD Exerciser]]
* [[Snap Test]]
* [[Snow]] &nbsp; :snowman_with_snow:
* [[Snow Contention]] &nbsp; :snowman_with_snow:
* [[Snow Hold]] &nbsp; :snowman_with_snow:
* [[Snow R]] &nbsp; :snowman_with_snow:
* [[Snow Tests]] &nbsp; :snowman_with_snow:
* [[Snow48]] &nbsp; :snowman_with_snow:
* [[Snow128N]] <sup>128K</sup> &nbsp; :snowman_with_snow:
* [[Sound Test]] &nbsp; :sound:
* [[Speaker 2 EAR Test]]
* [[Speed Test]] <sup>128K</sup>
* [Tact Meter](https://zxart.ee/eng/software/system-software/programming/testy/tact-meter/)
* [[Tape Edge]]
* [[Tape Test]]
* [[Test de Detección de Emulador]]
* [[Test INT]]
* [[Test of Screen Switching Timings]] <sup>128K</sup>
* [[Test SAA]] &nbsp; :sound:
* [[Test Takts of INT]]
* [[Test ULAs]]
* [[Time to First INT]] &nbsp; [:octocat:](https://gist.github.com/ped7g/30a497eda02d3c221eea0b54cf82a721)
* [[Timing Test]] &nbsp; :star: :vertical_traffic_light:
* [[TSTP3]] &nbsp; [:earth_africa:](http://www.formauri.es/personal/pgimeno/spec/spec.html)
* [[TZX Test Files]]
* [[ULA 128 Timing Test]] <sup>128K</sup> &nbsp; :star: :vertical_traffic_light: :black_square_button:
* [[ULA 128E +3 Test|ULA 128E 3 Test]] <sup>+2A/+3</sup> &nbsp; :star: :vertical_traffic_light: :black_square_button:
* [[ULA 48 Simple Test]] <sup>48K</sup> &nbsp; :star: :vertical_traffic_light: :black_square_button:
* [[ULA Snow Crash]] &nbsp; :snowman_with_snow:
* [[ULA Test 2]] &nbsp; [:earth_africa:](https://web.archive.org/web/20070702172401/http://wizard.ae.krakow.pl:80/~jb/qaop/tests.html)
* [[ULA Test 3]] &nbsp; [:earth_africa:](https://web.archive.org/web/20120525114912/http://wizard.ae.krakow.pl:80/~jb/qaop/tests.html)
* [[ULA Test 3 All]]
* [[ULA Test 3 Modified]] &nbsp; [:earth_africa:](http://www.zxdesign.info/wideMemContention.shtml)
* [[ULA vs SJS]] &nbsp; :joystick: [:octocat:](https://github.com/MrKWatkins/ZXSpectrumNextTests)
* [[Z80 Speed]]
* [[Z80 Test Program]] &nbsp; :star:
* [[ZX FPS Counter]] &nbsp; [:octocat:](https://github.com/ref-xx/zx_fps_counter)
* [[ZX Input Lag Test]] &nbsp; [:octocat:](https://github.com/dcrespo3d/ZX-Input-Lag-Test)
* [[ZX Spectrum Diagnostics]] &nbsp; [:octocat:](https://github.com/brendanalford/zx-diagnostics)
* [[ZX Spectrum Keyboard Tester]] &nbsp; :joystick: [:earth_africa:](http://nuclear.mutantstargoat.com/sw/zxkeybtest)
* [[ZX Spectrum Timing Tests - 48K|ZX Spectrum Timing Tests 48K]] <sup>48K</sup> &nbsp; :star: :vertical_traffic_light: :bus: [:earth_africa:](https://www.zxspectrum4.net/op_timing.php)
* [[ZX Spectrum Timing Tests - 128K|ZX Spectrum Timing Tests 128K]] <sup>128K</sup> &nbsp; :star: :vertical_traffic_light: [:earth_africa:](https://www.zxspectrum4.net/op_timing.php)
* [[ZX-Uno PS/2 Keyboard Test]] &nbsp; :joystick:
* [[ZXTests]]

The following test programs do not work. They are prototypes and are only included in the wiki for historical and preservation reasons:

* [[Snow Spy]] &nbsp; :snowman_with_snow:
