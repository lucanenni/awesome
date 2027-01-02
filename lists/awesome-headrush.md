# Awesome HeadRush

> A curated list of official and community resources for HeadRush Prime, Core, and Flex Prime.

## Contents

- [Official](#official)
- [Unofficial Editors](#unofficial-editors)
- [Preset Generators and AI](#preset-generators-and-ai)
- [Preset Packs and IRs](#preset-packs-and-irs)
- [NAM and TONE3000](#nam-and-tone3000)
- [Community and Documentation](#community-and-documentation)
- [Reverse Engineering and MIDI](#reverse-engineering-and-midi)

## Official

- [HeadRush Downloads](https://www.headrushfx.com/downloads.html) — Firmware, macOS/Windows updaters, manuals, and official guides for HeadRush products.
- [HeadRush Prime](https://www.headrushfx.com/products/prime/index.html) — Official page for the flagship processor, with features, specifications, and documentation.
- [HeadRush Core](https://www.headrushfx.com/products/core/index.html) — Official Core product page covering amp modeling, cloning, effects, vocal processing, and NAM.
- [HeadRush Flex Prime](https://www.headrushfx.com/products/flex-prime/index.html) — Compact model with touchscreen, stereo loop, expression control, and Wi-Fi remote control.
- [Compare Boards](https://www.headrushfx.com/compare-boards.html) — Comparison table covering the features of the different HeadRush processors.
- [HeadRush Prime FAQ](https://support.headrushfx.com/en/support/solutions/articles/69000834532-headrush-prime-frequently-asked-questions) — Official answers about Prime features, connections, updates, routing, and operation.
- [HeadRush Core FAQ](https://support.headrushfx.com/en/support/solutions/articles/69000844379-headrush-core-frequently-asked-questions) — Official FAQ covering inputs, outputs, features, and differences between Core and Prime.
- [HeadRush Flex Prime FAQ](https://support.headrushfx.com/en/support/solutions/articles/69000862402-headrush-flex-prime-frequently-asked-questions) — Information about connections, MIDI, expression control, Remote Editor, and differences from Core and Prime.
- [Prime/Core backups](https://support.headrushfx.com/en/support/solutions/articles/69000835659-headrush-prime-and-core-new-ways-to-back-up-your-headrush) — Official guide to backing up rigs, setlists, and clones without relying exclusively on a computer.
- [Prime/Core preset rigs FAQ](https://support.headrushfx.com/en/support/solutions/articles/69000848879-headrush-prime-and-core-where-are-all-the-preset-rigs-) — Explains where to find factory rigs and how to manage the presets included with the devices.
- [HeadRush Cloud](https://www.headrushfx.com/cloud/index.html) — Access to community-shared rigs, captures, clones, IRs, and tones, with TONE3000 and NAM integration.
- [ReValver 5 / Remote Editor FAQ](https://support.headrushfx.com/en/support/solutions/articles/69000844140-revalver-is-revalver-5-a-software-editor-for-headrush-hardware-) — Clarifies the role of ReValver 5 and Remote Editor in relation to editing HeadRush devices.

## Unofficial Editors

- **RushLink** — Unofficial desktop companion for Prime, Core, and Flex Prime, with rig management, TonePilot, StageHand, and change history.
  - [Site](https://rush-link.github.io/) — Project page for the RushLink desktop companion.
  - [Code](https://github.com/Rush-Link/rush-link.github.io) — Source repository, documentation, and development materials, including [Releases](https://github.com/rush-link/rush-link.github.io/releases) with downloads for desktop versions and experimental builds.
- [headrushfx-editor](https://github.com/bloodysummers/headrushfx-editor) — Open-source editor for viewing and editing HeadRush rigs and setlists; also useful for studying the file format.
- [headrushfx-editor README](https://github.com/bloodysummers/headrushfx-editor/blob/main/README.md) — Initial documentation, limitations, usage instructions, and project status for headrushfx-editor.
- [headrushfx-editor Releases](https://github.com/bloodysummers/headrushfx-editor/releases) — Compiled versions and downloadable packages for the open-source editor.
- [headrushfx-editor Issues](https://github.com/bloodysummers/headrushfx-editor/issues) — Bug reports, feature requests, and technical discussions about the editor.
- [HeadRush editor discussion](https://www.reddit.com/r/HeadRush/comments/1393xu3/wip_rig_and_setlist_editor_app_open_source/) — Reddit thread about developing an editor for rigs and setlists, with examples of available features.
- [HackRush](https://www.bitropix.eu/hackrush/) — Unofficial add-on software for Prime and Core: ten browser-based apps (gig recorder/re-amp, sampler, backing tracks, MIDI foot controller, screen mirror, spectrum analyser, pitch-to-MIDI, synth) installed beside the stock firmware, reversible from the pedal's own menu.
- [HRBlockRenamer](https://github.com/ilparola/HRBlockRenamer) — Bash (Linux/macOS) and PowerShell (Windows) scripts that rename cryptic HeadRush amp and cabinet `.block` files to readable real-world equipment names using predefined mappings.
- [Headrush-Flex-Prime-Midi-Captain-STD](https://github.com/Duboox/Headrush-Flex-Prime-Midi-Captain-STD) — Configuration for using a MIDI Captain footswitch controller with the Flex Prime. Unverified: the repository has no README or description.
- **MX5 Bridge + MX-Edit** — Unofficial add-on to the stock MX5 firmware 2.7 that exposes the device's parameter tree, rig database, and files over USB-MIDI SysEx, plus a Windows desktop editor that edits live (every change is heard right away and device changes show up in the editor), with NAM-mod support. For the older MX5 only; installing modified firmware is at your own risk.
  - [Code](https://github.com/TicT4x/MX-Edit) — MX-Edit and the bridge.
- [MX5-flex](https://github.com/japes98/mx5-flex) — GPL-3.0 tool that installs Flex Prime firmware on a HeadRush MX5 (same Rockchip RK3288 platform), with NAM support. You download HeadRush's two official updaters and it builds the image on your computer, keeping the MX5's own bootloader and able to restore the original 2.7 firmware. No Wi-Fi, Bluetooth or cloud features; USB audio and factory reset untested. Unofficial and at your own risk: the README says it has been installed on exactly one MX5 and that it can brick the unit and void the warranty.
  - [Testing repo](https://github.com/TicT4x/MX-Edit-Testing) — Testing the bridge on Pedalboard and Gigboard.
- [PedalCues](https://thankost.github.io/pedal-cues/) — VST3/AU/LV2/standalone plugin ([source](https://github.com/thankost/pedal-cues)) with drag-and-drop named MIDI cues for many modelers, including HeadRush, to program pedal scene and preset changes from a DAW.
- [Headrush Dark](https://github.com/lordbagel42/headrush-dark) — Unofficial dark theme and small usability improvements for the HeadRush web interface, installed as a Violentmonkey userscript.
- [Headrush Remote Buttons](https://thomasborgogno.github.io/headrush-remote-buttons/) — Browser touch remote ([source](https://github.com/thomasborgogno/headrush-remote-buttons)) for HeadRush units that switches scenes (with A/B states) and latch or momentary footswitch effects across both banks from a phone or tablet; nothing to install. Tested only on the Core (it uses the device's undocumented local web-editor API with Headrush Remote set to On); Flex Prime and Pedalboard are untested.
- [mx5-midi-controller](https://github.com/jonblower/mx5-midi-controller) — BSD-3-Clause Arduino MIDI footswitch for the MX5's looper, with a schematic; adaptable to other MX5 functions.
- [Harley Benton MP-100 for Gigboard via Arduino](https://github.com/d-led/hb_mp-100-for-headrush-gb-via-arduino) — MPL-2.0 Arduino Uno and MIDI-shield sketch (2020) that lets a Harley Benton MP-100 MIDI footswitch control a Gigboard.
- **Mantle-Lab Workbench** — Rig editor for HeadRush Prime, Core and Flex Prime over Wi-Fi (firmware 5.x): drag pedals and whole chains between rigs, combine a guitar path and a mic path into one rig, and edit footswitches, scenes and expression pedals. Windows 10/11 only for now (Mac and Linux planned); the installer is not code-signed yet, and it is pay-what-you-want.
  - [Site](https://neilmantle.info/mantle_lab/workbench/) — Instructions and help.
  - [Code](https://github.com/Mantle-Lab/workbench) — Releases with the Windows installer.
- [RUSHplify](https://github.com/Roccccky/rushplify) — MIT desktop editor (early beta) for the Flex Prime, Prime and Core on macOS, Windows and Linux: rigs, scenes, footswitches and setlists in a calmer layout than the Remote Editor, a block browser with the real gear each model is based on, and TONE3000 NAM previewing next to the chain. Tested by the author only on a Flex Prime with firmware 5.2.0; the builds are unsigned, so make a backup on the pedal first.
- [HeadRush Browser](https://github.com/rockrep/headrush-browser) — Open-source visual browser for Pedalboard rigs and blocks (2023, no licence declared); not affiliated with inMusic or Avid.
- [headrush-mx5](https://github.com/enshtein/headrush-mx5) — Terminal app (for Windows, macOS and Linux) that browses preset-pack folders and `.zip`/`.rar` archives, analyses `.rig` presets and `.wav` IRs, transfers them to an MX5 (creating or extending a `.setlist`), backs up the device and can undo the session's transfers. No licence declared.
- [headrush-cleaner](https://github.com/dfeltrin/headrush-cleaner) — Experimental Node.js utility that finds IRs, amp clones and NAM models not referenced by any rig or saved preset. Deleting unused resources asks for confirmation per category but is permanent with no automatic backup, and compatibility across devices and firmware versions is not guaranteed.
- [HeadRush Cleaner](https://github.com/dfeltrin/HeadrushCleaner) — Experimental Node.js utility that finds IRs, amp clones, and NAM models not referenced by any rig or saved block; deleting unused resources needs per-category confirmation and is permanent with no automatic backup, so back up first.
- [headrush](https://github.com/fhu144098/headrush) — Python client and CLI for the Flex Prime's Remote Editor web API, reverse-engineered from the web UI's JavaScript (pairing by PIN, rig tree, get/set of properties, live change notifications, a scan of every rig into a catalogue). Its `scan` command switches through every rig on the pedal and restores the original at the end. No licence, no release; AI-assisted (`CLAUDE.md`).
- [HeadRush Prime Controller](https://github.com/kokizzu/headrushprimectrl) — Offline-first Android landscape app for using a tablet as a MIDI controller for the Prime (USB MIDI or a class-compliant DIN interface): setlists, songs with ordered roots, pitch targets and effect slots, with a demo mode and a shortcut to the official Remote Editor. No licence, no release: build the APK yourself.
- [Dial My Tone HeadRush editor](https://www.dialmytone.com/editors/headrush) — Unofficial hosted editor for Prime, Core and Flex Prime over Wi-Fi: chain, scenes, footswitches and pedals, by hand or with an AI assistant whose changes you review first. Needs an account and, on a computer, the HeadRush Link browser extension (Chrome or Edge) or the Android app; Remote must be on with PIN authentication off.
- [HeadRush Control](https://github.com/supplanter64/headrush-control) — MIT unofficial editor for the Flex Prime, Core and Prime over Wi-Fi (Remote Web Control on): signal chain, block parameters, footswitch and scene assignments, rigs, setlists and copying between units, with a performance page for a tablet; desktop apps for macOS, Windows and Linux (unsigned) or a Node.js 22+ bridge and CLI. The bridge listens on the whole local network by default (port 8787; `BIND=127.0.0.1` restricts it).

## Preset Generators and AI

- [Headrush Help](https://headrush-help.vercel.app/) — Community guide and database of HeadRush amplifiers, cabinets, microphones, IRs, and effects.
- [Headrush Help AI Rig Builder](https://headrush-help.vercel.app/rig-builder) — Experimental AI generator that creates `.rig` files from an artist, song, or tone description.
- [Headrush Companion Rig Generator](https://headrush.zybler.se/rig.html) — AI generator that suggests a signal chain, models, and settings based on the requested sound.
- [HeadRush Rig Builder](https://rigbuilder.schmalz.rocks/) — Community project for describing a tone, generating a rig, and, when supported, sending it to the device. Installers and release notes are published in the [rigbuilder-releases](https://github.com/bschmalz81401/rigbuilder-releases) repository.
- [guitar-modeler-mcp](https://github.com/d-led/guitar-modeler-mcp) — MCP server for designing patches with AI, searching models, and generating rigs; documented support is primarily for Gigboard. The first release (December 2026) has binaries for macOS, Linux and Windows.
- [headrush-mcp](https://github.com/Haervwe/headrush-mcp) — MIT local MCP server for the Flex Prime that lets an AI assistant inspect the pedal and build rigs, parallel amps, scenes and footswitches through the pedal's built-in Remote Editor over Wi-Fi (stdio, no cloud service). Unofficial: the API is undocumented and was worked out from the editor's own traffic; tested only on a Flex Prime with firmware `5.2.0.2a405ee`, so updates may break it.
- [HeadRush MX5 Rig Generator](https://github.com/Traz13/HeadrushMx5RigGenerator) — Python tool (no licence declared) that turns a plain-English prompt into a loadable MX5 `.rig` file in two OpenAI LLM passes (plan the chain, then fill in parameters), assembled from templates harvested from real rigs and per-block dumps captured from the device, with a desktop GUI. It needs your own OpenAI API key.
- [HeadRush AI rig builder discussion](https://www.facebook.com/groups/1006556079722543/permalink/2911068939271238/) — Community discussion about an AI builder that turns a tone description into a HeadRush rig.
- **HeadRush Core Toolkit** — Open Claude Skill and general reference for controlling a HeadRush Core/Prime unit over its local REST API, with a database mapping all 375 official models to the real amp/cab/pedal/mic they're inspired by.
  - [Site](https://headrush-core-toolkit.vercel.app/) — Live model reference and gallery of rigs built with the skill.
  - [Code](https://github.com/venyavekk-dev/headrush-core-toolkit) — Source repository with the Claude Skill, model reference data, example rigs, and site code.
- [rigsmith](https://github.com/Gavinboley/rigsmith) — Tone-matching tool for HeadRush Core and Prime over Wi-Fi (browser UI, CLI and MCP server): analyzes songs and stems, researches the original rig, then auditions amps, cabs and NAM captures through an audio-interface loop to minimize error-to-signal ratio and writes multi-scene rigs, with blind A/B trials. No firmware changes; writes require a backup snapshot first and a read-only mode exists. Source-available under PolyForm Noncommercial 1.0.0, not an open-source licence.
- [headrush-cli](https://github.com/kungbi/headrush-cli) — Unofficial local-first, schema-aware command-line tool for inspecting a rig, planning a tone, and applying changes, designed for players, automation, and AI agents.
- [ToneCommand (monzta1)](https://github.com/monzta1/ToneCommand) — Apache-2.0 multi-device natural-language tone control (unrelated to LIVTRA's ToneCommand app): describe a tone, review the exact changes and apply them. Its HeadRush support, contributed by the author of HeadRush Rig Builder, reads and edits rigs and parameters over the network; the project calls it unfinished and records a defect where the device acknowledges a rig load before the chain is actually replaced.
  - [Site](https://tonecommand.com) — Project site.
- [headrush-flex-prime-mcp](https://github.com/Fabricio011001/headrush-flex-prime-mcp) — MIT local MCP server that lets an AI assistant inspect a Flex Prime and build rigs (chains, scenes, footswitches, expression, NAM captures from TONE3000) over your network; writes are off by default. Tested only on a Flex Prime; unofficial API that updates may break. **AI-assisted** (commit history includes Claude co-authored commits).

## Preset Packs and IRs

- [Fremen HeadRush presets](https://fremenpresets.com/modellers/headrush-prime/) — Commercial presets, amp clones, and rigs for Prime, Core, and Flex Prime.
- [Fremen OD Stomps collection](https://fremenpresets.com/downloads/headrush-prime-core-flex-prime-od-stomps-big-collection/) — Collection dedicated to overdrive and distortion, intended for firmware 4.0 and later.
- [Vincenzo Fiore presets](https://www.vincenzofiore.net/en_us/headrush-presets/) — Live-ready presets inspired by specific artists, genres, and amplifiers.
- [Tonelab HeadRush collection](https://www.tonelabstore.com/en/collections/headrush-prime) — Presets and IRs for Prime and Core, with packs focused on blues, rock, and professional use.
- [Roby Rocks Prime presets](https://www.robyrocks.it/patchpreset/headrushprime/headrushprime.html) — Prime presets accompanied by audio/video examples and practical demonstrations.
- [Roby Rocks legacy presets](https://www.robyrocks.it/patchpreset/headrush/headrush.html) — Presets for Pedalboard and Gigboard; useful for comparison and research, but compatibility with Prime models must be checked.
- [Komposition101 HeadRush store](https://www.komposition101.com/headrush) — Amp clones and rig packs for Prime, Core, and Flex Prime, organized by genre and style.
- [Komposition101 free sample pack](https://www.komposition101.com/free-headrush-sample-pack/p/free-sample-pack-headrush) — Free pack for trying selected tones before purchasing larger collections.
- [Komposition101 Everything Bundle](https://www.komposition101.com/headrush/p/headrush-everything-bundle-headrush-prime) — Large commercial bundle of presets and rigs for Prime, Core, and Flex.
- [Tone Factor HeadRush presets](https://www.tonefactor.co/headrush) — Commercial catalog of HeadRush presets organized by style and tone type.
- [Johny Mafra presets](https://johnymafra.com.br/produto/presets-headrush-prime) — Commercial preset pack for Prime, accompanied by video examples.
- [Reddit preset pack](https://www.reddit.com/r/HeadRush/comments/1mtudte/my_preset_pack_rock_blues_metal_punk_more/) — Community collection featuring rock, blues, metal, punk, and other genres.
- [Reddit Bass History pack](https://www.reddit.com/r/HeadRush/comments/1myv1k/new_preset_pack_the_history_of_bass_100_tones/) — Collection of 100 bass-oriented presets for Flex Prime.
- [HeadRush subreddit](https://www.reddit.com/r/HeadRush/) — Reddit community for presets, firmware, MIDI, troubleshooting, and everyday-use discussions.
- [HeadRush Songs](https://github.com/sud0n1m/headrush-songs) — Repository with starting points for recreating song and artist tones on Flex Prime.
- [Headrush-MX5](https://github.com/leandro-cotti/Headrush-MX5) — Personal collection of rigs and sounds for HeadRush MX5, shared as a repository.

## NAM and TONE3000

- [Neural Amp Modeler on HeadRush](https://www.neuralampmodeler.com/post/headrush-runs-nam) — Announcement and explanation of native NAM support introduced on HeadRush devices.
- [TONE3000 HeadRush integration](https://www.tone3000.com/blog/headrush-nam-tone3000) — Describes direct TONE3000 integration with Prime, Core, and Flex Prime.
- [HeadRush 5.1 coverage](https://www.gearnews.com/headrush-5-1-neural-amp-modeler-and-tone3000-added-to-prime/) — Coverage of firmware 5.1, including NAM and direct access to TONE3000 tones from the device.
- [Mixdown Magazine: new HeadRush firmware](https://mixdownmag.com.au/news/new-firmware-update-from-headrush/) — Coverage of the 5.2 update, reported to add two NAM blocks per rig, stereo and switch doubling for NAM captures, TONE3000 browsing fixes, and DSP improvements (the site blocks automated checks, so this summary comes from search results).
- [Guitar.com: HeadRush firmware update and NAM/TONE3000](https://guitar.com/news/gear-news/headrush-firmware-update-nam-tone3000/) — News coverage of native NAM support and open-source tone captures from TONE3000.
- [HeadRush 5.1 update (The Noise Room)](https://www.noiseroom.com/2026/08/04/headrush-nam-tone3000-firmware/) — News on firmware 5.1 (August 2026) with NAM A2 captures from TONE3000.
- [inMusic press release: native NAM and direct TONE3000](https://www.inmusicbrands.com/press/tone-3000/) — Official announcement of the firmware update for Prime, Core and Flex Prime, stressing no computer or file conversion needed.
- [Sonicstate: HeadRush Guitar FX Get Native NAM And TONE3000 Support](https://sonicstate.com/news/2026/08/04/headrush-guitar-fx-get-native-nam-and-tone3000-support/) — News coverage for Prime, Core and Flex Prime.
- [Sound On Sound: HeadRush update for Prime, Core and Flex Core](https://www.soundonsound.com/news/headrush-update-prime-core-flex-core-firmware) — News item on native NAM capture support and direct TONE3000 integration.
- [Premier Guitar: native NAM support and direct TONE3000 integration](https://www.premierguitar.com/news/headrush-direct-tone3000-integration) — News coverage of the same update.
- [MMR: HeadRush pedals gain community tone access](https://mmrmagazine.com/headrush-pedals-gain-community-tone-access-via-firmware-update/) — News coverage of the NAM and TONE3000 firmware update.
- [HeadRush 5.1 announcement (Music Instrument News)](https://www.musicinstrumentnews.co.uk/2026/08/17/headrush-announce-significant-firmware-update/) — Trade-press coverage of the 5.1 firmware update.
- [Prime 5.1.0 update instructions (PDF)](https://cdn.inmusicbrands.com/Software/SGEE/51/READ%20ME%20-%20HeadRush%20Prime%20Firmware%20Update%20Instructions%20v5.1.0.pdf) — Official firmware 5.1.0 update instructions for Prime.
- [Flex Prime 5.1.0 update instructions (PDF)](https://cdn.inmusicbrands.com/Software/SGEE/51/READ%20ME%20-%20HeadRush%20Flex%20Prime%20Firmware%20Update%20Instructions%20v5.1.0.pdf) — Official firmware 5.1.0 update instructions for Flex Prime.
- [Prime 5.2.0 update instructions (PDF)](https://cdn.inmusicbrands.com/Software/SGEE/52/READ%20ME%20-%20HeadRush%20Prime%20Firmware%20Update%20Instructions%20v5.2.0.pdf) — Official firmware 5.2.0 (October 2026) backup and update instructions for Prime; Core and Flex Prime updaters are on the [downloads page](https://www.headrushfx.com/downloads.html).
- [Firmware update guide (SweetCare)](https://www.sweetwater.com/sweetcare/articles/headrush-firmware-update-instructions/) — Step-by-step firmware update walkthrough for Prime, Core, and Flex Prime.
- [Firmware 5.0 coverage (Sound On Sound)](https://www.soundonsound.com/news/headrush-introduce-major-50-firmware-update) — Overview of the 5.0 firmware update.
- [Premier Guitar: What's New in HeadRush 5.0](https://www.premierguitar.com/videos/headrush-50) — Video walkthrough of firmware 5.0 for the Prime, Core and Flex, including the performable drum machine.
- [Firmware 5.0 coverage](https://musicplayers.com/2025/12/headrush-releases-significant-5-0-firmware-update-for-prime-core-and-flex-prime/) — Overview of firmware 5.0 features, including a drum machine, TIDAL, and new models.
- [headrush-nam-studio](https://github.com/tiagojsoares/headrush-nam-studio) — Open-source desktop suite and sound librarian for the HeadRush NAM mod (MX5, Prime, Core, Gigboard, Pedalboard): visual slot manager, integrated TONE3000 catalog search, one-click model install, and IR/backup management.
- [mods-for-legacy-headrush](https://github.com/lolgab/mods-for-legacy-headrush) — GPL-3.0 reverse-engineered firmware mod (formerly `headrush-nam-mod`) adding Neural Amp Modeler inference to the older HeadRush Pedalboard, MX5 and Gigboard; not for Prime, Core or Flex Prime, which have native NAM support. The releases include a GUI installer for Windows, macOS and Linux (adding per-pedal NAM quality AUTO/LITE/FULL and optional Reverb pedals; NAM and Reverb pedals on the MX5 and Gigboard are marked experimental) that downloads the official HeadRush updater and patches your own copy (the repo contains no HeadRush firmware). On the Pedalboard it adds NAM and NAM TWO pedals; MX5 and Gigboard use the Anxiety OD design. Unofficial and firmware-flashing: it can brick the device and may void the warranty, so use at your own risk.
- [mx5-update](https://github.com/paulbovbel/mx5-update) — Linux (Nix) tool that flashes the official MX5 v2.7 firmware over Fastboot without Windows or Wine, optionally patched with MX-Edit's bridge and mods-for-legacy-headrush's NAM. The author states the flashing sequence and mod combinations have **not been hardware-tested** (only read-only Fastboot checks passed), commands write without confirmation and an interrupted update can leave the pedal unbootable. No licence, no release.
- [MX5 VENENO](https://github.com/pagueobaixista-afk/headrush-mx5-veneno) — GPL-3.0 mod of the 2.7 firmware of the MX5 and Gigboard (formerly HeadRush MX5 NAM A2 Full/Lite) by @JOHNSTARCZ: up to 4 NAMs per rig (2 NAM A2 PRO plus 2 NAM LITE), 24 mod pedals for bass and guitar with their own screens, whole IRs up to 12 s, a tuner that reads low A, gapless model changes and MX-Edit. A Windows installer downloads HeadRush's official updater and builds the firmware locally; the README warns that heavy pedals can make the sound choppy with all 4 NAMs on, and that the Gigboard has no footswitch recovery mode, so an update must never be interrupted (its screens are English only). English, Portuguese and Spanish docs. **AI-assisted** (commit history includes Claude co-authored commits); flashing modified firmware is at your own risk.
- [GIGBOARD_NAM_AMP_PNG](https://github.com/iosumurillo/gigboard_nam_amp_png) — GPL-3.0 Spanish-language firmware mod ("NAM A2 extended") for the HeadRush Gigboard, with stated compatibility for MX5 and Pedalboard: dual NAM plus amp and tone stack, with a Windows firmware updater and a NAM block manager (`.nam` profiles, USB ordering, `.block` generator) shipped as `.exe` files. Unofficial, firmware-flashing and binary-only downloads: use at your own risk, and for older models only, since the Prime, Core and Flex Prime run NAM natively.
  - [Source](https://github.com/iosumurillo/Gigboard_NAM_Source) — GPL-3.0 source repository of the same mod (engine, DSP hooks, toolchain), with build and recovery docs (`BUILDING.md`, `RECOVERY.md`) and prebuilt `.exe` files; no release is published, and its description calls itself "private source code".
- [X5 Control](https://github.com/traves-theberge/headrush-x5) — Unofficial native Windows controller and local API for the HeadRush VX5 and MX5: live VX5 settings over USB (tested on firmware 1.3.1), MIDI performance commands and custom patch snapshots on the PC; MX5 live control through the MX5 Bridge is implemented but unverified on hardware. No licence declared.
- [Headrush-Forge-Patcher](https://github.com/SiulGalvan/Headrush-Forge-Patcher) — GPL-3.0 Spanish-language mod (formerly the MX5 Compatibility Layer, earlier published as forge-patch / Forge-Patch-Source) for the MX5 and Pedalboard on firmware 2.7: dual Neural Amp Modeler blocks in the audio engine, an MX5-BRIDGE-lite MIDI bridge for MX-Edit, extended NAM threading and loading, and on-screen pedal artwork. The release has a ready-made firmware updater and a Windows patch builder for `update.img`; installing flashes unofficial firmware, so back up first, and loading too many NAM modules can force a factory reset to escape a boot-crash loop.

## Community and Documentation

- altstrument: [MX5](https://altstrument.org/devices/headrush-mx5), [Gigboard](https://altstrument.org/devices/headrush-gigboard), [Pedalboard](https://altstrument.org/devices/headrush-pedalboard), [Core](https://altstrument.org/devices/headrush-core), [Prime](https://altstrument.org/devices/headrush-prime), [Flex Prime](https://altstrument.org/devices/headrush-flex-prime) — Directory pages of third-party firmware and tools.
- [Unofficial HeadRush Guide](https://headrushforum.com/uploads/short-url/wRN5oo1DDF5P5Z7Ss9TKsxfH3Za.pdf) — Community guide with advice on routing, connections, amplifiers, and live setups.
- [GIGBOARDHINTS](https://boguz.github.io/gigboardhints/) — Fan-made page ([source](https://github.com/boguz/gigboardhints), 2023) about the real gear behind the "gear" inside the HeadRush units; the author says it is unaffiliated and still incomplete.
- [HeadRush ManualsLib](https://www.manualslib.com/brand/headrush/) — Archive of HeadRush manuals and guides, useful for older models.
- [Prime manual](https://www.manualslib.com/manual/3022244/Headrush-Prime.html) — Online Prime manual covering operation, routing, rigs, setlists, and firmware updates.
- [Flex Prime manuals](https://www.manualslib.com/products/Headrush-Flex-Prime-14368386.html) — Collection of Flex Prime manuals and guides.
- [Prime tone guide](https://www.komposition101.com/blog/the-headrush-prime-tone-guide-7-sounds-every-player-needs) — Practical guide to building initial tones and adjusting the Prime signal chain.
- [Remote Editor quickstart](https://www.sweetwater.com/sweetcare/articles/headrush-remote-editor-quickstart-guide/) — Introductory tutorial for the official web editor accessed over Wi-Fi.
- [Remote Editor overview video](https://www.youtube.com/watch?v=G36rxHn5Ko) — Demonstration video covering the main Remote Editor features.
- [Remote Editor tutorial](https://www.youtube.com/watch?v=jPAVj2QzqCs) — Video tutorial on editing rigs and parameters from a browser.
- [Firmware 4.0 video](https://www.youtube.com/watch?v=Xl_wnI6u1FQ) — Presentation of firmware 4.0 features for Prime, Core, and Flex Prime.
- [HeadRush Prime/Core live preset video](https://www.youtube.com/watch?v=CkHBCA6nYek) — Practical example of creating and configuring a preset for live use.

## Reverse Engineering and MIDI

- [MPC-LiveXplore HeadRush discussion](https://github.com/TheKikGen/MPC-LiveXplore/issues/61) — Technical discussion about files, MIDI assignments, and customizing HeadRush devices.
- [pencilresearch/midi: HeadRush](https://github.com/pencilresearch/midi/tree/main/HeadRush) — Community-maintained MIDI CC/PC definition files for HeadRush units, including Prime (`Prime.csv`, added October 2026), MX5, Gigboard, and Pedalboard.
- [HeadRush Flex Prime FAQ / MIDI](https://support.headrushfx.com/en/support/solutions/articles/69000862403-headrush-flex-prime-frequently-asked-questions) — Detailed Flex Prime port specifications, including the mini-jack MIDI connection.
- [linux-kernel-rk3288](https://github.com/tertiumndatur/linux-kernel-rk3288) — Linux kernel fork "for RK3288 inmusic devices (Legacy Headrush)": a GitHub workflow builds an ARM real-time kernel and publishes `zImage`, `modules.tar.gz`, `kernel.config`, `build-info.txt` and `SHA256SUMS` as a release (tag `kernel-6.18.44-rt6-…`). The README is the stock Linux README, so it gives no install steps for a HeadRush, and the licence is the kernel's own `COPYING`. **Brick risk:** the README does not say it has been tried on a unit.
- [QEngine](https://github.com/Peyton-C/QEngine) — MIT scripts that run inMusic firmware (Engine DJ, Akai MPC and HeadRush) unmodified in QEMU: the README's support matrix lists Prime, Flex Prime and Core firmware 4.1.1–5.2.0 and Pedalboard, Gigboard and MX5 2.7. For exploring the software without the hardware; you supply the firmware image.
- [Algunos Indios HeadRush Manager](https://github.com/educanovas93/algunos-indios-headrush) — Read-only PowerShell inspector (Spanish) for the large Prime with Remote on: shows the current rig's blocks and footswitches through the local web API, checked on firmware 5.2 according to the README. No licence or release.
- [Renexus](https://github.com/SiulGalvan/ReNexus) — GPL-3.0 tool that builds a custom update package for legacy HeadRush units from the Flex Prime 5.2.0 system and the MX5 2.7 container; no proprietary firmware is distributed. Modified firmware can render the unit unusable.

## Notes

- Always make a complete backup before importing rigs or using third-party editors.
- Check firmware and model compatibility before using a preset on stage.
- Unofficial tools may use undocumented formats or local APIs; test them first on a separate setlist.
- Some resources target older models such as Gigboard or Pedalboard and are included for research only.

## Contributing

Pull requests are welcome. Include the tested model, firmware version, operating system, and a short description of the resource.
