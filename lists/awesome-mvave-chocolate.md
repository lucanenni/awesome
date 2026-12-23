# Awesome M-VAVE Chocolate

> A curated list of official and community resources for the M-VAVE (Cuvave) Chocolate and Chocolate Plus wireless MIDI foot controllers.

## Contents

- [Official](#official)
- [Manuals](#manuals)
- [Unofficial Editors](#unofficial-editors)
- [Reverse Engineering](#reverse-engineering)
- [Community and Guides](#community-and-guides)

## Official

- [M-VAVE Chocolate product page](https://www.m-vave.com/product?id=chocolate) — Official page for the original Chocolate: a pocket-sized four-footswitch wireless MIDI controller (also marketed as a page turner) with a command-feedback display, USB-C charging, and up to 12 hours of use.
- [M-VAVE Chocolate Plus product page](https://www.m-vave.com/product?id=chocolate-plus) — Official page for the Chocolate Plus: Bluetooth 5.0 and USB, a built-in host interface for controlling effects units directly, an advanced custom mode with switchable banks, and a 300 mAh battery (2.5 h charge, up to 12 h of use).
- [M-VAVE Downloads](https://www.m-vave.com/download) — Official CubeSuite and MidiSuite editors, SincoOTA firmware updater, Sinco Connector (Windows BLE), and firmware for both models.
- [M-VAVE app downloads](https://www.m-vave.com/appdownload) — Official desktop and mobile software page.

## Manuals

- [Chocolate Plus user manual (ManualsLib)](https://www.manualslib.com/manual/4522584/M-Vave-Chocolate-Plus.html) — Panel layout, software acquisition, connection, and usage of the Chocolate Plus.
- [Chocolate Plus software instructions (Manuals+)](https://manuals.plus/m/18d70cfaf3529f260e31f644b97214bca665309586d3ba218d1cc2c127ddb028) — Guide to the MIDI editing interface (channel, type, and data fields for PC, CC, Note, and SysEx messages).
- [Chocolate Plus user manual (Manuals+)](https://manuals.plus/asin/B0F8VRKM6K) — Mirror of the Chocolate Plus manual.
- [Chocolate programmable MIDI controller manual (Manuals+)](https://manuals.plus/ae/1005003192985706) — Mirror of the instruction manual for the original Chocolate.
- [Chocolate Plus manual (Notice-Facile)](https://www.notice-facile.com/en/manual/1784538/m-vave+chocolate-plus) — English 10-page manual mirror.

## Unofficial Editors

- **Chocolate Plus custom firmware (dtnprt)** — Modded firmware for the Chocolate Plus (FootCtrlPlus), built by patching the original M-VAVE firmware 012 (checked by SHA-256, no binaries redistributed): shorter footswitch debounce and combo window, short taps no longer dropped, and a custom name/version reply. Flash with SincoOTA with the pedal not paired; at your own risk.
  - [Site](https://dtnprt.github.io/chocolate/firmware/) — Firmware page and build guide.
  - [Code](https://github.com/dtnprt/chocolate-plus-re) — Patch/build scripts, changelog and CubeSuite analysis notes.
- [ChocoEdit](https://github.com/jonpikereally/ChocoEdit) — MIT Morningstar-style macOS editor for the Chocolate Plus: read all settings over USB MIDI, edit Custom MIDI, Mix Key and Custom keyboard modes (up to 16 PC/CC/Note/SysEx messages per switch), write back with an automatic backup and read-back check, `.chocoplus` settings files, live MIDI monitor and a documented SysEx [protocol](https://github.com/jonpikereally/ChocoEdit/blob/main/PROTOCOL.md). Not made or supported by M-VAVE.
- [mwave-rust](https://github.com/ycollet/mvave-rust) — MIT native Rust terminal editor for the Chocolate Plus on macOS and Linux (no CubeSuite, Wine or browser), implementing the configuration layout and Bluetooth protocol documented by chocolate-plus-re and compatible with its `.fcp` files. No release; **tested only against a simulated pedal, not on a real Chocolate Plus**. AI-assisted (AGENTS.md).
- [AmperoStompII-MCP](https://github.com/JuliaNazka/AmperoStompII-MCP) — GPL-3.0 pair of MCP servers (English and Portuguese docs) that let Claude control a Hotone Ampero II Stomp and a Chocolate Plus over USB MIDI, plus the [Ampero Remoto](https://julianazka.github.io/ampero-remoto/) Web MIDI app for Android. Protocols decoded from the official editors' traffic; unaffiliated, use at your own risk.
- [Chocolate Studio](https://chocolate-studio.mmonteiro.dev) — MIT browser editor for MIDI controller configurations (Portuguese and English, runs entirely client-side) whose first target is the Chocolate Plus, with a protocol library derived independently from CubeSuite observation and hardware experiments; beta ([source](https://github.com/matheus3301/chocolate-studio)). It writes then rereads every byte, offers all thirteen modes, implements no firmware update or factory reset, and its README says physical footpress behaviour and power-cycle persistence still need validation.
- [Choco Editor](https://github.com/RavenEibu/choco-editor) — GPL-3.0-or-later single-page web editor (Web MIDI with SysEx, in Chrome, Edge or Firefox on a computer; run it from the file with a local server, since the project has no hosted page yet) for the Chocolate's footswitches: reads the pedal twice and compares, edits the 12 known modes, advanced custom mode (up to 16 CC or PC messages per button), keyboard and custom-control modes, with an effect picker for Line 6 Helix / HX, Quad Cortex and HeadRush Prime, TOML presets and automatic backups before every write. The README says it was tested on a Chocolate with firmware 031 and that the Chocolate Plus is recognised but was not tested on real hardware. Unofficial, at your own risk. No release.
- [COMPUTE Chocolate Editor](https://alexknip-volgastimme.github.io/compute-blackbox/chocolate.html) — Browser editor (experimental) for the Chocolate and Chocolate Plus over USB from the GPL-3.0 COMPUTE project ([source](https://github.com/alexknip-volgastimme/compute-blackbox/tree/main/web/chocolate)): read and write the device, work offline, save settings, export `.fcp` and download a backup.
- [OpenChocolate](https://github.com/majabojarska/OpenChocolate) — Free, open-source web-based configuration tool for the Chocolate Plus (also known as FC2 / FootCtrl Plus) over Web MIDI SysEx, with no drivers or install: device discovery, configuration read-back, and per-mode views (Program Change banks, per-footswitch CC and latching, advanced custom modes). Runs locally from the repository; no hosted build is published.
- [zoom-ms-chocolate-midi](https://github.com/nilsjesper/zoom-ms-chocolate-midi) — Generates a CubeSuite preset (`.fcp`) so a Chocolate Plus can control an original Zoom MS-50G directly, toggling effects and the tuner and jumping between patches, with no computer in between (stock 3.10 firmware; MIDISTOMP firmware adds effects 4-6 and knob control).
- [chocolate-bridge](https://github.com/goto-a-toast/chocolate-bridge) — MIT macOS bridge (Japanese and English README) for the original Chocolate (not the Plus): it converts the pedal's Program Change messages into notes on a virtual MIDI port so every switch in every group becomes a mappable toggle in Ableton Live, with no official app running. Tested on one original Chocolate on macOS 14.
- [Stompilot](https://github.com/danmigdev/stompilot) — GPL-3.0 visual MIDI configurator for the Chocolate Plus on Android and Windows (which lets you create named CC, Program Change and SysEx commands in the editor): a built-in TANK Mini profile or your own CC, Program Change and SysEx assignments, edited on a local copy of the controller configuration before applying it; `.apk` and `.exe` in the releases. Not yet in the F-Droid catalogue.
- [footctrl](https://github.com/dsrw/footctrl) — MIT firmware patch for the original Chocolate ("FootCtrl", JieLi AC636N; not the Plus) that adds state feedback: in Manufacturer Control mode, apps such as Loopy Pro can send CC 20–23 back and the pedal lights segments on its two-digit display. Feedback works over USB MIDI only for now.
- [GT-Connect](https://github.com/PauloNetoGit/GT-Connect) — Portuguese-language Flutter Android app ("Pedal Ponte") that uses the phone as a bridge from a MIDI pedal such as the Chocolate Plus (Bluetooth MIDI) to a BOSS GT-1 (USB OTG): each button can go to a patch, step patches, toggle two patches or switch an effect. Release APK available; no licence declared.
- [ESP32-S3-BOSS-GT1-BLE-Bridge](https://github.com/alascarlosroberto7-beep/ESP32-S3-BOSS-GT1-BLE-Bridge) — Arduino IDE sketch that lets an ESP32-S3 sit between a Chocolate Plus and a BOSS GT-1 so the pedal controls the GT-1 over MIDI. No licence declared.
- [RaspMIDI](https://github.com/mguande/RaspMIDI) — Portuguese-language Raspberry Pi web system (patch management, effects, MIDI commands) for a Zoom G3X controlled by a Chocolate Plus. No licence declared.
- [Chocolated](https://github.com/LouisHrg/chocolated) — ESP-IDF preset display for two Chocolates (driving a Quad Cortex and a sampler) on a Waveshare ESP32-S3 4.3" touch screen, with a 3D-printable case; BLE, AP and screen code adapted from TonexOneController. No licence declared.
- [katana-gen3-50-chocolate-plus](https://github.com/filhodomauro/katana-gen3-50-chocolate-plus) — Portuguese-language configuration for controlling a Boss Katana Gen 3 50 W amp from a Chocolate Plus.
- **Kaze-Katana** — Apache-2.0 ESP32-S3 USB-host controller for a Boss Katana MkII amp (firmware in the releases): it pairs over BLE-MIDI directly with a foot controller and maps program changes and CCs to Katana channels, effects and tap tempo, with a self-hosted browser patch studio and a 3D-printable enclosure. The README lists the Chocolate, Chocolate 2 and Chocolate Plus (names `FootCtrl`, `Chocolate`, `Sinco`) as supported and says only the Sonicake Pocket Control was tested and verified. It does not say it has been tried with a Chocolate.
  - [Site](https://narioinc.github.io/kaze-katana/) — Documentation and guides.
  - [Code](https://github.com/narioinc/kaze-katana) — Source, CAD files and firmware releases.
- [bandbox-midi-bridge](https://github.com/lucanenni/bandbox-midi-bridge) — ESP32-S3 bridge that lets a Chocolate Plus (looper mode 4, plus an expression pedal on the TRS input) control a JBL BandBox Solo or Trio over BLE with no change to the pedal's firmware; see the JBL BandBox list for details.
- [PyFootCtrl](https://github.com/varlen/pyfootctrl) — Python companion app for the Chocolate that implements custom behaviours for the footswitch.
- [altstrument: Chocolate](https://altstrument.org/devices/m-vave-chocolate) — Third-party firmware and tools directory page for the device.
- [mvave-chocolate-tui](https://github.com/WilsonNet/mvave-chocolate-tui) — Terminal UI for configuring the Chocolate on Linux.
- [ChocolatePlus (Ableton)](https://github.com/zwass/ChocolatePlus) — Ableton Live 12 control surface script that lets a Chocolate Plus launch clips in Session View (button B is left unassigned); includes a CubeSuite "Advanced custom mode" preset.
- [TransportCC](https://github.com/cartfisk/TransportCC) — Ableton Live MIDI Remote Script that turns a Chocolate into a transport controller: play, rewind/forward by bar, record, undo, metronome and loop.
- [mvave-chocolate-ableton](https://github.com/leohfurlan/mvave-chocolate-ableton) — MIT Ableton Live 12 Remote Script plus a Max for Live view (Portuguese README) for the Chocolate in `Program change C` mode: real toggles synced with Live, the pedal's own bank switching, an in-track or floating panel, MIDI monitor and live looping.
- [Chocolate Editor](https://github.com/fauconnier-n/chocolate-editor) — Unofficial browser editor ([open it](https://fauconnier-n.github.io/chocolate-editor/); Web MIDI over USB, no install) for the original Chocolate: twelve modes in plain words, per-switch reactions (tap, on/off, hold, auto-repeat) sending controllers, presets, notes or raw MIDI bytes, expression pedal ranges, a "Try it" monitor, one-click backup and restore, and a demo device. Its README says it was tested on one unit (firmware 030). No licence; **AI-assisted** (the repository carries a `CLAUDE.md` and Claude co-authored commits).
- [chocolate-midi-editor](https://github.com/yudaikobayashi/chocolate-midi-editor) — MIT browser editor for the Chocolate and Chocolate Plus (Chrome or Edge, Web MIDI over USB; with switches shown as cards): backs up and edits the pedal's settings. The README credits the SysEx format and Plus layout to Chocolate Studio and the original Chocolate layout to mvave-chocolate-sysex, and says it is not made or supported by M-VAVE. Now hosted at [yudaikobayashi.github.io/chocolate-midi-editor](https://yudaikobayashi.github.io/chocolate-midi-editor/). **AI-assisted** (Claude co-authored commits).
- **YT Foot Player** — Installable web app (PWA for Chrome, Edge, Brave or Arc; Windows, macOS and Linux) for practising with YouTube videos hands-free from a Bluetooth or USB foot controller, built with the Chocolate and Chocolate Plus in mind: play/pause, rewind and forward, speed steps and a single-switch A-B loop, with MIDI-Learn (Program Change, Control Change, Note On) and keyboard/HID input. No licence declared.
  - [Site](https://agonzago.github.io/yt_foot_player/) — Live app.
  - [Code](https://github.com/agonzago/yt_foot_player) — Source repository.
- **Pocket Master Web-AI** — MIT browser editor for the Sonicake Pocket Master which adds a MIDI controller area and a Chocolate Plus configurator: it reads and writes the Chocolate's memory (like CubeSuite, with an automatic backup before writing), maps each button to Pocket Master actions with learn mode, and the Chocolate then works without a computer. Also over Bluetooth MIDI on desktop and Android; the release notes say to back up before writing.
  - [Site](https://josepedrorocha-star.github.io/pocket-master-web-ai/) — Live app.
  - [Code](https://github.com/josepedrorocha-star/pocket-master-web-ai) — Source repository.
- [cq-bluetooth-controller](https://github.com/btafoya/cq-bluetooth-controller) — Raspberry Pi 3B wireless MIDI bridge that lets a Chocolate Plus control an Allen & Heath CQ-20B mixer, with install and read-only deployment scripts and extensive docs.
- [Chocolate Plus × REAPER Guitar Rig](https://github.com/Aditosom/ChocolatyPlus-Reaper-Guitar-Rig) — Windows guitar-rig appliance (FastAPI service driving REAPER via loopMIDI and OSC) to switch Neural DSP amps and presets from a Chocolate Plus and a tablet, with crossfade, tuner, stomp mode and looper; no licence declared.
- [TonexOneController](https://github.com/Builty/TonexOneController) — Apache-2.0 ESP32 controller for the IK Multimedia Tonex One, Tonex Pedal and Valeton GP5; in Bluetooth client mode it uses a Chocolate or Chocolate Plus to switch presets (4 buttons plus bank up/down).
- [midilistener](https://github.com/TeoTzeShuen/midilistener) — ESP32-S3 sketch (PlatformIO, no licence declared) that listens to the Chocolate Plus's BLE MIDI broadcasts and drives an 8-LED WS2812B strip, giving per-switch state indicators that the footswitch itself lacks. **AI-assisted** (commit history includes Claude co-authored commits).
- [FootCtrl](https://github.com/ToninoTarsi/FootCtrl) — UWP (Windows) app that forwards the Chocolate's BLE MIDI messages to a loopMIDI virtual port. Repository has no README and no declared licence.
- [chocolate-midi](https://github.com/jardous/chocolate-midi) — CircuitPython `code.py` for replacing the internals of a dead Chocolate with a Seeed XIAO board; USB MIDI works, BLE is not supported (README, 2025).
- [Pedal Player](https://timeipert.github.io/pedal-player/) — Setlist player for live performance (web app and Android APK, which makes Spotify the default music source) that plays a fixed list of audio files on the phone and is operated by a Bluetooth foot pedal in keyboard mode, such as the Chocolate, with an automatic Bluetooth LE reconnect on Android ([source](https://github.com/timeipert/pedal-player); no licence declared). The author lists a real Chocolate as not checked yet. AI-assisted (Claude commits).
- [namzero-lite](https://github.com/raffaeleguidi/namzero-lite) — Italian-language realtime guitar engine for the Raspberry Pi Zero 2W (NAM lite models, fixed-slot chain, web UI, `.deb` releases) that can be footswitched by a Chocolate through a separate BLE MIDI bridge. No licence declared.
- [Pedal Intro Player](https://github.com/rodo1985/m-vave-chocolate-intro-player) — MIT installable web app that fires up to four intros or backing tracks from a Chocolate in keyboard mode.

## Reverse Engineering

- [mvave-chocolate-sysex](https://github.com/cbix/mvave-chocolate-sysex) — Early SysEx dumps and observations for the Chocolate, including messages that switch the controller's basic mode (for example to "Program change C") with `aseqsend`; notes that configuration only worked while the official app was connected and that SysEx over BLE MIDI did not.
- [OpenChocolate reverse-engineering notes](https://github.com/majabojarska/OpenChocolate/tree/main/reverse-engineering) — MIDI protocol specification, a protocol addendum with findings from the official apps, USBPcap captures, and a pcapng-to-SysEx extraction script.
- [midi-revchoco](https://github.com/kohebth/midi-revchoco) — MIT reverse-engineering notes, Python flashing tools for Linux and a replacement firmware (USB MIDI and BLE MIDI, boot rescue on footswitch A) for the Chocolate / SINCO FootCtrl with the JieLi AC636N chip; the first flash from stock goes over BLE. No release, build it yourself; the repository also archives the stock firmware and official apps. Replacing the firmware can brick the pedal.

## Community and Guides

- [Step-by-step tutorial: Chocolate as a cheap MIDI Bluetooth footswitch for Fractal (Fractal Audio Forum)](https://forum.fractalaudio.com/threads/step-by-step-tutorial-cheap-40-midi-bluetooth-trs-footswitch-for-fractal-m-vave-chocolate.186861/) — Walkthrough of using the Chocolate with a Fractal unit.
- [MIDI "Chocolate" controller with the MOD Dwarf (MOD Audio Forum)](https://forum.mod.audio/t/midi-chocolate-controller-with-the-mod-dwarf-an-introduction/7003) — Introduction to controlling a MOD Dwarf with the Chocolate.
- [M-Vave/Cuvave Chocolate and Chocolate Plus for MIDI control (V-Guitar Forums)](https://www.vguitarforums.com/smf/index.php?topic=38822.0) — Discussion of both models for MIDI control.
- [M-VAVE Chocolate Plus (V-Guitar Forums)](https://www.vguitarforums.com/smf/index.php?topic=37596.0) — Thread on the Chocolate Plus.
- [M-VAVE Chocolate BT Wireless MIDI Controller (Bome Forum)](https://forum.bome.com/t/m-vave-chocolate-bt-wireless-midi-controller-4-footswitch/6386) — Using the Chocolate with Bome MIDI Translator.
- [Raspberry Pi as MIDI host for a Bluetooth MIDI controller (Gist)](https://gist.github.com/pthrrr/7e6d40f720b1a1ebd9618dc95c08bc65) — Making a Bluetooth MIDI controller such as the Chocolate drive a USB MIDI device through a Raspberry Pi.
- [GP-5 Bridge to M-Vave Chocolate](https://marclloyd0207-dev.github.io/gp5-bridge/) — Web page that passes the Chocolate's switch presses to a Valeton GP-5 over Bluetooth or USB while it stays open on a phone or computer ([source](https://github.com/marclloyd0207-dev/gp5-bridge), one HTML file, no licence). **AI-assisted** (commit history includes Claude co-authored commits).
- [Chocolate Live Looper](https://github.com/C0nstvntinZ/Chocolate-Live-Looper) — Ableton Live control surface for the Chocolate Plus (Russian docs): two pedal groups for clip launching and the Looper, with a CubeSuite profile and a test set. The author says importing the profile and playback in Live still need checking on hardware. Free for musicians; selling the script or presets needs permission.

## Notes

- Always back up your configuration and use the official firmware updater (SincoOTA) when updating; the Chocolate and Chocolate Plus use different firmware (FootCtrl and FootCtrl Plus).
- Community editors target the Chocolate Plus; check model compatibility before writing to an original Chocolate.
- Some manual mirrors are text conversions of the original PDF; rely on the official download page for exact button mappings and current versions.

## Contributing

Pull requests are welcome. Include the tested device, firmware version, operating system, and a short description of the resource.
