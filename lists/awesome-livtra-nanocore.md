# Awesome LIVTRA NANOCORE, MOSAIC and TPE-S10

> A curated list of official and community resources for LIVTRA's multi-effects pedals: NANOCORE and MOSAIC (sharing the ToneCommand and RESONA software) and the TPE-S10 with looper and drum machine. For the rest of the range see the [LIVTRA list](awesome-livtra.md); for the RESONA BOX, its [own list](awesome-livtra-resona-box.md).

## Contents

- [Official](#official)
- [Devices](#devices)
- [Unofficial Editors and Tools](#unofficial-editors-and-tools)
- [Custom Firmware and Reverse Engineering](#custom-firmware-and-reverse-engineering)
- [Manuals](#manuals)
- [Community and Reviews](#community-and-reviews)
- [Videos](#videos)

## Official

- [LIVTRA downloads](https://livtramusic.com/downloads) — Official download center: ToneCommand Upgrader for Windows and macOS (with support for NANOCORE and MOSAIC firmware 1.12), firmware, manuals, and release notes for the whole range.
- [ToneCommand for Android](https://play.google.com/store/apps/details?id=com.livtra.nanocore) — Android companion app for connecting to NANOCORE, editing presets, managing blocks, and importing/exporting bundles.
- [RESONA](https://livtramusic.com/resona) — Official tone-capture technology and desktop app that turns NAM A2 captures into LIVTRA's `.ead`/`.eadl` format for the MOSAIC and NANOCORE; LIVTRA says full RESONA is more accurate than the quick "Flash" import done by dragging an A2 file into ToneCommand (vendor claim).
- [LIVTRA Tone Library](https://livtramusic.com/tones) — Official community library of amp and pedal captures for compatible LIVTRA devices (guitar, bass, other), with likes, uploads and a beta program for upcoming firmware.

## Devices

- [LIVTRA NANOCORE product page](https://livtramusic.com/products/nanocore/content-en.html) — Official product information covering effects, RESONA-ready captures, imports, software, and custom themes.
- [LIVTRA MOSAIC product page](https://livtramusic.com/products/mosaic/content-en.html) — Official page for the MOSAIC mobile multi-effects processor (three metal footswitches, NAM A2 and IR loader), the larger sibling of the NANOCORE that shares its editing software and firmware 1.10 updates.
- [LIVTRA TPE-S10 product page](https://livtramusic.com/products/tpe-s10) — Official page (marked New) for the battery-powered multi-effects for guitar and bass: ten effect blocks in one chain, 128 presets, 80 amp slots for RESONA OMNI profiles and NAM A2 Lite models, 80 IR slots beside 20 cabinets, a two-track looper (five loops of five minutes each, overdub, undo and redo, bar sync) and a drum machine with 40 songs and 40 kits, plus Synth Mode, USB audio and MIDI. The unofficial `nanocore-cli` README also uses the code TPE-S10 for the NANOCORE, so the naming may overlap; the product index lists it separately.

## Unofficial Editors and Tools

- **NanoCore Editor** — Unofficial online editor for NANOCORE, verified against real hardware with firmware 1.04 and later.
  - [Site](https://lucanenni.github.io/livtra-nanocore-editor/) — Hosted online editor.
  - [Code](https://github.com/lucanenni/livtra-nanocore-editor) — Source repository.
- **NANOCORE Live + Editor** — Unofficial installable web app that adds a stomp and expression layer to the NANOCORE: real footswitches and expression pedals connect to the browser, which translates their MIDI into NANOCORE CC and SysEx; also a preset editor, a live view, tap tempo and a demo mode without the pedal (Web MIDI or direct Web Bluetooth). No licence declared, no release.
  - [Site](https://nanocore-live.immanuelmundary09.workers.dev/) — Hosted app.
  - [Code](https://github.com/Imman-coder/nanocore-live) — Source repository.
- [nanocore-controller](https://github.com/dvilelaf/nanocore-controller) — Unofficial local control for the NANOCORE: a command-line tool, Python library, and web editor over Bluetooth or USB MIDI, with lossless backup/restore and an audit log of every write; firmware updates are not implemented and the protocol was reverse-engineered from the official ToneCommand app. Writes to the pedal's flash, so keep a backup.
- [nanocore-cli](https://github.com/Golevka2001/nanocore-cli) — Unofficial Rust command-line tool (documentation in Chinese and English) that drives a NanoCore (TPE-S10) over USB-MIDI: preset switching, the 8 effect modules (on/off, model, parameters), chain order, and reading and writing IR and amp assets, including exporting and importing presets as `.npreset` files.
- **Tonebook** — MIT, Portuguese-language (English version available) browser tool for the NanoCore over Web MIDI (Chrome, Edge or Brave, firmware 1.04 or newer): song-tone presets (Radiohead, Nirvana, Tame Impala and others), live parameter adjustment, naming and saving a preset to the pedal, and AI-generated tones for new songs from a JSON. Independent of LIVTRA; it does not switch the amp or IR (set those on the pedal) and writes only when you confirm Save.
  - [Site](https://patogordo.github.io/Tonebook/) — Live app.
  - [Code](https://github.com/patogordo/Tonebook) — Source repository.
- [LivtraNanocore (Arduino MIDI controller)](https://github.com/Xander-Electronics/LivtraNanocore) — Arduino MIDI controller project for the NANOCORE. Unverified: the repository has no README yet.
- [JimCommanD](https://github.com/3rud1te/JimCommanD) — Independent, experimental Intel-Mac controller for the **MOSAIC**: native CoreMIDI app with a simulator and local libraries, built because the inspected ToneCommand builds shipped only Apple Silicon binaries; NAM/IR uploads and firmware updates are unfinished. Its protocol research may also help with the NANOCORE.
- [NanoCore Desktop Editor](https://github.com/stevecrow74/Livtra-Nanocore-Desktop-Editor) — MIT unofficial Python/Tkinter desktop editor for the **NANOCORE** on Debian, Ubuntu and Raspberry Pi OS: uses MIDI SysEx and control messages over USB to inspect and change presets, effect parameters and global settings, with a self-contained installer script. The README says some preset-name and parameter features need MIDI input support in the pedal firmware. No release.
- [mosaic-tone-lab](https://github.com/ude-ctrl/mosaic-tone-lab) — MIT independent Portuguese-language tone library for the **MOSAIC**: Python scripts that generate importable preset banks (multi-purpose, RHCP, classic/southern rock) from your own native `.npreset` backup, with a versioned catalogue and calibration notes. The README says the banks are still "candidates", not sound-approved, and no backups, AMP/IR models or personal banks are published. No release.
- [t3k-nanocore](https://github.com/Fauxe24/t3k-nanocore) — Browser tool ([site](https://fauxe24.github.io/t3k-nanocore/); Chrome or Edge over USB-C or BLE-MIDI, Bluefy on iPhone) to search TONE3000, convert A2-Lite captures and cabinet IRs to the NANOCORE's formats (a NA2L file with CRC check; IRs resampled to 48 kHz, 1,024 taps) and upload them to any of the 30 AMP and 30 IR slots, with slot renaming and local `.nam`, `.na2l` and `.wav` upload. Requires NANOCORE firmware 1.2 or later and a TONE3000 account for the catalogue. A new repository (December 2026); no licence declared, no release. The README does not say how much it was tested on hardware.
- [Rigware Controller](https://github.com/saadman97/rigware-controller) — Android (8 or newer) foot-switch controller for the NANOCORE over Bluetooth or USB MIDI, with editable layouts, motion on knobs and buttons, scenes and WAV or TONE3000 cab loading (APK in the releases). It never writes to saved presets, only to a cab slot when you load one, after asking. Made by Rigware, which also sells the pedal; no licence declared for the app. **AI-assisted** (commit history includes Claude co-authored commits).
- **audio-events-midi** — Web app (installable PWA) that plays backing-track audio files and fires MIDI events at set points over BLE or USB, mainly to switch presets during a song. It supports the NANOCORE (padded preset numbers 01-64) alongside other multi-effects, and can drive several devices at once; the author notes that USB + BLE and SysEx combinations have had little testing.
  - [Site](https://hnikolov.github.io/audio-events-midi/) — Hosted web app.
  - [Code](https://github.com/hnikolov/audio-events-midi) — Source repository.

## Custom Firmware and Reverse Engineering

- **re-nanocore (UniVibe)** — Unlicensed reverse-engineering project for the NANOCORE: firmware package decoding, executable analysis, DSP reconstruction and custom effects in modified application firmware. It ships a browser installer that replaces Velvet Vibrato (MOD 10) with UNIVIBE on firmware 1.10, 1.11 and 1.12 only, backs up the OS partition first and offers a restore. Unofficial: it flashes modified firmware, so keep the backup it makes.
  - [Site](https://jcuhnoio.github.io/re-nanocore/) — Browser installer.
  - [Code](https://github.com/jcuhnoio/re-nanocore) — Source repository, tools and findings.
- **Lumen OS** — GPL-3.0 custom firmware UI for the NanoCore that runs on top of the stock 1.2 sound engine: pedal-board home screen, block editor, chain reordering on the pedal, preset backup and restore, and a browser WebUSB flasher that backs up the OS partition first and can restore stock 1.2. Unofficial and experimental, per the README; no release. **AI-assisted** (commit history includes Claude co-authored commits).
  - [Site](https://28spawn.github.io/lumen/) — Project page and browser installer.
  - [Code](https://github.com/28spawn/lumen) — Source repository.
- [1994 On NanoCore](https://github.com/matthewmackes/ephemeral_team_releases) — Replacement firmware for the NANOCORE that turns it into an amp capture (two built in, or your own) followed by a 1994-style effects processor with 41 programs, with a Linux and Windows installer that backs up the stock firmware and can restore it. Beta test release for stock firmware 1.10 only, run on one pedal (the maker's); the installer is MIT, the firmware is closed source, and installing loses your stock presets with no backup of them. Not affiliated with LIVTRA. **AI-assisted** (commit history includes Claude co-authored commits).
- [nanocore-toolkit](https://github.com/soficis/nanocore-toolkit) — GPL-3.0 tools and reverse-engineered formats (the NA2L amp-model blob, the 31-byte slot-info, SysEx notes), produced while replacing all 30 AMP slots with NAM A2 Lite captures: a CLI that converts `.nam` to the pedal's blob and uploads and verifies over USB MIDI, read-only and flashing WebUSB pages, and a UniVibe patch for firmware 1.2, a build no other public project covers. It writes to the pedal and flashes modified firmware, so back up first.
- [nanohardcore](https://github.com/Plieuw/nanohardcore) — GPL-3.0 Dutch-language effect chain meant as alternative firmware for the NANOCORE: a TR-909 bass drum modelled at component level and calibrated on real units, a Sherman Filterbank-style switched-capacitor filter and a Mackie 1202-VLZ PRO channel, with demos, regression tests and an RV32 build. The beta pre-release (for NANOCORE firmware 1.2) installs from a [browser installer](https://plieuw.github.io/nanohardcore/install/) (desktop Chrome or Edge): after three seconds of stock start-up it replaces the whole effect chain and amp/NAM with its own chain and screen, falls back to the stock chain on CPU overload and keeps the native updater for going back. **Not yet tested on hardware** by the author; back up first. Not affiliated with LIVTRA, Roland, Sherman or Mackie. **AI-assisted** (`CLAUDE.md`, `AGENTS.md`, Claude co-authored commits).
- [OpenMOSAIC](https://github.com/GhencianTimotei/OpenMOSAIC) — GPL-3.0 open firmware for the **MOSAIC** with a Mac app to control it: up to 16 modules in any order (NAM A2 captures, cab IRs, bass synth and more), 24 presets, USB audio and USB MIDI. It replaces the stock firmware (the README says ToneCommand restores it, erasing your IRs and captures) and leaves the bootloader alone; updating over USB needs a Mac. Nightly pre-releases carry the firmware image and the Mac app. Not affiliated with LIVTRA. **AI-assisted** (commit history includes Claude co-authored commits).
- [ABYSS MORPH](https://github.com/jasperjk/abyss-morph) — MIT experimental 48 kHz guitar DSP for the NanoCore, with a RISC-V callback testbed and the NEXUS desktop editor for the stock firmware. Source and offline tests only: no flashable image, no release and no verified recovery procedure, and the README says not to install the review ELF on a pedal.

## Manuals

- [NANOCORE official manuals](https://livtramusic.com/downloads) — Select NANOCORE in the download center for the official user manual (English and Chinese) and the MIDI Control User Guide (firmware 1.04 or later).
- [NANOCORE user manual](https://ae-pic-a1.aliexpress-media.com/kf/Sf935a7af6cb64376869faa22e0bdc334i.pdf) — User manual mirror covering editing, saving tones, connections, and USB-C recording.

## Community and Reviews

- altstrument: [NANOCORE](https://altstrument.org/devices/livtra-nanocore), [MOSAIC](https://altstrument.org/devices/livtra-mosaic) — Directory pages of third-party firmware and tools.
- [LIVTRA MOSAIC (VGuitar Forums)](https://www.vguitarforums.com/smf/index.php?topic=40257.0) — Community thread with the firmware 1.10 release notes (new Gate release, Auto Gate sensitivity and release, Motion Wah on FX2, new MOD effects, click fixes) and notes on converting NAM A2 files through RESONA or ToneCommand; it also lists a 1.11 section that could not be confirmed on the official downloads page.
- [LIVTRA NANOCORE (VGuitar Forums)](https://www.vguitarforums.com/smf/index.php?topic=39964.0) — Community thread on the NANOCORE.
- [Broke Beats pt1: A £37 Interface & Multi FX (SonicState)](https://sonicstate.com/news/2026/09/16/broke-beats-synth-hardware-on-a-shoestring/) — Short budget write-up (16 September 2026) of the NanoCore (30 amp slots that load RESONA captures, 30 cabinet slots with third-party IR import, delay, modulation and reverb); not a full review.
- [Livtra Mosaic specs (Stompbox Garden)](https://www.stompboxgarden.com/gear/pedal/17848/livtra-mosaic) — Spec sheet: headphone output, Bluetooth audio and MIDI, mobile and desktop editing, built-in battery.
- [LIVTRA NANOCORE PRO TPE-S10 (VGuitar Forums)](https://www.vguitarforums.com/smf/index.php?topic=40434.0) — Community thread on the TPE-S10.

## Videos

- [Free NANOCORE tones video](https://www.youtube.com/watch?v=f8z6Z2T2w28) — Video offering four free NANOCORE tones—clean, chorus, crunch, and solo—with download links in the description.
- [NANOCORE review and ToneCommand walkthrough](https://www.youtube.com/watch?v=hIfY65IPULc) — Portuguese review covering ToneCommand, EQ, audio separation, drum loops, capture downloads, themes, and firmware updates.
- [Pocket review Livtra Mosaic (Caverna Guitars)](https://www.youtube.com/watch?v=cVF9JxpcvfQ) — Hands-on pocket review of the MOSAIC.
- [A $60 Quad Cortex? Livtra Mosaic (Vito Astone Music)](https://www.youtube.com/watch?v=pR2kzWjjq5g) — Review and demo of the MOSAIC.
- [MOSAIC working-musician review (note.com)](https://note.com/arai_shoma/n/ne97b8dded8a4) — Written review of the MOSAIC finding its Stomp Mode smooth and usable live, with some reservations about the tuner.
- [Mosaic by Livtra (rockboard PedalPedia)](https://www.rockboard.de/en/pedalPedia/Livtra/Mosaic/8632704377/) — Spec sheet: three metal footswitches, color TFT display, wireless mobile and desktop editing.
- [Livtra Mosaic – Revisión y Test (Daniel Carreto)](https://www.youtube.com/watch?v=jcgCXHJnyzM) — Spanish-language review and test of the MOSAIC.
- [Livtra Mosaic – Tutorial de actualización de firmware (Daniel Carreto)](https://www.youtube.com/watch?v=IAzHk2ILXdU) — Spanish-language walkthrough of updating the MOSAIC firmware.
- [LIVTRA TPE S10: a new device is coming (LIVTRA)](https://www.youtube.com/watch?v=_U6lQMaoZfw) — Official announcement video.
- [TPE-S10 unboxing and feature check (ISAMU the guitar)](https://www.youtube.com/watch?v=xpo_cMboodI) and [all 60 built-in synth tones](https://www.youtube.com/watch?v=CGQBuwJnmNI) — Japanese videos covering the features, the Tone Command PC editor and a sound check of the synth mode.
- [TPE S10 effects and synth test (Re-Fav)](https://www.youtube.com/watch?v=xOqZFGKLPO0) and [looper test](https://www.youtube.com/watch?v=S8Q-bDANyeQ) — Thai videos.

## Notes

- TPE-S10: no independent editors, firmware projects, manual or in-depth review were found. Some sellers and videos call it NANOCORE PRO, and the unofficial `nanocore-cli` README uses the code TPE-S10 for the NANOCORE, so check which pedal a resource means.
- Always back up presets before updating firmware or importing third-party files.
- Verify exact model and firmware compatibility before using a preset or software package.
- Unofficial mirrors and community resources should be checked against the manufacturer’s documentation.

## Contributing

Pull requests are welcome. Include the tested device, firmware version, operating system, and a short description of the resource.
