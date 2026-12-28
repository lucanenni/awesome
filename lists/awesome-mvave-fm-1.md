# Awesome M-VAVE FM-1

> Official resources, recovery and community material for the M-VAVE FM-1 pocket FM synthesizer. For custom firmware and tools, use the indexes below.

## Contents

- [Where to Find Firmware and Tools](#where-to-find-firmware-and-tools)
- [Official](#official)
- [Preset Packs](#preset-packs)
- [Recovery](#recovery)
- [Reverse Engineering](#reverse-engineering)
- [Not in the Indexes](#not-in-the-indexes)
- [Community and Reviews](#community-and-reviews)

## Where to Find Firmware and Tools

Unofficial firmware can brick the unit: check licence, flash chip support and testing notes on each project first.

- [FM-1 Firmware Hub (fm1-editor.com)](https://fm1-editor.com/firmware/) — Firmware by category: synths, grooveboxes, samplers, chords, generative, tools, games.
- [mutant.cloud](https://mutant.cloud) — Firmware and tools for the FM-1 and SMK-37, filtered by tag, author and device; makers manage their own listings ([source](https://github.com/konsumer/mutantcloud)).
- [altstrument: FM-1](https://altstrument.org/devices/m-vave-fm-1) — The most complete directory: firmware and tools, with status, source and licence filters.
- [cicloid/awesome-fm-1](https://github.com/cicloid/awesome-fm-1) — Another curated FM-1 list with firmware, tools, and recovery notes.
- [Lapin/awesome-music-gear-firmware](https://github.com/Lapin/awesome-music-gear-firmware) — CC0 links-only list of custom firmware for music gear, FM-1 and SMK-37 included.
- [fm1-firmware-collection](https://github.com/2bbb/fm1-firmware-collection) — Every community FM-1 firmware found on GitHub (about 150 at last count) as git submodules pinned to each project's default branch, with a [catalog](https://github.com/2bbb/fm1-firmware-collection/blob/main/CATALOG.md) (also as JSON) and CI-built packages with SHA-256 sums in the releases for projects that publish none; handy for discovery, but check each project's own page and license before flashing.
- [GitHub topic: m-vave](https://github.com/topics/m-vave) — Repositories tagged with the M-VAVE brand.
- [The Firmware Hub](https://thefirmwarehub.com/) — Separate catalog of community firmware for M-VAVE devices, with per-device pages including the [SMK-37 Pro](https://thefirmwarehub.com/smk37/).
- [FM-1 Library](https://fm1-library.netlify.app/) — Spanish-language community catalogue (search, filter and sort) of FM-1 firmware built from The Firmware Hub's metadata; it hosts no `.fwsc` files and links to the original projects. ([source](https://github.com/raulcamaracarreon/fm1-library), no licence declared.)
- [Awesome FM-1 (firmware directory)](https://ekim-pl.github.io/awesome-fm1/) — Community directory of FM-1 firmware with publisher download links, repositories, release information and compatibility evidence, a companion to FM-1 Flasher for Android; contributions from authors welcome. [Source](https://github.com/ekim-pl/awesome-fm1).

## Official

- [M-VAVE](https://www.m-vave.com/) — Official manufacturer site and product ecosystem.
- [M-VAVE FM-1 product page](https://www.m-vave.com/product?id=fm-1) — Official specifications: six-operator FM engine, 32 algorithms, 128 presets, arpeggiator, 16-step sequencer, triple MIDI.
- [M-VAVE Downloads](https://www.m-vave.com/download) — Official firmware (M-UPGRADE installer), PC/mobile software, and documentation.
- **FM1 Open (V12)** — M-VAVE's own open firmware hub: an eight-track, six-engine groovebox firmware with 16 factory projects, a browser Workbench (LCD parameter editor, project save to device, firmware update, sample bank, MIDI/Bluetooth/clock), a ten-chapter user manual, and a downloadable offline HTML copy.
  - [Site](https://open.m-vave.com/fm1-workbench) — Workbench, manual, and firmware updater (Chrome or Edge for device transfer).
  - [Code](https://github.com/m-vave/fm1_open) — M-VAVE's official `m-vave/fm1_open` repository (Apache-2.0): FM1 Open V12 with 8 tracks, 8 sample slots, 16 FX demos, and the SDK.
  - [Source + SDK](https://open.m-vave.com/releases/V12/1b17bf93c34b37b6fe895491620fcaefe5093cb2c653ff8f8bd83923a6f537f3/FM1-Open-V12-Development-Kit.zip) — V12 development kit for building your own firmware.
  - [Official forum](https://forum.m-vave.com/) — M-VAVE's forum for sound design and composition.
- [Official firmware V15 image](https://yms-file-store.oss-cn-hongkong.aliyuncs.com/software/firmware/FM-1.fwsc) and [release notes](https://yms-file-store.oss-cn-hongkong.aliyuncs.com/software/releaseNote/firmware/FM-1.txt) — Direct links to the current official `.fwsc` and the changelog for every firmware version (custom firmwares expect you to be on V15 first).
- [FM-1 MIDI control reference (EN)](https://yms-file-store.oss-cn-hongkong.aliyuncs.com/software/releaseNote/firmware/FM-1%20MIDI%20EN.docx) — Official MIDI CC map, with the effects on their own MIDI channel.
- [FM-1 user manual (PDF)](https://m.media-amazon.com/images/I/A1WOydif9HL.pdf) — Multi-language printed manual (also mirrored on [Manuals+](https://manuals.plus/ae/1005012499001058)).

## Preset Packs

- [fm1-factory-presets](https://github.com/KingParamount/fm1-factory-presets) — FM-1 factory presets recovered as four standard DX7 bank dumps (piano/organ, guitar/bass, brass/woodwind, percussion/effects), with SysEx protocol notes, an FM synthesis tutorial PDF, and Python decoding tools.
- [DXcompanion.uk patch catalog](https://dxcompanion.uk/) — Four curated DX7 banks (best-of, drums/percussion, orchestral, extras/SFX) built from FM staples, DOS, and Sega Genesis game sounds; loadable via SysEx.
- [Digital X7](https://squaresawsound.gumroad.com/l/digital-x7) — Commercial DX7-compatible patch bank usable on the FM-1 via SysEx import.
- [Engedal's Yamaha DX7 presets](https://engedal.gumroad.com/l/cFMYB) — Commercial DX7 patch collection compatible with FM-1 SysEx import.
- [This DX7 Cartridge Does Not Exist](https://www.thisdx7cartdoesnotexist.com/) — Neural-network-generated DX7 cartridges, fresh on every reload, that load straight into the FM-1.
- [Ambient & Dreams](https://natlifesounds.com/product/ambient-dreams-for-m-vave-fm-1-fm-synthesizers/) — Commercial soundbank by NatLife Sounds made for the FM-1.

## Recovery

- [MvaveFM1Unbricker](https://github.com/Quixotic7/MvaveFM1Unbricker) — Script that restores a soft-bricked FM-1 over a plain USB cable with no extra hardware: it uses jl-uboot-tool, takes a verified backup of the whole flash, writes the firmware region at `0x4000`, and checks every byte (procedure confirmed by the r/MVaveFM1 community; read its safety rules first, unofficial).
- [M-Flasher](https://github.com/tidelands/m-flasher) — Unofficial tool to back up, restore, and reinstall firmware on the FM-1 and SMK-37 Pro / Elite over plain USB using the chip's built-in download mode (so it works even when the installed firmware is broken), and to install the open bootloader; it saves a backup before every write.
- [M-Unbricker](https://jvitkauskas.github.io/m-apps/unbricker/) — MIT rescue for a bricked FM-1 or SMK-37 using a second working unit and a USB-C cable, with no dongle and nothing installed on the working unit (step-by-step page for desktop Chrome/Edge, Android Chrome or iOS MIDIWeb). Tested on an FM-1 and an SMK-37 Pro, both ways. [Source](https://github.com/tidelands/m-unbricker).
- [FM-1 Rescue](https://github.com/pfkellogg/fm1-rescue) — MIT beta app (macOS and Windows in the [releases](https://github.com/pfkellogg/fm1-rescue/releases)) that lets a helper repair someone else's bricked FM-1 remotely through a small relay server, saving a full flash copy and writing M-VAVE's official V15; the owner approves each step. It has **not yet been tried on a real bricked unit**, and it is meant only for one that does not start. **AI-assisted** (commit history includes Claude co-authored commits). [Site](https://aikellogg.com/#/fm1-rescue).
- [synth-rescue (Cardputer ADV)](https://github.com/jvitkauskas/cardputer-synth-rescue) — MIT unbricker for the FM-1 and SMK-37 using only an M5Stack Cardputer ADV and a USB-C cable: it puts the unit in ROM download mode, backs up the whole 1 MiB flash to the SD card and installs m-bootloader plus a minimal open fm1-base firmware. Early release; it overwrites the whole flash, so keep the backup it makes.
- [FM-1-transporter](https://github.com/kurogedelic/FM-1-transporter) — Recovery tool referenced by the SLOOP documentation for an FM-1 that no longer starts after a failed custom-firmware install.
- [FM1 Unbricking For Dummies](https://github.com/GoodPerson42/FM1-Unbricking-For-Dummies) — Step-by-step guide (English and Russian) to reviving a hard-bricked FM-1 with an RP2040-Zero, using the cheapest method; no soldering required, Windows PC needed.
- [fm1-unbrick](https://github.com/carluxdevs/fm1-unbrick) — MIT Spanish-language visual guide for beginners to reviving a hard-bricked FM-1 (black screen, no USB) with an RP2040-Zero or XIAO RP2040 and MvaveFM1Unbricker, tested on a recent unit with the `0xB36014` flash chip on macOS; it backs up the flash twice and leaves the boot loader untouched.
- [FM-1 Mac Recovery](https://github.com/HuskiePJN/fm1-mac-recovery) — MIT tool to bring a bricked FM-1 with a black screen back to M-VAVE's firmware and bootloader using only a Mac and a USB-C cable (backup and restore over the chip's USB download mode). The author lists the units it worked on and says use at your own risk; **AI-assisted** (AGENTS.md in the repository, Claude co-authored commits).
- [fm1-pi-zero-recovery](https://github.com/YuriyKoshulap/fm1-pi-zero-recovery) — Recovery with a Raspberry Pi Zero; one unit, no licence.
- [FM-1 recovery with a Pi Pico (Spanish)](https://github.com/codeine4563-netizen/fm1-pico-recovery-guia-en-espa-ol-para-uso-de-raspberry-pi-pico-rp2040-) — Windows guide, tested on one unit.
- [fm1-backup](https://github.com/jvitkauskas/fm1-backup) — Full flash dump of one FM-1, reference only (contains M-VAVE firmware, no licence).

## Reverse Engineering

- [FM-1 Firmware Developers' Wiki](https://fm1-dev.github.io/wiki/) — Community-written reference for custom firmware authors on the FM-1 and SMK-37: hardware, boot chain, package format, installing, recovery and programming, with each fact tagged by its source. Text CC BY-SA 4.0 ([source](https://github.com/fm1-dev/wiki)). **AI-assisted** (commit history includes Claude co-authored commits).
- [fm1-custom-fw](https://github.com/aroum/fm1-custom-fw) — Reverse-engineering research on the FM-1 and the M-UPGRADE updater: JieLi AC791N hardware, teardown and case-opening notes with PCB photos, bootloader and memory map, the SysEx OTA frame layout, signature-verification findings, a SysEx scanner, and an experimental MIDI SysEx firmware flasher (untested on hardware). It also catalogs custom firmwares and JieLi tooling references.
- [fm1-mmu](https://github.com/salva/fm1-mmu) — Reference for the AC791N / WL82 memory management unit on the FM-1: how addresses translate and mappings are updated, with SRAM probes, cache measurements and demand-paging experiments, measured on one unit. No licence declared.
- [skiff-fm1 dossier](https://github.com/chancehouston/skiff-fm1/blob/main/m-vave-fm1-open-source-dossier.md) — MIT research dossier (November 2026) with confidence-tagged notes on the FM-1 hardware (JieLi AC791N/WL82), flash layout, update and recovery paths and the open-source firmware ecosystem. Research phase only, no firmware yet; the repository is set up for work with Claude Code, so the notes are AI-assisted. Unrelated to the Skiff firmware.
- [FM-1-RE](https://github.com/AL-255/FM-1-RE) — Firmware reverse engineering and update-protocol research: architecture and boot-chain overview, V13/V14 disassembly and function databases, OTA protocol and loader analysis, Windows updater decompilation, Ghidra scripts, and a Linux USB-MIDI OTA client with offline tests. Confirms a Dexed/msfa-derived six-operator FM engine; the `main` branch intentionally contains no replacement firmware (that lives on the `with-custom-firmware` branch).
- [FM1-LAB](https://github.com/AiBolitLab/FM1-LAB) — GPL-3.0 compatibility research on the two SPI NOR chips found in FM-1 units (Puya P25Q80 and UC25HQ80) and the LCD panels, with offline tools and a four-file patch to the CS-1 firmware source so it accepts both chips. The README says the patch passed virtual tests only, has not been qualified on a physical device and that a full hardware rewrite cycle was not confirmed; it ships no firmware or dumps. The release holds the patch and a research zip.
- [fm1_flasher.py](https://github.com/aroum/fm1-custom-fw/blob/main/fm1_flasher.py) and [fm1_ota.py](https://github.com/AL-255/FM-1-RE/blob/main/tools/fm1_ota.py) — Standalone CLI flasher and preset uploader from fm1-custom-fw, and the Linux USB-MIDI update client with offline protocol tests from FM-1-RE.
- [USB_KEY dongle notes](https://github.com/ip2k/lunar-modulator/blob/main/docs/10-usb-key-dongle.md) — Lunar Modulator's write-up of the RP2040 dongle that forces the AC791N into download mode over USB-C.
- [fm1-nes](https://github.com/Keitark/fm1-nes) — Experimental resources, board-support code, and a worked example (an NES player) for developing custom firmware on the FM-1's JieLi WL82: source-only SDK integration, build setup, and [application-only updates](https://github.com/Keitark/fm1-nes/blob/main/APP_UPDATES.md) that preserve the stock bootloader; see the [getting started guide](https://github.com/Keitark/fm1-nes/blob/main/GETTING_STARTED.md).
- [fm1-mdx](https://github.com/Keitark/fm1-mdx) and [fm1-doom](https://github.com/Keitark/fm1-doom) — Experimental spin-offs of fm1-nes: an MDX/PDX karaoke player (host-tested, not yet accepted on the FM-1) and a Doom engine port in progress; neither has an installable firmware.
- [fm1-polyseq](https://github.com/NOVALENTI/fm1-polyseq) — Polyphonic 16-step sequencer and hardware abstraction layer in strict C99, written from scratch for the FM-1's pi32v2 core.
- [sloopy-sloop-32](https://github.com/smhgzll/sloopy-sloop-32) — GPL-3.0 proof of concept running SLOOP natively on an ESP32-S3 with a PCM5102A DAC, with a browser standing in for the front panel.
- [mvave-fm1](https://github.com/maxfridbe/mvave-fm1) — Claude Code skills (plain Markdown, readable without an AI) plus a Podman build container covering how to back up, flash, restore and unbrick an FM-1 and how to write firmware (hardware API, memory map, chip rules, firmware catalog); written with AI assistance, so verify against the primary sources before flashing.
- [jukebox](https://github.com/dreaminganimal/jukebox) — MIT Android app (APK, Android 13 or newer with USB host) for switching firmware on the FM-1 over USB: before each flash it saves a verified "record" of the current firmware with its presets, songs and projects, then reads the flash back; switching back restores the record. It can browse an online catalog or import `.fwsc` files and 1 MiB backups, and builds on FM-1 Backup & Restore, the Android FM-1 Flasher and M-Flasher.
- [Felucca BUILDING.md](https://github.com/hugelton/Felucca/blob/main/BUILDING.md) — How to build a Felucca-family firmware from source.
- [MVAVE-M-UPGRADE-decompiled](https://github.com/entitymar/MVAVE-M-UPGRADE-decompiled) — Decompilation of the official updater application, for research.
- [jielie](https://kagaimiq.github.io/jielie/) — Reference site for the JieLi SoC family the FM-1's AC791N belongs to.
- [FM-1 MIDI Guide](https://m-vave-fm1-midi-guide.up.railway.app/) — Baud Girl's readable MIDI implementation: channels, effect CC map, SysEx, clock sync.
- [FM-1 SysEx protocol](https://github.com/KingParamount/fm1-factory-presets/blob/main/docs/protocol-and-provenance.md) and [OTA protocol docs](https://github.com/AL-255/FM-1-RE/blob/main/docs/io/11-ota-protocol.md) — Handshake, bank transfer, and 7-bit payload encoding, plus USB-MIDI update framing and memory layout.
- [fm1-banks](https://github.com/mene311/fm1-banks) — Themed DX7 bank collection (the 26 "mene311" banks bundled in the FM1 Editor & Librarian catalog).
- [fm1-dx7-patches-and-firmware](https://github.com/jonludwig1234/fm1-dx7-patches-and-firmware) — Collection of 3,891 DX7 32-voice SysEx banks (Yamaha ROM banks, the M-VAVE factory banks and community collections such as mene311, Aquanode and csantinc) plus the official stock firmwares V15 and V16, labelled MIT as a whole. **Rights:** the banks and the official firmware are other people's work redistributed under that blanket label, so check the originals before reusing them. No release.
- [ghidra-jieli](https://github.com/kagaimiq/ghidra-jieli), [jl-misctools](https://github.com/kagaimiq/jl-misctools), [jl-uboot-tool](https://github.com/kagaimiq/jl-uboot-tool) — JieLi toolchain used in the FM-1 reverse engineering: Ghidra processor support for pi32/pi32v2, firmware container utilities, and a UBOOT USB tool.
- [KVR Audio FM-1 thread](https://www.kvraudio.com/forum/viewtopic.php?t=632127) — Long-running community thread tracking firmware updates, SysEx editing support, and third-party tools.
- [Firmware update guide (Medium)](https://medium.com/@shelvindatt02/how-to-update-the-firmware-on-your-m-vave-fm-1-synthesizer-7bc4ea2c3bd5) — Step-by-step walkthrough of the M-UPGRADE SysEx firmware update process.
- [FM-1 firmware tracker (fwradar.com)](https://fwradar.com/p/m-vave-fm-1) — Firmware version history and changelog tracking for the FM-1.
- [fm1-rust](https://github.com/fm1-rust/fm1-rust) — Bare-metal Rust board support package for the FM-1 (`fm1` crate: CPU0 of the JieLi AC791N, `embedded-hal` 1.0, no allocator), built on Julius Vitkauskas's `fm1-blink-rust` proof of concept; blink, display and tone examples observed on an FM-1 with M-Bootloader 2.4. Builds firmware with the community pi32v2 toolchain. **AI-assisted** (commit history includes Claude co-authored commits).
- [fm-1-pattern-upload](https://github.com/EternalNooblet/fm-1-pattern-upload) — GPL-3.0 research and tool for loading sequencer patterns into an FM-1 that keeps M-VAVE's V16: it decodes the `SEQ64` flash bank, patches a pattern, rewrites both CRC32s and writes only those sectors; tested end-to-end in fm1-emu and against a simulated device rather than reported on hardware.
- [Amiga-FM1](https://github.com/mattankers/Amiga-FM1) — MIT first stage of an FM-1 emulator for 68k Amigas (PiStorm, Vampire): it runs the first 46.7 million instructions of a real firmware in step with fm1-emu, with no screen, sound or controls yet.
- [STINK.FM](https://github.com/StinkWind/STINK.FM) — MIT. Engineering reference: three agent skills and a 55-page PDF field guide on hardware, DSP, storage and device safety.
- [Melodee module SDK](https://github.com/keremimo/melodee-module-sdk) — MPL-2.0. C SDK and builder for Melodee synth modules on the FM-1 and SMK-37.
- [TATER](https://github.com/davydegravy/tater-fm1) — GPL-3.0. Framework for adding interactive lessons to an FM-1 firmware, with a C player and Markdown-to-pack tools. **AI-assisted** (commit history includes Claude co-authored commits).
- [fm1-dock-mf](https://github.com/joakimeriksson/fm1-dock-mf) — GPL-3.0. Module factory for fm1-dock with sanitizer and emulator checks. **AI-assisted** (commit history includes Claude co-authored commits).
- [fm1-lab modules](https://github.com/phixofor/fm1-lab) — MIT. Small C99 modules for firmware authors: loop capture, Markov phrases and take sharing. **AI-assisted** (commit history includes Claude co-authored commits).
- [fm1-kit (bk40-home)](https://github.com/bk40-home/fm1-kit) — GPL-3.0. Shared web code for one author's firmwares: patch librarian and installer pages. **AI-assisted** (commit history includes Claude co-authored commits).

## Not in the Indexes

Projects that none of the directories under [Where to Find Firmware and Tools](#where-to-find-firmware-and-tools) listed (the GitHub topic aside), or listed under another address, when checked on 2026-12-25. Recovery ones are under [Recovery](#recovery).

### Grooveboxes and drum machines

- [zp12-fm1-ucun](https://github.com/turbo399/zp12-fm1-ucun) — ZP12 2.5 build for units with UCUN flash; ZIPs only, no licence.
- [ACID FM](https://github.com/norfolkhacker/acid-fm) — IDM / braindance fork of JIANT FM, in development ([site](https://norfolkhacker.github.io/acid-fm/)).

### Synths

- [Harmonculette](https://mvave.ruminantaudioworks.com/harmonculette/) — Free four-note additive synth; no source or licence, older P25Q80 flash tested only in simulation.

### Ambient and generative

- [mdsmk](https://github.com/konsumer/mdsmk) — GPL-3.0 Mutable Dreams fork with SMK-37 builds.
- [Drift](https://github.com/thebrodi/fm1-drift) — Simple ambient Felucca fork.
- [genAMB](https://github.com/Kayman18/genAMB) — Generative firmware based on AMB-1, with piano and scale modes.

### Sequencers and samplers

- [Beiwagen](https://github.com/DPangerl/fm1-audiobase-forks) — GPL-3.0 USB sidecar for the OP-1 Field; effects not yet tested on hardware. Likely AI-assisted.
- [fel-tracker](https://github.com/tristanosuriani/fel-tracker) — Felucca-based tracker.
- [SlowMorph](https://github.com/r7819smith-oss/slowmorph) — Slow morphing between 2–8 samples ([site](https://r7819smith-oss.github.io/slowmorph/)).

### Editors and apps

- [FM1 Controller](https://www.zalmanim.com/2026/09/21/fm1-controller-vst3-mvave-fm-1-editor/) — Free Windows VST3/standalone editor with all 155 DX7 parameters.
- [mwave-fm1-linux-vst](https://github.com/speakingcolors/mwave-fm1-linux-vst) — AGPL-3.0 Linux controller plugin, early ([site](https://speakingcolors.github.io/mwave-fm1-linux-vst/)).
- [Pocket Six](https://github.com/nokill-pedal-co/pocket-six) — Browser six-operator FM synth that loads DX7 banks ([play](https://nokill-pedal-co.github.io/pocket-six/)).
- [FeluccaSynth](https://github.com/ErichHeinemann/FeluccaSynth) — MIT Akai MPC plugin with Felucca engines, no release.
- [FM-1 Recorder](https://github.com/toonvank/fm1-recorder) — GPL-3.0 Linux recorder for firmwares with USB audio.

### Development, emulators and hardware

- [ac791n-fft](https://github.com/micrubdev/ac791n-fft) — Apache-2.0 Rust FFT spectrum analyzer library. **AI-assisted**.
- [fm1-firmware-review](https://github.com/lucasegea/fm1-firmware-review) — MIT source-safety review service (Spanish report); not a hardware test. **AI-assisted**.
- [FM-1 Bootloader check](https://fm-1.drewr.dev/bootloader-check/) — Note on firmwares that can trap users with a changed bootloader.
- [FM-1 for Android](https://github.com/NaustudentX18/fm1-android) — APK of the fm1-emu emulator; no source or licence.
- [m-accelerator](https://github.com/jvitkauskas/m-accelerator) — CC0 coprocessor and microSD board design, **unbuilt and untested**.
- [FMX](https://github.com/kronicd/mvave_fm1_m_chip) — Internal expansion board design, **unbuilt and untested**, no licence.
- [FM-1 Case 180](https://github.com/ekim-pl/fm1-case180) — Printable parametric cover.
- [FM-1 Recase](https://github.com/ekim-pl/fm1-recase) — Printable replacement shell, prototype; no licence.
- [M-VAVE Cashdesk](https://github.com/ekim-pl/mvave-cashdesk) — Printable desk dock with SMC-PAD or SMC-Mixer; selling prints forbidden.
- [FM-1 vintage laser-cut case](https://github.com/sgmk/fm-1-parametric-vintage-case-for-lasercutting) — CC-BY-SA-4.0 wooden-cheek enclosure.
- [Replicant STL Files](https://github.com/DanimanX/ReplicantSTLFiles) — GPL-3.0 desktop dock for the FM-1 and other gear.

## Community and Reviews

- [Synth Anatomy review](https://synthanatomy.com/2026/07/m-vave-fm-1-review-low-budget-pocket-fm-ynthesizer-with-iconic-sounds.html) — Hands-on review of the budget pocket FM synth.
- [Synth Anatomy: V15 update](https://synthanatomy.com/2026/07/m-vave-fm-1-a-budget-friendly-dx-7-style-desktop-fm-polysynth.html) — Coverage of the V15 firmware update and new features.
- [Synth Anatomy: FM-1+VA](https://synthanatomy.com/2026/09/baud-girl-fm-1-va-custom-m-vave-fm-1-firmware.html) — Coverage of the Baud Girl FM-1+VA custom firmware.
- [Sonicstate: free custom firmware](https://sonicstate.com/news/2026/09/29/free-custom-firmware-for-mvave-fm-1-/) — News coverage of the first free custom firmware for the FM-1.
- [Piano & Synth Magazine: FM-1+VA](https://pianoandsynth.com/m-vave-fm-1-custom-firmware-with-added-virtual-analog-drops/) — Coverage of the FM-1+VA custom firmware release.
- [Synth Anatomy: patch librarian](https://synthanatomy.com/2026/07/m-vave-fm-1-patch-librarian.html) — Coverage of the browser-based patch librarian simplifying DX7 sound transfer.
- [Piano & Synth: custom firmware collection](https://pianoandsynth.com/m-vave-fm-1-custom-firmware-collection/) — Comparison table of the FM-1 custom firmwares.
- [Time To House: FM-1 article](https://timetohouse.com/en/articles/m-vave-fm-1-budget-dx7-fm-synth) — Launch article on the budget DX7-style synth.
- [Noizefield: SLOOP](https://www.noizefield.com/news/sloop-custom-firmware-turns-m-vave-fm-1-into-4-track-groovebox) — News coverage of the SLOOP groovebox firmware.
- [Synthtopia: alt firmware options](https://www.synthtopia.com/content/2026/10/04/alt-firmware-options-for-the-m-wave-fm-1-pocket-synthesizer/) — Roundup of the first alternative firmwares (Felucca, Baud Girl, Groove OS) with demo videos.
- [Drey Andersson: 7 custom firmwares ranked](https://dreyandersson.com/blog/m-vave-fm-1-custom-firmware/) — Comparison and ranking of the FM-1 custom firmwares, noting the scene's pace (dozens of forks within days).
- [Plugg Supply forum thread](https://plugg-supply.net/forum/gear-plugins/m-vave-fm-1-patch-librarian-free-browser-tool-for-dx-7-sound-transfer) — Discussion of the free browser patch librarian for DX7 sound transfer.
- [SLOOP lessons and mini guides](https://aureliacodex5-sketch.github.io/fm1-sloop-guide/) — Interactive lessons, browser audio and FAQ for the SLOOP firmware in Italian, English, Russian and Spanish; it sends nothing to the instrument ([source](https://github.com/aureliacodex5-sketch/fm1-sloop-guide), no licence).
- [Synthtopia announcement](https://www.synthtopia.com/content/2026/07/13/m-vave-introduces-fm-1-fm-pocket-synthesizer/) — Introduction of the FM-1 pocket synthesizer.
- [MATRIXSYNTH announcement](https://www.matrixsynth.com/2026/06/new-mvave-fm1-mini-fm-synthesizr.html) — Initial coverage of the FM-1.
- [MATRIXSYNTH: V15 firmware](https://www.matrixsynth.com/2026/07/m-vave-fm-1-v15-firmware-update-new.html) — Coverage of the V15 firmware update.
- [Sonicstate reviews roundup](https://sonicstate.com/news/2026/07/10/m-vave-fm-1-reviews-/) — Aggregated early reviews and impressions.
- [rackears.io buyer's guide](https://www.rackears.io/products/m-vave-fm-1) — Specs, pricing context, and video demos.
- [Tao of Mac notes](https://taoofmac.com/space/com/m-vave/fm-1) — Personal notes and links collected on the FM-1.
- [Gearspace thread](https://gearspace.com/threads/m-vave-fm-1.1465371/) — Community discussion covering sound quality, build, and tools.
- [Elektronauts thread](https://www.elektronauts.com/t/m-vave-fm-1/252170) — Community discussion and tips.
- [Firmware V09 overview video](https://www.youtube.com/watch?v=n-TShi-a5OA) — Video walkthrough of firmware V09 features and the upgrade process.
- [M-VAVE FM-1 review video](https://www.youtube.com/watch?v=eAMhxsnagx8) — Video review of the synth.
- [M-Vave FM-1 Review - The $70 Pocket DX-7 (Synth Anatomy)](https://www.youtube.com/watch?v=q3e2zH_-5I8) — Synth Anatomy's video review.
- [M-VAVE FM-1 Sound Import Tutorial (M-VAVE)](https://www.youtube.com/watch?v=zDfeGawNeJU) — Official tutorial on loading DX7 banks over SysEx.
- [Using MIDI CC's with the FM-1 (Maks Makes)](https://www.youtube.com/watch?v=vWRd1A8I3gc) — Working out the effect CC numbers before M-VAVE published them.
- [FM-1 as a Bluetooth MIDI controller (jesuzmario)](https://www.youtube.com/watch?v=Eu2BY2PxT5M) — Driving an iOS synth app over BLE MIDI.
- [Can M-VAVE FM-1 make a FULL SONG? (jesuzmario)](https://www.youtube.com/watch?v=a3yb4juRSuE) — No-talking demo tune using the factory sounds.
- [FM-1 VA full tutorial (NatLife Sounds)](https://www.youtube.com/watch?v=jfuoEBIUsEE) — Walkthrough of the Virtual Analog engine and new sequencer.
- [Felucca 0.9 and new presets (AutoHot, Russian)](https://www.youtube.com/watch?v=UzgbDjsFEpY) — Russian-language walkthrough and sound demo of Felucca 0.9.
- [Felucca first look (Stanley Gurvich)](https://www.youtube.com/watch?v=EzFknmhtKZk) — Multi-sequencer, nine engines, and scale mode.
- [Felucca 0.9-beta jam session (2403R / Case Woo)](https://www.youtube.com/watch?v=XEK4VhsYwCE) — Live performance on Felucca.
- [Synth Anatomy: FM-1 Open](https://synthanatomy.com/2026/10/m-vave-fm-1-open-the-green-light-for-custom-firmware-and-community-hacks.html) — Article on M-VAVE opening the FM-1 firmware to community developers.
- [Synthtopia: M-VAVE opens FM-1 firmware](https://www.synthtopia.com/content/2026/10/20/m-vave-officially-opens-fm-1-firmware-to-developers-with-new-workbench-sdk/) — News on the official browser workbench and SDK.
- [Synthtopia: fm1-dock](https://www.synthtopia.com/content/2026/10/26/latest-fm-1-firmware-lets-you-load-4-synth-engines-swap-them-on-the-fly/) — News on the firmware that loads four synth engines and swaps them on the fly.
- [MATRIXSYNTH: new M-VAVE firmware](https://www.matrixsynth.com/2026/10/m-vave-just-released-new-firmware-for.html) — News post on the official V16 firmware.
- [Sonic State at Music China 2026](https://www.matrixsynth.com/2026/10/m-vave-fm-1-and-more-music-china-2026.html) — Video interview with M-VAVE about the FM-1, its open firmware and the wider controller range (via MATRIXSYNTH).
- [Hacker News: FM-1 firmware reverse engineering](https://news.ycombinator.com/item?id=49994065) — Discussion of the JieLi AC791N reverse-engineering write-up and why the update protocol is not a safe recovery path.
- [Shrub, Gently](https://github.com/slowphase/shrub-gently) — Free illustrated beginner's handbook (68-page PDF, CC BY-SA 4.0) in eight lessons on wavetable synthesis on the FM-1 running SHRUB; the editable source is in the repository.
- [Learn Shrub](https://github.com/ernestryles/LearnShrub) — Duolingo-style lessons for the FM-1 running SHRUB firmware V2.62: a static web app (add it to the iPhone Home Screen and it works offline, with progress stored on the device). Pre-alpha, no licence and no release.
- [FM-1 Lab](https://github.com/HowManyOliversAreThere/fm1-lab) — MIT installable web app with 14 FM synthesis lessons for the FM-1: a simulated panel, exercises, M-VAVE's V15 firmware running on fm1-emu, a six-operator synth with DX7 `.syx` import and export, and ear training. Works offline.
- [M-VAVE FM-1 Notes](https://daviddwlee84.github.io/M-VAVE_FM-1/) — Personal notes in Traditional Chinese ([source](https://github.com/daviddwlee84/m-vave_fm-1), no licence declared) on flashing and recovery, a firmware map, SLOOP and the author's own unit, plus a workflow for letting coding agents operate the device safely; the repository carries `CLAUDE.md` and `AGENTS.md`.
- [The Flash Seer](https://seer.stephen8n.com) — Web toy ([source](https://github.com/stephencummins/fm1-seer), code MIT, artwork under separate terms): a coin-op fortune cabinet whose animatronic seer asks seven questions and then names the firmware from The Firmware Hub you should flash.
- [M-VAVE FM-1 Korean guide](https://despild.github.io/MVAVE-FM1/) — Korean-language step-by-step guide with photos for JIANT FM V10.8.74: from a first drum and bass bar to a finished four-track, four-section song made on the FM-1 ([source](https://github.com/despild/MVAVE-FM1); no licence declared).
- [FM-1 у картинках (Ukrainian guide)](https://noelravytski-jpg.github.io/fm1-guide-ua/) — Unofficial illustrated guide to the FM-1 in Ukrainian, a single HTML page ([source](https://github.com/noelravytski-jpg/fm1-guide-ua); no licence declared). **AI-assisted** (Claude co-authored commits).
- **JIANT FM Field Guide** — Unofficial English-language interactive guide to JIANT FM V10.9.07 (18 lessons from "what is sound?" to a first song, a goal coach with 22 goals, two jams, a panel map, a 20-screen explainer and a combo finder) with the real firmware running in the browser as WebAssembly. The guide is MIT and the bundled firmware and screen captures stay GPL-3.0-only (the repository's licence field reads "other"); the README says every fact is checked against JIANT FM's source and manual, and the manual wins on any disagreement. **AI-assisted** (Claude co-authored commits).
  - [Site](https://atomoutput.github.io/jiant-fm1-guide/) — The guide.
  - [Code](https://github.com/atomoutput/jiant-fm1-guide) — Source repository.
- **FM-1 Easy Guide** — Plain-words beginner's guide to the FM-1 written because the official manual is hard to read and predates the V15 sequencer changes: one-page lessons on every button, first sounds, loops, and beats, plus an interactive follow-along demo.
  - [Site](https://pingywon.github.io/fm1-easy-guide/) — Project page with the 31-page PDF guide and [interactive demo](https://fm1-demo.pingywon.workers.dev).
  - [Code](https://github.com/pingywon/fm1-easy-guide) — Source repository.
- [Carnet FM-1](https://github.com/kxrz/carnet-fm1) — French log of one owner's firmware trials, backups and notes on the newer flash chip. No licence declared. **AI-assisted** (commit history includes Claude co-authored commits).

## Notes

- Always back up your 128 factory presets before installing custom firmware or bulk-importing SysEx banks.
- Custom firmware (e.g. Groove OS, Felucca, SLOOP, Melodee, X0X, Flowstate, FM-1+VA) and reverse-engineered tools are unofficial and not supported by M-VAVE; read the relevant project's disclaimers before flashing.
- The FM-1's sound engine is Dexed-based, so most DX7 SysEx patches and editors work with minor caveats — check each tool's notes on send/receive support.

## Contributing

Pull requests are welcome. Include the tested firmware version, operating system, and a short description of the resource.
