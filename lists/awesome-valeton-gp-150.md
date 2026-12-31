# Awesome Valeton GP-150

> A curated list of official and community resources for Valeton GP-150.

## Contents

- [Official](#official)
- [Manuals](#manuals)
- [Unofficial Editors and Tools](#unofficial-editors-and-tools)
- [NAM and TONE3000](#nam-and-tone3000)
- [Preset Packs](#preset-packs)
- [Reverse Engineering](#reverse-engineering)
- [Community and Reviews](#community-and-reviews)
- [Mirrors](#mirrors)

## Official

- [Official downloads](https://www.valeton.net/download/) — Official Valeton download hub for firmware, software, manuals, and product files.
- [Valeton GP-150 product page](https://www.valeton.net/product/gp-150/) — Official product page with specifications, software, and firmware links.
- [Valeton Suite app](https://apps.apple.com/us/app/valeton-suite/id6739420888) — Official iOS companion app for tone editing, patch management, and updates over Bluetooth ([Android version](https://play.google.com/store/apps/details?id=com.sonicake.gp_5)). Recent releases add GP-150/GP-180 firmware V1.1.1 support and loading of converted NAM A2 files.
- [Windows 11 firmware update fix](https://www.sweetwater.com/sweetcare/articles/valeton-gp-series-firmware-update-fix-on-windows-11/) — SweetCare guide for firmware update problems on Windows 11 (see also the [official Valeton notice](https://www.valeton.net/win11-technical-notice/)).

## Manuals

- [GP-150 online manual](https://www.valeton.net/wpfd_file/gp-150_online-manual_en_firmware-v1-0-5-pdf/) — Online GP-150 manual with operating instructions, signal-chain information, and firmware-specific details.
- [GP-150 manual mirror](https://www.manualslib.com/manual/4387184/Valeton-Gp-150.html) — Mirror of the GP-150 manual, useful for browser reading and quick searches.

## Unofficial Editors and Tools

- **Valeton GP-150 Editor** — Browser-based preset editor and librarian over WebMIDI (Chrome/Edge, pedal on USB), with no vendor SDK or backend: reads every preset, edits blocks, models, and parameters live, renames and reorders presets and blocks, and browses SnapTone captures and IRs. A fork of the GP-5/GP-50 editor that adds GP-150 support (beta: read first and back up your presets before writing).
  - [Site](https://lucanenni.github.io/valeton-gp150-editor/) — Hosted editor, zero setup.
  - [Code](https://github.com/lucanenni/valeton-gp150-editor) — Source repository (MIT), forked from the [original GP-5/GP-50 project](https://github.com/drewmerc302/valeton-gp50), whose hosted build has been retired by its author.
- [VLTN Tone Studio](https://github.com/grzmol/vltn-tone-studio) — GPL-3.0 desktop editor and librarian (Windows, macOS and Linux builds in the [releases](https://github.com/grzmol/VLTN-Tone-Studio/releases); Bluetooth MIDI for the GP-150 and GP-180) for the GP-5, GP-50, GP-150, GP-180, GP-200, GP-200LT and GP-200JR: live tone editing over USB, sorting and backing up every slot, matching a song's guitar tone, and bringing NAM captures and IRs from TONE3000 to the pedal. Check its device table for the GP-150 feature coverage.
- [Valeton GP preset sorter](https://github.com/ciyi/Valeton-GP-Preset-Sorter) — Open-source utility for reordering GP preset files before importing them with Valeton software.
- [Custom firmware for GP-150 and GP-180](https://thegearforum.com/threads/custom-firmware-for-gp-150-and-gp-180.12050/) — Community discussion about unofficial custom firmware; unofficial and unsupported, so back up first.
- [Valeton Matrix](https://simonas.uk/valeton) — Experimental custom firmware for the GP-150 and GP-180 (Matrix, built on the official v1.1.1) by the developer from the Gear Forum thread above: selectable block types in the chain, duplicate effects, independent footswitch bindings within the DSP and RAM limits, and new effects (OC2 octaver, two-band compressor, Bass Synth, a MIDI-playable MiniMoog, stereo balance), edited with a matching modified Android Valeton Suite APK or a Web Suite. The author reports user hardware testing on the GP-150 only. The site publishes no source code, and the downloads are modified builds of Valeton's own firmware and app (older releases include patchers that modify your own copies instead), so third-party rights apply; Matrix presets are not meant for stock firmware, and backing up presets first is advised.
- [OpenGP150](https://github.com/GalangKangin/OpenGP150) — Alpha open-source firmware (the releases carry the firmware `.bin` and Windows, macOS and Android suite builds; GPL-3.0-only per the README) that the README calls clean-room and bare-metal for the GP-150: a 12-block DSP engine, NAM A2-Lite captures and cabinet IRs, a desktop and Android suite, and a firmware packer, verifier and flasher with SDP recovery tools. **Brick risk:** the README tells you to read its hardware-safety guide and run `--verify-fw` before flashing, and it reports performance measured on a physical GP-150. The changelog describes a staged OTA update that validates the image on the device before touching flash, with a host-side `--verify-fw` check and a 25 % battery guard. A new repository (December 2026).
- [VFX firmware](https://github.com/ricardojlrufino/vfx-firmware) — Alpha modified firmware for the GP-150 and GP-180 (built on the official V1.1.1) that loads effects in the [VFX format](https://github.com/ricardojlrufino/vfx-guitar-plugin-spec) without reflashing; `.bin` files per model in the [releases](https://github.com/ricardojlrufino/vfx-firmware/releases), flashed with Valeton Suite, and the release notes of the latest alpha add room for 100 NAM slots. The repository publishes no source code, and third-party rights apply to modified Valeton firmware. The README warns that the pedal can be left unusable and the warranty voided.
- [VFX GP-150 firmware](https://github.com/ricardojlrufino/vfx-gp150-firmware) — MIT alternative firmware for the GP-150 built on [waveOD](https://github.com/zxmarcos/waveod): its own interface, the factory effects in a free 12-block chain, IRs and NAM A2-Lite captures, USB audio with an effects loop, MIDI and installable VFX effects. Not everything is verified on the pedal (looper and expression pedal untested), there is no release (build from source, using factory files), and flashing is at your own risk. The same code also lives in the author's [waveod-platform](https://github.com/ricardojlrufino/waveod-platform) repository. **AI-assisted** (commit history includes Claude co-authored commits).
- [waveOD Studio web](https://ricardojlrufino.github.io/waveod-studio-web/) — Browser editor (Chrome, Edge or Opera, USB) for a GP-150 running the VFX GP-150 firmware: chain, presets, IRs and NAM captures, with a demo mode that needs no pedal. Its README (December 2026) says the firmware published so far does not answer it yet; it does not work with Valeton's firmware. The repository holds only the built page, with no licence declared. [Repository](https://github.com/ricardojlrufino/waveod-studio-web).
- [Loop Studio for GP-150](https://github.com/ivanfedosiuk/OpenGP150NAMHost) — MIT Android app (APK in the [releases](https://github.com/ivanfedosiuk/OpenGP150NAMHost/releases); Android 9+, arm64, USB OTG) that runs `.nam` files on the phone as the pedal's USB FX Loop, with a local 20-slot amp bank controlled from the pedal. It needs a GP-150 running [OpenGP150](https://github.com/GalangKangin/OpenGP150), so that entry's brick risk applies, and the README does not say which hardware it was tested on. A new repository (December 2026).
- [ToneLoop](https://github.com/ivanfedosiuk/ToneLoop) — AGPL-3.0 Android app (beta APK in the [releases](https://github.com/ivanfedosiuk/ToneLoop/releases); Android 10+, arm64, USB OTG) that runs the TONE3000 Android plugin on the phone as the pedal's USB FX Loop, with nine bundled presets; presets saved in the plugin can be linked to the pedal's slots, so changing slot on the GP-150 recalls them. It needs a GP-150 running [OpenGP150](https://github.com/GalangKangin/OpenGP150), so that entry's brick risk applies, and the README does not say which hardware it was tested on. A new repository (December 2026).
- [Valeton GP-50, GP-150 and GP-180 — The Gear Forum](https://thegearforum.com/threads/valeton-gp-50-gp-150-and-gp-180.10093) — General discussion thread for the three models.
- [Gear Review: Valeton GP-150 and GP-180 (Bass Musician Magazine)](https://bassmusicianmagazine.com/2026/04/gear-review-valeton-gp-150-and-gp-180-reviews/amp) — April 2026 review of both models, with the built-in expression pedal as the standout feature.
- [Windows 11 firmware fix for Valeton / Hotone / Sonicake](https://cesardamien.github.io/hotone-family-firmware-fix/) — One-click fix for pedals not detected by Valeton Suite or firmware updates stuck at 0% on Windows 11 ([source](https://github.com/cesardamien/hotone-family-firmware-fix)).
- [Valeton Unlocker](https://github.com/flameshikari/valeton-unlocker) — MIT web app ([site](https://vu.hexed.pw); Chromium, USB or Bluetooth MIDI) that changes the menu language of supported pedals directly, replacing the earlier Valeton Suite English Patch (the same repository, renamed); the README lists only the GP-5 as tested, so check support before using it on a GP-150.
- [valeton-gp150-english](https://github.com/Swadesh1997/valeton-gp150-english) — MIT script that builds an English-menu firmware for Chinese-market GP-150 units from the English text already inside Valeton's V1.1.1 firmware. **Experimental and not yet confirmed on hardware** (the author asks for reports); modified firmware can brick the pedal and void the warranty, so follow `FLASHING.md` and use at your own risk; **AI-assisted** (commit history includes Claude co-authored commits).
- [Tonebank](https://github.com/fauxparse/tonebank) — Local web app that asks an AI client for GP-150 tones by song or album and lets you edit and save them, with a [read-only public library](https://fauxpar.se/tonebank/). No licence declared.
- [Valeton GP-150 Presets](https://github.com/ErickSalC/Valeton-GP150-Presets) — GPL-3.0 browser tool ([site](https://ericksalc.github.io/Valeton-GP150-Presets/); Spanish and English) that builds `.prst` files from chosen models and parameters, or from JSON an AI writes with the included prompt, with a DSP estimate; you import the file with Valeton Suite. It cannot open or edit existing `.prst` files, and the README says the file format comes from community reverse engineering. No release.
- [VFX Firmware Effects Extractor](https://ricardojlrufino.github.io/vfx-firmware-effects-extractor/) — GPL-3.0 browser tool that extracts the factory effects and cabinets from GP-150 and GP-180 firmware as `.vfx` files ([source](https://github.com/ricardojlrufino/vfx-firmware-effects-extractor)).
- [ToneFX VFX Effects SDK](https://github.com/ricardojlrufino/tonefx-vfx-effects-sdk) — MIT kit to write effects in C and build them for the GP-150, GP-180 and other pedals, with publishing on [ToneFX Hub](https://tonefx-hub.com/). Alpha; loading effects needs unofficial firmware, which can brick the pedal and voids the warranty.
- [GP200 Studio: GP-150 and GP-180 page](https://gp200studio.com/guide/gp-150-gp-180) — Browser patch editor (Chrome or Edge) from the GP-200 project: open and edit `.prst` files, read and back up the 200 patches; live edits and writing are experimental and can lose a patch. Its authors say it has not been tried on a real GP-150 or GP-180 ([source](https://github.com/kabir0st/gp200-studio)).
- [GP Tone Builder](https://apps.apple.com/app/id6760564651) — Closed-source iOS app that analyses the guitar or bass tone of a song with AI, builds a patch with the pedal's own effects and parameters and sends it to the pedal over Bluetooth; the listing names the GP-5, GP-50, GP-150 and GP-180. Free to try for three song analyses, then $29.99 a year.
- [PedalChat](https://github.com/francescorizzo-cyber/patchpilot) — Closed-source chat-based AI editor for Android, Windows, macOS and Linux whose release notes add GP-150 and GP-180 support as new and beta. The pedals its README says were tested on real hardware are Zoom models; after a 7-day trial the full version costs €4.99. **AI-assisted** (Claude co-authored commits). [Site](https://francescorizzo-cyber.github.io/patchpilot/).

## NAM and TONE3000

- [Use TONE3000 NAM Captures on Valeton GP Pedals](https://www.tone3000.com/blog/tone3000-valeton-nam-guide) — TONE3000 guide to converting and loading NAM captures on Valeton GP pedals via SnapTone and the companion software.
- [Valeton GP-150 and GP-180 put NAM support under $200 (Fader & Knob)](https://faderandknob.com/news/valeton-gp-150-gp-180-nam-support) — News coverage of the GP-150/GP-180 launch and their NAM support.

## Preset Packs

- [ToneGarage GP-150 presets](https://tonegarage.co.uk/valeton-gp150-180/) — Commercial preset collection for GP-150 and related Valeton processors.
- [Juca Nery free singing lead tone](https://jucaneryguitar.com/2026/07/27/free-singing-lead-tone-valeton-gp-150/) — Free GP-150 lead preset with a tutorial explaining the amp, delay, ambience, and sustain settings.
- [Guitar Tones Valeton patches and IRs](https://sites.google.com/view/guitartones) — Community/commercial library of Valeton patches, IRs, NAM files, and custom resources; verify GP-150 compatibility for each pack.
- [Andertons Valeton downloads](https://www.andertons.co.uk/andertons-valeton-downloads) — Free SnapTone downloads and patches created by Andertons performers; compatibility varies by Valeton model.
- [The Complete Valeton Guide — Tons of Tones](https://tonsoftones.com/valeton-guide/) — Guide to exporting, importing and backing up presets with the Valeton Editor and `.prst` files, and how SnapTone works; written around the GP-200 and covering the GP range.

## Reverse Engineering

- [gp150-htfw](https://github.com/weertyixa/gp150-htfw) — MIT toolkit on the Valeton HTFW firmware container, reverse-engineered from GP-150 images: findings, tools to unpack, compare and repack images, a GP-150 Studio firmware editor and an emulator that runs a firmware image you supply (Windows quick start; no vendor firmware included). The findings report one rebuilt image with replaced graphics accepted by Valeton's updater and working on a GP-150; that does not cover other patches, and **flashing modified firmware can brick the pedal**. **AI-assisted** (commit history includes Claude co-authored commits).
- [Valeton-GP180-Rev-Eng](https://github.com/majabojarska/Valeton-GP180-Rev-Eng) — GPL-3.0 notes, resources, and artifacts on reverse engineering the GP-180, which shares the platform family; useful background for the SysEx protocol.

## Community and Reviews

- altstrument: [GP-150](https://altstrument.org/devices/valeton-gp-150) — Directory pages of third-party firmware and tools.
- [Premier Guitar: Valeton GP-150 & GP-180 announcement](https://www.premierguitar.com/news/valeton-gp-150-gp-180) — News on the release of the two multi-effects processors.
- [Premier Guitar: GP-150 & GP-180 demo](https://www.premierguitar.com/videos/pg-plays/valeton-gp-150-gp-180) — Video by Tom Butwin on what the two units share and where they differ.
- [Andertons: GP-150 vs. GP-180](https://blog.andertons.co.uk/learn/valeton-gp-150-vs-gp-180) — Where the two fit in Valeton's lineup and which suits you better.

## Mirrors

- [Valeton software mirror](https://valeton.web.id/software/) — Unofficial mirror of Valeton software downloads; use the official Valeton site whenever possible.
- [Valeton firmware mirror](https://valeton.web.id/firmware-valeton/) — Unofficial firmware index. Check model and version carefully before installing anything.

## Notes

- Always back up presets before updating firmware or importing third-party files.
- Verify exact model and firmware compatibility before using a preset or software package.
- Unofficial mirrors and community resources should be checked against the manufacturer’s documentation.

## Contributing

Pull requests are welcome. Include the tested device, firmware version, operating system, and a short description of the resource.
