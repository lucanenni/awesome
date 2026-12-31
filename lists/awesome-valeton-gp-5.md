# Awesome Valeton GP-5

> A curated list of official and community resources for Valeton GP-5.

## Contents

- [Official](#official)
- [Manuals](#manuals)
- [Custom Firmware](#custom-firmware)
- [Unofficial Editors and Tools](#unofficial-editors-and-tools)
- [Controllers and Hardware](#controllers-and-hardware)
- [NAM and TONE3000](#nam-and-tone3000)
- [Preset Tools](#preset-tools)
- [Community and Reviews](#community-and-reviews)

## Official

- [Valeton GP-5 product page](https://www.valeton.net/product/gp-5/) — Official product page with specifications, software, firmware and manual links.
- [Introducing the All-New GP-5](https://www.valeton.net/?p=17435) — Official announcement of the pedal.
- [Official downloads](https://www.valeton.net/download/) — Valeton download hub for firmware, software and manuals; the [firmware page](https://www.valeton.net/firmware/) lists every model.
- [GP-5 firmware V1.0.6](https://www.valeton.net/download/165/gp-5/19669/gp-5-firmware-v1-0-6-zip%ef%bc%88compatible-with-mobile-phone-software-v1-0-4%ef%bc%89.zip) — Official firmware package, marked compatible with the mobile software V1.0.4.
- [Valeton Suite for iOS](https://apps.apple.com/us/app/valeton-suite/id6739420888) and [for Android](https://play.google.com/store/apps/details?id=com.sonicake.gp_5) — Official apps for tone editing, patch management and updates over Bluetooth. Desktop software is for file management, firmware updates and audio streaming (per the Bonedo review below).
- [GP-5 Q&A (PDF)](https://res.valeton.net/Uploads/wp/2025/07/VALETON-GP-5-QA.pdf) — Official question-and-answer sheet.
- [Windows 11 firmware update fix](https://www.sweetwater.com/sweetcare/articles/valeton-gp-series-firmware-update-fix-on-windows-11/) — SweetCare guide for firmware update problems on Windows 11.

## Manuals

- [Valeton user manuals](https://www.valeton.net/user-manual/) — Official manual page; pick the GP-5.
- [GP-5 manual mirror](https://www.manualslib.tech/guide/1043096/valeton-gp-5-manual.html) — ManualsLib copy, useful for browser reading and searching.

## Custom Firmware

Unofficial and unsupported: back up your presets and read each project's flashing and recovery notes first.

- **OpenGP5** — MIT open firmware platform that replaces the firmware on both of the GP-5's processors, with drivers, build tools and a C API; it contains no Valeton code and Valeton's firmware can be reinstalled. The README warns that some GP-5s have a fault in the DSP's updater that can stop a flash and may need a debug adapter to fix. Not affiliated with Valeton.
  - [Site](https://opengp5.github.io/) — Documentation, a [web flasher](https://opengp5.github.io/flasher/) (Chrome, Edge, Opera) and a [phone remote](https://opengp5.github.io/remote/) over Bluetooth.
  - [Code](https://github.com/OpenGP5/OpenGP5) — Source repository and releases.
- [OpenGP5 Launchpad](https://github.com/OpenGP5/Launchpad) — MIT desktop app (macOS, Windows, Linux) that flashes firmware, loads captures and IRs, edits presets live and makes backups; it works with Valeton's firmware V1.0.6 and with firmwares built on OpenGP5.
- [NAM Loader](https://github.com/OpenGP5/NAM-Loader) — MIT OpenGP5 firmware that runs Neural Amp Modeler A2 captures on the pedal: 30 captures, 12 cab IRs and 8 presets, each with a noise gate and a 3-band EQ. Installing it erases the presets and files of the firmware it replaces.
- [Dreamcatcher](https://github.com/OpenGP5/Dreamcatcher) — MIT ambient OpenGP5 firmware: a micro-looper, a glitch delay that smears into reverb, granular effects and a reverb.
- [OpenGP5 firmware template](https://github.com/OpenGP5/firmware-template) — MIT-0 starting point for your own firmware, which builds, tests and releases itself on GitHub.
- [OpenGP5 Emulator](https://github.com/jopdorp/OpenGP5-Emulator) — MIT desktop simulator that runs OpenGP5 effects on your computer (live window on Linux with JACK) and exercises parts of the stock GP-5 and GP-50 firmware. No release.
- **Frost** — MIT preview firmware built on OpenGP5: a nine-slot signal chain with 115 effect and amp blocks, native NAM A2 Lite captures (up to 55; none included), 42 custom cabinet IR positions, 60 editable presets, songs and setlists, USB MIDI, USB audio, Bluetooth MIDI and (new and experimental) Bluetooth audio, plus browser tools for live editing, backups and firmware installation. The release notes add that a Chocolate Plus connects to the pedal over Bluetooth by itself. The README warns that heavy chains can exceed the DSP budget. **AI-assisted** (commit history includes Claude co-authored commits).
  - [Site](https://freelender.github.io/frost-gp5/) — Frost Studio, the browser editor and firmware installer.
  - [Code](https://github.com/freelender/frost-gp5) — Source repository, guides and releases.
- [Frost RU](https://github.com/lmarkdemon-cmyk/Frost-RU-GP5) — Russian-language build of Frost (based on an earlier Frost and OpenGP5): Russian interface, 87 effects, up to nine blocks, clip indicators and an Android remote app over Bluetooth MIDI (APK in the releases). No licence file.
- [VALEDOOM](https://github.com/flameshikari/valedoom) — MIT-0 OpenGP5 firmware that lets you play DOOM and DOOM II on the GP-5's 160×80 screen with the guitar as the controller; you supply your own WAD files. The README says it was written entirely with AI and that flashing replaces the firmware. [Site](https://vd.hexed.pw).
- **HALO** — Experimental free firmware by Klangwelt Audio, built on OpenGP5, that turns the GP-5 into a looper with reverbs and delays; freeze, glitch and reverse need a MIDI controller such as a Chocolate Plus. Flashed with the OpenGP5 web flasher; it can remove the presets of the firmware it replaces, so back up first. Tested on one GP-5 so far, and the accuracy of its tuner has not been checked. Source is offered as a ZIP; no licence declared, no release. **AI-assisted** (stated by the project).
  - [Site](https://klangweltaudio.github.io/halo/) — Sound demos, firmware download, install guide and Chocolate setup page.
  - [Code](https://github.com/klangweltaudio/klangweltaudio.github.io) — Firmware, source ZIP and manual.
- **ZENITH GP5** — Free firmware for the GP-5 by STRATUM AUDIO, built on OpenGP5, in three editions you switch between: Acoustic Station (piezo guitars, body IRs), Electric Station (amps, drives, cabinets and effects) and Bass Station. All work as a USB audio interface and take user IRs; the browser editor (Chrome or Edge on a computer) installs them and backs up the pedal. The site shows no licence or firmware source. Installing replaces Valeton's presets, so back up first; the FAQ warns that some units stall in Valeton's DSP updater and need a soldered one-time recovery. **AI-assisted** (the website repository's history includes Claude co-authored commits).
  - [Site](https://stratumaudio.github.io/zenith-gp5.html) — Overview and guides.
  - [Editor](https://stratumaudio.github.io/editor/) — Editor and firmware installer.
- [Valeton Unlocker](https://github.com/flameshikari/valeton-unlocker) — MIT web app (Chromium, USB or Bluetooth MIDI, no install) that changes the menu language of supported pedals directly; the README lists the GP-5 on firmware V1.0.6 as the only tested device. [Site](https://vu.hexed.pw).
- [Valeton GP-5 in Portuguese (PT-BR)](https://github.com/pagueobaixista-afk/valeton-gp5-ptbr) — MIT script that applies a 25-string Portuguese screen translation to the official V1.0.6 firmware (English stays available); it does not ship the firmware file. The README is in Portuguese, English and Spanish.
- [Valeton English patch scripts](https://github.com/kosmo-sys/valeton-english-patch) — GPL-3.0 PowerShell scripts that patch Chinese firmware strings to English for the GP-50, with experimental GP-5 and GP-100 scripts that the README says have **not been tested on hardware**.

## Unofficial Editors and Tools

- [VLTN Tone Studio](https://github.com/grzmol/vltn-tone-studio) — GPL-3.0 desktop editor and librarian (Windows, macOS and Linux builds in the [releases](https://github.com/grzmol/VLTN-Tone-Studio/releases)) for the GP-5, GP-50, GP-150, GP-180 and GP-200 family: live tone editing over USB, sorting and backing up every slot, matching a song's guitar tone, and bringing NAM captures and IRs from TONE3000 to the pedal. On the GP-5 it names the real gear each model is based on.
- [Valeton GP-50 / GP-5 editor](https://github.com/drewmerc302/valeton-gp50) — MIT source of the browser editor over WebMIDI whose reverse-engineered SysEx protocol and `.prst` format underlies several of the editors below. The author says the hosted build is retired and that they no longer own the hardware.
- [GP-5 Editor](https://github.com/fsanchezlme97-ui/gp5-editor) — Spanish-language web editor (Chrome or Edge) derived from the project above: live editing, a visual pedalboard, backups and AI-created presets; Windows, macOS and Linux launchers in the releases. Licence not detected. **AI-assisted** (commit history includes Claude co-authored commits).
- **Editor GP-5 / GP-50** — Portuguese-language browser editor with bulk editing, over USB or Bluetooth (Chrome or Edge, desktop or Android), with a preset converter folder. Licence not detected. **AI-assisted** (commit history includes Claude co-authored commits).
  - [Site](https://davidfalcaoneto.github.io/Editor_GP-5_GP-50/) — Hosted editor.
  - [Code](https://github.com/davidfalcaoneto/Editor_GP-5_GP-50) — Source repository.
- [GP Editor Offline](https://github.com/suigin10/gp5-editor-offline) — MIT unofficial offline Windows 11 editor (Japanese README) over USB or Bluetooth, based on the rvalladares GP5 Editor: preset tools, backups and USB IR and SnapTone transfer, with no browser or firmware update needed.
- **GP-5 Web Controller** — Apache-2.0 browser controller with two modes: Bluetooth (full control through SysEx) and USB MIDI (basic, Control Change).
  - [Site](https://helvecioneto.github.io/gp5-wc/) — Hosted controller.
  - [Code](https://github.com/helvecioneto/gp5-wc) — Source repository.
- **GP-5 Remote and GP-5 Bridge** — Two single-page web tools by the same author: one controls presets and effects from a phone over Bluetooth (works in Bluefy on iPhone), the other bridges an M-VAVE Chocolate footswitch to the GP-5 over Bluetooth. No licence, no README. **AI-assisted** (commit history includes Claude co-authored commits).
  - [GP-5 Remote](https://github.com/marclloyd0207-dev/gp5-remote) — Source repository.
  - [GP-5 Bridge](https://github.com/marclloyd0207-dev/gp5-bridge) — Source repository.
- **GP-5 Assistant** — MIT web studio over Web MIDI for the GP-5 (the repository also names the Sonicake Pocket Master) with a Gemini-powered tone assistant; running it locally needs your own Gemini API key, and the README is only the AI Studio template.
  - [Site](https://assistente-de-timbres-valeton-gp-5.vercel.app) — Hosted app.
  - [Code](https://github.com/TaveiraDev/Assistente-de-Timbres---Valeton-GP5-e-Pocket-Master) — Source repository.
- [gp5-editor-IA](https://github.com/tomy1976/gp5-editor-IA) — Single-page web editor for the GP-5 with AI help, as one HTML file with no README or licence.
- [GP-STUDIO](https://github.com/HnoSistems/GP-STUDIO) — Spanish-language Web MIDI prototype for the GP-5 (Chrome or Edge on a computer, served locally): reads the 100 preset names and the active preset, selects presets (Program Change, or the app's SysEx with a confirmation box because the README ties it to the pedal freezing), switches blocks on and off live, and has a SysEx builder and monitor. It does not back up or write presets. No licence, no release.
- [GP-5 Companion PWA](https://github.com/PPaolo95/gp5-preset-simulator) — Italian-language offline mobile app that simulates a GP-5-style rig for preparing presets and playing live (a three-button Verse/Chorus/Solo mode, a tuner and SnapTone/NAM slots). The README does not say it talks to the pedal. No licence.
- [PedalChat](https://github.com/francescorizzo-cyber/patchpilot) — Chat-based AI editor for Zoom, Boss, Valeton and NUX pedals on Android, Windows, macOS and Linux. The README lists the GP-5 as coming, read-only for now; the pedals it says were tested on real hardware are Zoom models. Licence not detected. [Site](https://francescorizzo-cyber.github.io/patchpilot/).
- [GP Tone Builder](https://apps.apple.com/app/id6760564651) — Closed-source iOS app that analyses the guitar or bass tone of a song with AI, builds a patch with the pedal's own effects and parameters and sends it to the pedal over Bluetooth; the listing names the GP-5, GP-50, GP-150 and GP-180. Free to try for three song analyses, then $29.99 a year.
- [Control Touch updater](https://github.com/giaikkigt/control-touch-atualizador) — Portuguese-language site with a browser (Web Serial) updater for Control Touch ESP32 touch screens made for the Nano Cortex and the GP-5; firmware files and manuals are in the repository. **AI-assisted** (commit history includes Claude co-authored commits). [Site](https://controltouchbr.com.br).
- [Valeton Suite Wine patcher](https://github.com/ivaniacono/valeton-suite-patcher) — Python patcher that runs the Windows Valeton Suite under Wine on Linux. The README says firmware upgrades have not been tested under Wine and could brick the pedal, so avoid them there.
- **PedalCue** — MIT Android app (8 or newer) for playing live: switches GP-5 presets by song part over Bluetooth or USB, with tone editor, tuner and NAM captures converted on the phone. Preset switching works on stock firmware; live tone editing, storage and captures need the open firmware, a patch on Frost (`.bin` in the releases). The author notes not every feature has been checked on real hardware. **AI-assisted** (commit history includes Claude co-authored commits).
  - [Site](https://asmodeliy.github.io/pedalcue/) — Project page and browser demo with a simulated pedal.
  - [Code](https://github.com/asmodeliy/pedalcue) — Source and [releases](https://github.com/asmodeliy/pedalcue/releases) (APK).
- [GP-5 / GP-50 Editor (rvalladares)](https://rvalladares.com/gp5/gpeditor/) — Unofficial web editor over Web Bluetooth, the base for other editors such as GP Editor Offline.
- [MIDI SysEx WebDebug](https://ricardojlrufino.github.io/midi-sysex-webdebug/valeton.html) — Browser page (Web MIDI, Portuguese) that captures, groups and labels SysEx messages to document a pedal's protocol, with a Valeton variant that acknowledges each object the pedal sends; for protocol work, not for editing tones. No licence declared. **AI-assisted** (commit history includes Claude co-authored commits). [Source](https://github.com/ricardojlrufino/midi-sysex-webdebug).

## Controllers and Hardware

- [GP-HUB](https://rvalladares.com/gp5/gphub/) — Firmware for the ESP32-2432S028R ("Cheap Yellow Display") board that links an M-VAVE Chocolate to a GP-5 or GP-50 over Bluetooth and can pose as the pedal so that an editor app connects through it. Ready-to-flash images only (four screen rotations), no source and no licence statement; nothing is written to the pedal.
- [GP-5 STM32 MIDI Controller](https://github.com/vardelean/GP5_STM_V1) — DIY USB host MIDI footswitch controller for the GP-5 on an STM32G0B1 microcontroller, with preset, CTL and tap tempo control and hardware and operating guides (MIT per the README). Build it from source; no release.
- [Tonex Controller](https://github.com/Builty/TonexOneController) — Apache-2.0 ESP32-S3 controller and display for the IK Multimedia Tonex One and Tonex Pedal that also supports the GP-5: select its 20 presets from a touch screen, WiFi, wired or Bluetooth footswitches or MIDI. Listed in more detail in the [Awesome M-VAVE Chocolate](awesome-mvave-chocolate.md) list.
- [Chocotone](https://solispensa.github.io/Chocotone/) — MIT ESP32 and ESP32-S3 BLE and USB MIDI controller configured from a web editor, aimed at the Sonicake Pocket Master and the GP-5 ([source](https://github.com/solispensa/Chocotone)). The README calls the current release a beta.
- [GP-5 WIDI bridge](https://github.com/ktemelkov/valeton_gp5_widi_bridge) — MIT Arduino firmware for an ESP32-S3 that powers the GP-5 over USB-OTG and turns a BLE footswitch such as the M-VAVE Chocolate into the Control Change preset messages the pedal needs; it needs soldering to the USB-OTG pads.
- **GP-5 Link** — Two firmware projects by ktemelkov that switch GP-5 presets from the guitar: a guitar-mounted controller over BLE and a separate OLED display (nRF52840) that shows the current preset, with a BLE preset manager; an ESP32 variant and an older in-guitar-switch version (replaced by these, per its README) are also published. They need modifying the guitar.
  - [Site](https://ktemelkov.github.io/valeton-gp5-link/) — Preset manager.
  - [Code](https://github.com/ktemelkov/valeton-gp5-link) — Controller and display firmware.
  - [ESP32 variant](https://github.com/ktemelkov/valeton-gp5-link-ESP32) — MIT ESP32-C3 version ([site](https://ktemelkov.github.io/valeton-gp5-link-ESP32/)).
  - [In-guitar switch](https://github.com/ktemelkov/valeton_gp5_in_guitar_switch) — MIT earlier ESP32-C3 version.
- [Esp32S3-GP5](https://github.com/layerswing/Esp32S3-GP5) — GPL-3.0 Arduino sketch that sends SysEx from an ESP32-S3 to the GP-5. Minimal README.
- [ValetonGP5_RaspberryHub](https://github.com/cfgarcia1903/ValetonGP5_RaspberryHub) — Python scripts (mido) that make a Raspberry Pi a bridge between an M-VAVE Chocolate Plus and the GP-5, reading the preset names over SysEx. One-line README with no setup notes; no licence, no release, not shown tested on hardware.

## NAM and TONE3000

- [Use TONE3000 NAM Captures on Valeton GP Pedals](https://www.tone3000.com/blog/tone3000-valeton-nam-guide) — TONE3000 guide to converting and loading NAM captures on Valeton GP pedals via SnapTone and the companion software.
- [NAM A2 to A1 converter](https://github.com/drewmerc302/nam-a2a1-converter) — Desktop app (Windows, macOS, Linux; optional NVIDIA acceleration) that distills NAM A2 captures into A1 files for devices that accept only A1, including the GP-5, GP-50 and GP-150. No licence file.
- [NAM Loader](https://github.com/OpenGP5/NAM-Loader) and [Frost](https://github.com/freelender/frost-gp5) — Custom firmwares above that load A2 captures (Frost plays their A2 Lite part) instead of Valeton's SnapTone format.

## Preset Tools

- [GP Presets Converter](https://github.com/ezra-svg-alt/GP-Presets-Converter) — MIT fork of an earlier converter that converts `.prst` presets between the GP-50 and the GP-5 and recomputes the CRC-8 checksum so Valeton Suite accepts the result; a Windows batch file is included. The README says some effect on/off states may still differ after conversion. **AI-assisted** (commit history includes Claude co-authored commits).
- [GP-5 ↔ GP-200 Patch Converter](https://github.com/jadebeer/gp5-gp200-patch-converter) — GPL-3.0 browser tool that converts `.prst` patches between the GP-5 and GP-200 and reports what was copied, adjusted, swapped or lost. It does not connect to the pedal (load the file with Valeton's software); one converted patch in each direction was tested on real hardware. **AI-assisted** (commit history includes Claude co-authored commits). [Site](https://jadebeer.github.io/gp5-gp200-patch-converter/).
- [Valeton GP-5 preset studio](https://github.com/dennyscottjupiter-spec/valeton-suite) — Claude Code project that builds `.prst` presets from a song or band name, to load with the Android Valeton Suite; the repository includes a CLAUDE.md and a presets index. No licence. **AI-assisted** (commit history includes Claude co-authored commits).

## Community and Reviews

- altstrument: [GP-5](https://altstrument.org/devices/valeton-gp-5) — Directory pages of third-party firmware and tools.
- [Guides for the GP-5/50 and Chocolate (rvalladares)](https://rvalladares.com/gp5/) — Step-by-step guides to connect the original Chocolate and the Chocolate Plus to the GP-5 or GP-50 over Bluetooth, USB or MIDI.
- [Guitar World: Valeton GP-5 review](https://www.guitarworld.com/gear/effects-pedals/valeton-gp-5-review) — Review calling it a bargain, with notes on Bluetooth connection and a Windows 11 driver issue.
- [Sound On Sound: Valeton GP-5 review](https://www.soundonsound.com/reviews/valeton-gp-5) — Review of the pedal's sound and value.
- [Bonedo: Kleiner Alleskönner: Valeton GP-5](https://www.bonedo.de/?p=2543723) — German review that explains editing over Bluetooth through the Valeton Suite app.
- [Gearnews: Valeton GP-5](https://www.gearnews.com/valeton-gp-5-guitar-pedal/) — Launch coverage focused on NAM playback.
- [Morningstar: GP-5 USB MIDI control with an MC6 PRO](https://www.morningstar.io/post/valeton-gp-5-usb-midi-control-with-morningstar-mc6-pro-simple-guide) — Guide to recalling GP-5 presets from a Morningstar controller with Control Change messages.

## Notes

- Always back up presets before updating firmware or importing third-party files.
- Several community editors build on the reverse-engineered protocol of the GP-50 editor above; verify GP-5 support in each project before writing to the pedal.
- Related lists: [Awesome Valeton GP-150](awesome-valeton-gp-150.md) and [Awesome Sonicake Pocket Master](awesome-sonicake-pocket-master.md).

## Contributing

Pull requests are welcome. Include the tested device, firmware version, operating system, and a short description of the resource.
