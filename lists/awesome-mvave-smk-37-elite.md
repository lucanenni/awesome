# Awesome M-VAVE SMK-37 Elite

> Official resources, recovery and community material for the M-VAVE SMK-37 MIDI keyboard family (Elite, Pro, MKE-P37). For custom firmware and tools, use the indexes below.

## Contents

- [Where to Find Firmware and Tools](#where-to-find-firmware-and-tools)
- [Official](#official)
- [Manuals](#manuals)
- [Recovery](#recovery)
- [Documentation and Reverse Engineering](#documentation-and-reverse-engineering)
- [Not in the Indexes](#not-in-the-indexes)
- [Community and Reviews](#community-and-reviews)

## Where to Find Firmware and Tools

Unofficial firmware can brick the unit: check licence, supported model (Elite, Pro, MKE-P37), flash chip and testing notes on each project first.

- [altstrument: SMK-37](https://altstrument.org/devices/m-vave-smk-37) — Third-party directory of the SMK-37 builds (Pro, Elite, MKE-P37), tracking their versions.
- [mutant.cloud](https://mutant.cloud) — Firmware and tools for the FM-1 and SMK-37, filtered by tag, author and device; makers manage their own listings ([source](https://github.com/konsumer/mutantcloud)).
- [Awesome SMK-37](https://github.com/anilalperoner/awesome-smk37) — CC0 list (English and Turkish) of firmwares, installers, backup and recovery tools, guides and source for the SMK-37 Pro, Elite and MKE-P37 and the Donner Starrykey 37 Play, with the models each firmware runs on; it points to The Firmware Hub for the full catalogue. AI-assisted.
- [The Firmware Hub: SMK-37 Pro](https://thefirmwarehub.com/smk37/) — Catalog page of community firmware for the SMK-37 Pro and Elite.
- [Lapin/awesome-music-gear-firmware](https://github.com/Lapin/awesome-music-gear-firmware) — CC0 links-only list of custom firmware for music gear, FM-1 and SMK-37 included.
- [genkigenki SMK-37 hub](https://genkigenki.github.io/smk37/) — Browser installer for Snoop37, Vector37 and the same author's other SMK-37 ports, with a simulator and a path back to factory firmware.
- [SMK-37 Firmware Hub (andrewrasta)](https://andrewrasta.github.io/smk37/) — GPL-3.0 one-click Web MIDI installer for FM-1 firmwares ported to the Pro, Elite and MKE-P37 ([source](https://github.com/andrewrasta/smk37)).
- **Hub Pessoal SMK-37 Pro** — Portuguese-language Web MIDI page (Chrome or Edge; also offline on Windows) for swapping the SMK-37 Pro's firmware, choosing among 25 community firmwares and the factory one; it refuses `.fwsc` files for the FM-1, SMK-37 Elite and MKE-P37 and checks SHA-256 and the UFW headers before sending a byte. The repository has no licence of its own and bundles other authors' `.fwsc` files under their licences (credits table in `LICENSES/CREDITS.md`); the official v016 firmware is fetched from a community mirror rather than stored. No release.
  - [Site](https://alanlan21.github.io/smk37-pro-hub/) — The hub.
  - [Code](https://github.com/Alanlan21/smk37-pro-hub) — Source repository.
- [SMK37 Firmware Drawer (Korean)](https://thegreatcjpark.github.io/SMK37-Firmware-Drawer/) — GPL-3.0 PWA catalogue that checks and installs the existing public SMK-37 and FM-1 packages (plus sloopDX experimental ports), keeps backups and offers a Windows download helper for +VA builds; Android USB installation is unverified ([source](https://github.com/THEGREATCJPark/SMK37-Firmware-Drawer)).

## Official

- [M-VAVE](https://www.m-vave.com/) — Official manufacturer site.
- [M-VAVE Products](https://www.m-vave.com/products) — Official product ecosystem listing, including the SMK-37 Elite in the MIDI series.
- [M-VAVE Downloads](https://www.m-vave.com/download) — Official firmware (M-Upgrade), MidiSuite device editor, Sinco Connector (Bluetooth MIDI), and mobile apps.
- **SMK37 OPEN (official)** — M-VAVE's own open firmware and web workbench for the SMK-37 Pro and Elite, with the matching binary SDK: eight tracks (DX7 FM, 303, 808, PSG, plucked string, and sample engines), 16–64-step sequences, arpeggiators, chords, parameter locks, effects, 16 project slots, a 128-preset DX7 library with SysEx import/export, USB/BLE MIDI input and DIN/USB/BLE output, and pad pressure as aftertouch. The workbench handles firmware updates, browser playback, and project, sample, and DX7 voice management. Licensed "Other" (see its LICENSE file).
  - [Workbench](https://open.m-vave.com/smk37-workbench) — Official browser workbench and development kit download.
  - [Code](https://github.com/m-vave/smk37_open) — Official repository (also hosts the SDK).

## Manuals

- [SMK-37 Elite user manual](https://manuals.plus/m/429b1ccce6a49ce721b72f2e4273ba886739413b86a651686edd4e25228c791b) — Full manual covering the 37-key controller, DX-7 style FM synth engine, pads, encoders, and DAW setup.
- [SMK-37 Elite manual (Manuals+)](https://manuals.plus/m-vave/smk-37-elite-37-key-velocity-sensitive-midi-keyboard-manual) — Alternative manual page covering setup, operation, and troubleshooting.
- [SMK-37 Elite manual (device.report)](https://device.report/manual/19067753) — Additional manual mirror.

## Recovery

- [M-Flasher](https://github.com/jvitkauskas/m-flasher) — Back up, restore, and reinstall firmware on the SMK-37 Pro / Elite (and FM-1) over USB download mode, with an open bootloader option and a backup before every write.
- [m-bootloader](https://github.com/jvitkauskas/m-bootloader) — Open-source clean-room bootloader for the SMK-37 Pro / Elite and FM-1, used by M-Flasher.
- [M-Unbricker](https://jvitkauskas.github.io/m-unbricker/) — MIT rescue for a bricked FM-1 or SMK-37 using a second working unit and a USB-C cable, with no dongle and nothing installed on the working unit (step-by-step page for desktop Chrome/Edge, Android Chrome or iOS MIDIWeb). Tested on an FM-1 and an SMK-37 Pro, both ways. [Source](https://github.com/jvitkauskas/m-unbricker).
- [synth-rescue (Cardputer ADV)](https://github.com/jvitkauskas/cardputer-synth-rescue) — MIT unbricker for the FM-1 and SMK-37 using only an M5Stack Cardputer ADV and a USB-C cable: it puts the unit in ROM download mode, backs up the whole 1 MiB flash to the SD card and installs m-bootloader plus a minimal open fm1-base firmware. Early release; it overwrites the whole flash, so keep the backup it makes.
- **SMK-37 Repair** — Small firmware for the SMK-37 Pro, Elite, and MKE-P37 that repairs M-VAVE's key mapping while keeping the keyboard's calibration, wheel values, and Bluetooth pairings; for the case where, back on M-VAVE's firmware, every key reads "C" and the synth is silent.
  - [Help](https://genkigenki.github.io/smk37/help.html) — Hub help page.
  - [Code](https://github.com/genkigenki/smk37-repair) — Source repository.
- [jieli-usbkey-unbrick](https://github.com/Tom-Rfid/jieli-usbkey-unbrick) — MIT Raspberry Pi rescue for a JieLi device that no longer boots, without opening it; the one device it was tested on is an SMK-37 Elite (Raspberry Pi 5, November 2026).
- [smk37-first-backup](https://github.com/anilalperoner/smk37-first-backup) — MPL-2.0 scripts (English and Turkish) that read an SMK-37 Pro's whole 1 MiB flash twice and verify the two dumps before any custom firmware goes on, with a table of the unit-specific ranges (Bluetooth pairing, factory calibration, key MAC). One command on Linux (Debian/Ubuntu/Zorin or Fedora tested; Windows only by manual steps); tested on one SMK-37 Pro. No release; AI-assisted.
- [SMK37-Pro-Firmware-Recovery](https://github.com/fabioribeiroengbr-cmd/SMK37-Pro-Firmware-Recovery) — Community write-up (Portuguese) of an attempt to recover an SMK-37 Pro after an interrupted firmware update, with a start-here guide and case notes. Experimental: the author states that a working recovery has not been proven.

## Documentation and Reverse Engineering

- [smk-37-pro-docs](https://github.com/jonathaslacerda/smk-37-pro-docs) — Community technical documentation covering firmware (`.fwsc` format, JieLi SoC extraction), hardware (DAC, battery charger, SoC datasheets), and SysEx implementation; explicitly notes the SMK-37 Elite, MKE-P37, and Donner Starrykey 37 Play as variants sharing the same platform with differing firmware binaries.
- [SMK-37 Pro notes (Gist)](https://gist.github.com/probonopd/18b3ed65a69d0229eb630c47d7e316dc) — Independent technical notes on the device.
- [JieLi new firmware format](https://kagaimiq.github.io/jielie/datafmt/newfw.html) — Background documentation on the JieLi `.fwsc` firmware format referenced by the SMK-37 reverse-engineering docs.
- [fm1-to-smk37](https://github.com/genkigenki/fm1-to-smk37) — Guide to porting FM-1 custom firmware to the SMK-37 Pro: the keyboard shares the FM-1's JieLi AC791N chip, bootloader, update loader, and chip key, so only the board layer (key matrix, analog inputs, display, pad LEDs, flash map) differs.
- [smk37-porting-guide](https://github.com/anilalperoner/smk37-porting-guide) — MPL-2.0 guide (English and Turkish) to porting an FM-1 firmware built on fm1-base to the SMK-37 Pro: the board layer, control mapping, flash rules, testing on a computer and on the keyboard, the way back to stock, a release checklist and a FAQ. Written from two ports that run on an SMK-37 Pro (CHOPPAH and YANKI); AI-assisted.
- [smk37-faq](https://github.com/anilalperoner/smk37-faq) — CC0 FAQ, troubleshooting tables and DAW setup guide (Ableton Live, FL Studio, Cubase, Logic, Bitwig, Studio One, GarageBand), in English and Turkish, for the SMK-37 Pro's stock firmware, USB, Bluetooth, MIDI, synth, sequencer, updates and custom firmware; each answer cites its source (M-VAVE's manuals, community docs or a test on a real unit). Unofficial; AI-assisted.
- [smk37_pro_midi_sysex](https://github.com/hartaberunfairer-web/smk37_pro_midi_sysex) — HTML page for monitoring the SMK-37 Pro's BLE MIDI and SysEx traffic. Unverified: the repository has no README yet.

## Not in the Indexes

Projects not found on altstrument, mutant.cloud (SMK-37 filter), Awesome SMK-37, The Firmware Hub or Lapin's list when last compared (December 2026). Recovery ones are under [Recovery](#recovery).

### Firmware

- [mdsmk](https://github.com/konsumer/mdsmk) — GPL-3.0 fork of Mutable Dreams built for both the FM-1 and the SMK-37.
- [Coracle](https://github.com/slicetwo/Coracle) — GPL-3.0 fork of Skiff, built from source for the SMK-37; **AI-assisted**; listed on mutant.cloud for the FM-1 only.
- [PERF-1 SMK](https://github.com/deamonSLINKY/PERF-1-SMK) — GPL-3.0 beta groovebox for the SMK-37 Pro ([installer](https://deamonslinky.github.io/PERF-1-SMK/)).
- [RainFM](https://github.com/hericdk/RainFM) — GPL-3.0 firmware on SLOOP with an SMK-37 Pro version; installs from a macOS terminal only, barely tested on hardware.
- [SMK-420](https://github.com/AnEntrypoint/SMK-420) — GPL-3.0 firmware built on Melodee; no packaged release.
- [MIDI HA](https://github.com/JeanJunior18/midiha) — Turns the SMK-37 Pro into a Home Assistant remote over Bluetooth; no release.
- [SMK37 RHODES MK1](https://github.com/michelcury7-dev/smk37_open) — SMK37 OPEN with an electric-piano layer; packages are GitHub Actions artifacts.
- [SMK37 Pro Custom](https://github.com/samuelsousaaraujo/smk37-pro-custom) — Experimental SMK37 OPEN mod for controlling a Yamaha MODX+; **not tested on hardware**, the author says not to install it yet.
- [JT-80x0 Fingered Portamento](https://github.com/vincenzzograpelli-cell/fm1-fingered-portamento) — GPL-3.0 JT-80x0 variant, in development; listed on mutant.cloud for the FM-1 only.
- [GM-37](https://github.com/Luxman69/GM37) — GPL-3.0 synth for the SMK-37 Pro, never tried on a real keyboard; no release, **AI-assisted**.
- [Orrery](https://github.com/jaak-stjaaques/Orrery) — GPL-3.0 clockwork solar-system synth with SMK-37 builds, tested by the author on an FM-1 only; **AI-assisted**.

### Apps and tools

- [DnBOX Nightly](https://github.com/gobbajogger/DnBOX-nightly) — Beta channel of the DnBOX groovebox, with untested builds.
- [smk37-emulator](https://github.com/AnEntrypoint/smk37-emulator) — MIT emulator that runs SMK-37 Elite firmware packages.
- [SMK Lab](https://chancethemaker.github.io/smklab/) — Hub of ChanceTheMaker's SMK-37 firmware, browser studios and simulators ([source](https://github.com/ChanceTheMaker/smklab)).
- [SMK-37 Pro Chord Lab](https://github.com/leoportogtr86/smk37-pro-chord-lab) — Portuguese web studio for chords and progressions, run on a computer.
- [SMK37 Companion](https://github.com/matheusvini-art/SMK37PRO) — Android app for SoundFonts, drum pads and pad lighting on the SMK-37 Pro; no release.
- [SMK37 Grain](https://github.com/davideperico/Smk37-grain) — Italian-language granular synth in one HTML file, played from an Android phone.
- [Biosphere37](https://sunyux.github.io/biosphere37/) — Browser visual synth controlled by the keyboard ([source](https://github.com/sunyux/biosphere37)).
- [KeyLab](https://dsimpson-man.github.io/keylab/) — Chinese-first music-theory learning site, SMK-37 Pro support in progress ([source](https://github.com/Dsimpson-man/keylab)).
- [Cardputer Live Arranger](https://github.com/weslyng/Cardputer_Live_Arranger) — Accompaniment workstation on an M5Stack Cardputer, controlled from an SMK-37 Pro.

## Community and Reviews

- [MOD WIGGLER thread](https://www.modwiggler.com/forum/viewtopic.php?t=294075) — Community discussion of the SMK-37 family's DX7 emulation, including the Elite variant.
- [Elektronauts thread](https://www.elektronauts.com/t/m-vave-smk-37-pro-affordable-dx7-emulator/234750) — Discussion of the SMK-37 Pro/Elite as an affordable DX7 emulator, sound quality, and workflow tips.
- [Heise: MIDI keyboard with DX7 emulation](https://www.heise.de/en/background/MIDI-keyboard-with-DX7-emulation-M-VAVE-SMK-37-Pro-tested-10503740.html) — In-depth hands-on test of the SMK-37 platform.
- [Equipboard overview](https://equipboard.com/items/m-vave-smk-37-elite) — Specs summary and where-to-buy listing.
- [Synth Anatomy: Baud Girl SMK-37+VA](https://synthanatomy.com/2026/10/baud-girl-smk-37va-custom-firmware-for-the-m-vave-smk-37-pro-elite-and-variants.html) — Article on the virtual-analog and 8-bit groovebox firmware (beta) for the SMK-37 Pro, Elite and variants.
- [Synth Anatomy: Obervave](https://synthanatomy.com/2026/10/zvenson-obervave-your-m-vave-fm-1-and-smk-37-pro-elite-are-now-oberheim-like-polysynths.html) — Article on zvenson's Oberheim-style polysynth firmware (beta) for the FM-1 and SMK-37.
- [MATRIXSYNTH: Skiff 1.4 on the SMK-37 Pro](https://www.matrixsynth.com/2026/10/skiff-14-now-on-m-vave-smk-37-pro-plus.html) — Video of Skiff running on the keyboard.
- [Sonic State at Music China 2026](https://www.matrixsynth.com/2026/10/m-vave-fm-1-and-more-music-china-2026.html) — Video interview with M-VAVE about its open firmware and compact keyboards (via MATRIXSYNTH).
- [M-VAVE forum: SMK37 OPEN](https://forum.m-vave.com/topic/34) — Official forum thread for the eight-track SMK37 OPEN firmware and developer kit.

## Notes

- The SMK-37 Elite shares its DX7-style FM engine and JieLi hardware platform with the M-VAVE FM-1 and the SMK-37 Pro; some [Awesome M-VAVE FM-1](awesome-mvave-fm-1.md) SysEx tools and patch banks may be compatible, but always verify against the Elite's own SysEx documentation before importing.
- Always back up factory presets before updating firmware or importing third-party SysEx banks.

## Contributing

Pull requests are welcome. Include the tested firmware version, operating system, and a short description of the resource.
