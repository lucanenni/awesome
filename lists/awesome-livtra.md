# Awesome LIVTRA

> A curated list of official and community resources for the whole LIVTRA range: the NANOCORE and MOSAIC multi-effects pedals (sharing the ToneCommand and RESONA software), the TPE-S10 multi-effects with looper and drum machine, the RESONA BOX open amp and cab pedal, the VELRIX amp and cab pedal, the AETHER, CORVEN, and ZENITH effects pedals, the NEXFOOT, MidiLink, and FLUX controllers, the SKYTUNER tuner, and the WS15 and WS16 wireless in-ear systems.

## Contents

- [Official](#official)
- [Devices](#devices)
- [Unofficial Editors](#unofficial-editors)
- [Manuals](#manuals)
- [Community and Reviews](#community-and-reviews)
- [Videos](#videos)

## Official

- [LIVTRA downloads](https://livtramusic.com/downloads) — Official download center: ToneCommand Upgrader for Windows and macOS (with support for NANOCORE and MOSAIC firmware 1.12), firmware, manuals, and release notes for the whole range.
- [LIVTRA Music](https://livtramusic.com/) — Official LIVTRA site.
- [LIVTRA products](https://livtramusic.com/products) — Official product index.
- [LIVTRA news](https://livtramusic.com/news) — Official news: the VELRIX firmware and desktop apps added NAM A2 support (June 2026), and updates such as AETHER 1.06, CORVEN 1.05, VELRIX 1.05, and ZENITH 1.05 are announced here.
- [LIVTRA Audio on GitHub](https://github.com/LIVTRA-Audio) — LIVTRA's official GitHub organization, home of the open SDKs and toolkits below (SkyTuner UI, Resona SDK, Nexfoot).
- [skytuner-ui](https://github.com/LIVTRA-Audio/skytuner-ui) — Official SkyTuner UI Toolkit 1.00 from the `LIVTRA-Audio` GitHub organization, linked from the SKYTUNER firmware release notes in the LIVTRA download center (22 October 2026): a Python toolkit and desktop app for building your own **SKYTUNER** theme (backgrounds, note fonts, meters, header and footer rows, startup animation), with previews and upload over USB and several examples. Windows is the tested platform and it expects the latest SKYTUNER firmware from ToneCommand.
- [resona-sdk](https://github.com/LIVTRA-Audio/resona-sdk) — GPL-3.0 Resona SDK from the same `LIVTRA-Audio` GitHub organization: build your own effects (`.rpk`) and whole Apps for the Resona Box in C or C++ with Creator Lab, try them in its Simulator and install over USB. The Box's own firmware, built-in effects (Gate, Comp, Resona, NAM, Cab) and models are not part of the SDK. The repository has an `AGENTS.md` and agent guides, so it is written with AI coding assistants in mind.
- [Nexfoot](https://github.com/LIVTRA-Audio/Nexfoot) — Apache-2.0 community firmware for the **NEXFOOT** MIDI foot controller from the same organization: the firmware (USB and Bluetooth MIDI, presets, display), a widget API for display pages, a Python DAW SDK used by the separate Ableton Live and FL Studio integrations, the ENC control protocol and NanoBridge SysEx API docs, and a build tool that makes `.nexfoot` packages with JieLi's q32s toolchain. Its community updater (via UBOOT, power button held at startup) checks compatibility first, backs up, verifies and ships an approved recovery boot, but **the README says it still needs hardware qualification for general use**. No release: you build the package yourself.
- [RESONA](https://livtramusic.com/resona) — Official tone-capture technology and desktop app that turns NAM A2 captures into LIVTRA's `.ead`/`.eadl` format for the MOSAIC and NANOCORE; LIVTRA says full RESONA is more accurate than the quick "Flash" import done by dragging an A2 file into ToneCommand (vendor claim).
- [Creator Lab](https://livtramusic.com/creator-lab) — Official hub for the RESONA BOX: browse community Sound Modules (effects) and Apps (screen and knob replacements) and install them to the pedal from Chrome or Edge over USB-C, or make your own in the Creator Lab desktop app.
- [LIVTRA Tone Library](https://livtramusic.com/tones) — Official community library of amp and pedal captures for compatible LIVTRA devices (guitar, bass, other), with likes, uploads and a beta program for upcoming firmware.
- [ToneCommand for Android](https://play.google.com/store/apps/details?id=com.livtra.nanocore) — Android companion app for connecting to NANOCORE, editing presets, managing blocks, and importing/exporting bundles.

## Devices

Official product pages for every LIVTRA device.

**Multi-effects**

- [LIVTRA NANOCORE product page](https://livtramusic.com/products/nanocore/content-en.html) — Official product information covering effects, RESONA-ready captures, imports, software, and custom themes.
- [LIVTRA MOSAIC product page](https://livtramusic.com/products/mosaic/content-en.html) — Official page for the MOSAIC mobile multi-effects processor (three metal footswitches, NAM A2 and IR loader), the larger sibling of the NANOCORE that shares its editing software and firmware 1.10 updates.
- [LIVTRA TPE-S10 product page](https://livtramusic.com/products/tpe-s10) — Official page (marked New) for the battery-powered multi-effects for guitar and bass: ten effect blocks in one chain, 128 presets, 80 amp slots for RESONA OMNI profiles and NAM A2 Lite models, 80 IR slots beside 20 cabinets, a two-track looper (five loops of five minutes each, overdub, undo and redo, bar sync) and a drum machine with 40 songs and 40 kits, plus Synth Mode, USB audio and MIDI. The unofficial `nanocore-cli` README also uses the code TPE-S10 for the NANOCORE, so the naming may overlap; the product index lists it separately.

**Amp & cab, delay, reverb, and modulation pedals**

- [LIVTRA RESONA BOX](https://livtramusic.com/products/resona-box) — Open amp and cab pedal (marked New): five blocks in any order (Gate, Comp, Resona, NAM A2 Lite, Cab), 50 presets, 30 slots each for tones, NAM models and IRs, a 320 × 172 colour screen with two push knobs, 48 kHz USB audio with loopback, Bluetooth audio. Install Sound Modules from the browser, swap the Apps that drive the screen and knobs, or write your own in Creator Lab (C++ SDK); the factory App is always one click away.
- [LIVTRA VELRIX](https://livtramusic.com/products/velrix) — Amp and cab pedal: three-band preamp with gain and master, 9 preamps and 9 cabinets that can be freely combined, import of NAM neural amp models and third-party IRs (1024/2048 samples), a built-in FX loop, and a USB-C audio interface.
- [LIVTRA AETHER](https://livtramusic.com/products/aether) — Reverb pedal: nine stereo reverbs (Room, Plate, Hall, Concert Hall, Ambience, Cloud, Spring, Shimmer, Swell), pre-delay, a PARA parameter, infinite hold, DSP or pure-analog bypass, and a USB-C audio interface.
- [LIVTRA CORVEN](https://livtramusic.com/products/corven) — Delay pedal: nine stereo delays (Digital, Tape, BBD, Duck, Smear, Reverse, Ice, Lofi, Mod), Haas widening with ping-pong, tap tempo with freeze, DSP or analog bypass, and a USB-C audio interface.
- [LIVTRA ZENITH](https://livtramusic.com/products/zenith) — Modulation pedal: nine stereo algorithms (Chorus, Synth Chorus, Phaser, Flanger, Tremolo, Vibrato, Rotary, Uni-Vibe, Auto-Wah), two PARA knobs, tap tempo, pure-analog bypass, and a USB-C audio interface.

**Controllers and utilities**

- [LIVTRA NEXFOOT product page](https://livtramusic.com/products/nexfoot/content.html?embed=1&lang=en) — Official page for the dual-mode MIDI controller: four rotating footswitches (press to trigger, turn to adjust), MIDI and PEDAL (bank-based) modes, a color display, USB-C, Bluetooth, USB-A host and 3.5 mm TRS MIDI out, and an expression input; assignments can be edited on the unit or in ToneCommand.
- [LIVTRA MidiLink](https://livtramusic.com/products/midilink/content.html?embed=1&lang=en) — Wireless MIDI transmission system: 2.4 GHz adapters with bidirectional MIDI, under 3 ms latency, about 10 m unobstructed range, and 5-pin DIN, 3.5 mm TRS, and USB connections, with no charging needed.
- [LIVTRA FLUX](https://livtramusic.com/products/flux/content.html?embed=1&lang=en) — Hands-free page turner with two footswitches and seven control modes (page up/down, arrows, and more), Bluetooth and USB connection, and an independent dual-switch TRS output.
- [LIVTRA SKYTUNER product page](https://livtramusic.com/products/skytuner/content.html?embed=1&lang=en) — Official page for the guitar and bass tuner pedal: automatic single-note and polyphonic tuning, a 1.8-inch color display, MON continuous monitoring, true or buffered bypass, support for six- and seven-string guitars and four- and five-string basses (with Drop D, Drop A, and down tunings), and 9 V DC or USB power.

**Wireless in-ear monitoring**

- [LIVTRA WS15](https://livtramusic.com/products/ws15) — 2.4 GHz wireless IEM system with a charging dock, one-to-many stereo transmission, up to 32 hours of total battery life, and up to 30 m line-of-sight range.
- [LIVTRA WS16](https://livtramusic.com/products/ws16) — 5.8 GHz digital wireless IEM system: 24-bit/48 kHz stereo, six switchable channels, receiver charging in the transmitter, latency down to 8.9 ms, and up to 30 m line-of-sight range.

## Unofficial Editors

- **NanoCore Editor** — Unofficial online editor for NANOCORE, verified against real hardware with firmware 1.04 and later.
  - [Site](https://lucanenni.github.io/livtra-nanocore-editor/) — Hosted online editor.
  - [Code](https://github.com/lucanenni/livtra-nanocore-editor) — Source repository.
- **NANOCORE Live + Editor** — Unofficial installable web app that adds a stomp and expression layer to the NANOCORE: real footswitches and expression pedals connect to the browser, which translates their MIDI into NANOCORE CC and SysEx; also a preset editor, a live view, tap tempo and a demo mode without the pedal (Web MIDI or direct Web Bluetooth). No licence declared, no release.
  - [Site](https://nanocore-live.immanuelmundary09.workers.dev/) — Hosted app.
  - [Code](https://github.com/Imman-coder/nanocore-live) — Source repository.
- [nanocore-controller](https://github.com/dvilelaf/nanocore-controller) — Unofficial local control for the NANOCORE: a command-line tool, Python library, and web editor over Bluetooth or USB MIDI, with lossless backup/restore and an audit log of every write; firmware updates are not implemented and the protocol was reverse-engineered from the official ToneCommand app. Writes to the pedal's flash, so keep a backup.
- [NEXFOOT Studio Web](https://github.com/sansam1035-ctrl/nexfoot-studio-web) — Korean-language browser studio ([site](https://sansam1035-ctrl.github.io/nexfoot-studio-web/); Web MIDI) that reads and edits a NEXFOOT over MIDI/SysEx: connection check (PING), reading and exporting settings, PEDAL-mode mapping and an editor for MIDI/PEDAL presets (labelled experimental), gestures and a MIDI monitor. Its page warns that values read are the unit's RAM state, not the saved ones. No README, no licence declared, no release; it writes to the device, so back up first.
- [nexfoot-md400-fw-notes](https://github.com/dizplayy/nexfoot-md400-fw-notes) — Reverse-engineering notes and tools for the NEXFOOT (MD400 platform, JieLi AC632N/BD19): `newfw` image format and cipher, UBOOT SCSI flashing, MIDI router, Ghidra workflow, USB host behaviour and the `a2` companion API used by the ToneCommand software. No firmware images distributed; no licence declared, and flashing is at your own risk.
- [nanocore-cli](https://github.com/Golevka2001/nanocore-cli) — Unofficial Rust command-line tool (documentation in Chinese and English) that drives a NanoCore (TPE-S10) over USB-MIDI: preset switching, the 8 effect modules (on/off, model, parameters), chain order, and reading and writing IR and amp assets, including exporting and importing presets as `.npreset` files.
- **Tonebook** — MIT, Portuguese-language (English version available) browser tool for the NanoCore over Web MIDI (Chrome, Edge or Brave, firmware 1.04 or newer): song-tone presets (Radiohead, Nirvana, Tame Impala and others), live parameter adjustment, naming and saving a preset to the pedal, and AI-generated tones for new songs from a JSON. Independent of LIVTRA; it does not switch the amp or IR (set those on the pedal) and writes only when you confirm Save.
  - [Site](https://patogordo.github.io/Tonebook/) — Live app.
  - [Code](https://github.com/patogordo/Tonebook) — Source repository.
- [LivtraNanocore (Arduino MIDI controller)](https://github.com/Xander-Electronics/LivtraNanocore) — Arduino MIDI controller project for the NANOCORE. Unverified: the repository has no README yet.
- [JimCommanD](https://github.com/3rud1te/JimCommanD) — Independent, experimental Intel-Mac controller for the **MOSAIC**: native CoreMIDI app with a simulator and local libraries, built because the inspected ToneCommand builds shipped only Apple Silicon binaries; NAM/IR uploads and firmware updates are unfinished. Its protocol research may also help with the NANOCORE.
- [NanoCore Desktop Editor](https://github.com/stevecrow74/Livtra-Nanocore-Desktop-Editor) — MIT unofficial Python/Tkinter desktop editor for the **NANOCORE** on Debian, Ubuntu and Raspberry Pi OS: uses MIDI SysEx and control messages over USB to inspect and change presets, effect parameters and global settings, with a self-contained installer script. The README says some preset-name and parameter features need MIDI input support in the pedal firmware. No release.
- [mosaic-tone-lab](https://github.com/ude-ctrl/mosaic-tone-lab) — MIT independent Portuguese-language tone library for the **MOSAIC**: Python scripts that generate importable preset banks (multi-purpose, RHCP, classic/southern rock) from your own native `.npreset` backup, with a versioned catalogue and calibration notes. The README says the banks are still "candidates", not sound-approved, and no backups, AMP/IR models or personal banks are published. No release.
- [t3k-nanocore](https://github.com/Fauxe24/t3k-nanocore) — Browser tool ([site](https://fauxe24.github.io/t3k-nanocore/); Chrome or Edge over USB-C or BLE-MIDI, Bluefy on iPhone) to search TONE3000, convert A2-Lite captures and cabinet IRs to the NANOCORE's formats (a NA2L file with CRC check; IRs resampled to 48 kHz, 1,024 taps) and upload them to any of the 30 AMP and 30 IR slots, with slot renaming and local `.nam`, `.na2l` and `.wav` upload. Requires NANOCORE firmware 1.2 or later and a TONE3000 account for the catalogue. A new repository (December 2026); no licence declared, no release. The README does not say how much it was tested on hardware.
- **re-nanocore (UniVibe)** — Unlicensed reverse-engineering project for the NANOCORE: firmware package decoding, executable analysis, DSP reconstruction and custom effects in modified application firmware. It ships a browser installer that replaces Velvet Vibrato (MOD 10) with UNIVIBE on firmware 1.10, 1.11 and 1.12 only, backs up the OS partition first and offers a restore. Unofficial: it flashes modified firmware, so keep the backup it makes.
  - [Site](https://jcuhnoio.github.io/re-nanocore/) — Browser installer.
  - [Code](https://github.com/jcuhnoio/re-nanocore) — Source repository, tools and findings.
- **Lumen OS** — GPL-3.0 custom firmware UI for the NanoCore that runs on top of the stock 1.2 sound engine: pedal-board home screen, block editor, chain reordering on the pedal, preset backup and restore, and a browser WebUSB flasher that backs up the OS partition first and can restore stock 1.2. Unofficial and experimental, per the README; no release. **AI-assisted** (commit history includes Claude co-authored commits).
  - [Site](https://28spawn.github.io/lumen/) — Project page and browser installer.
  - [Code](https://github.com/28spawn/lumen) — Source repository.
- [nanocore-toolkit](https://github.com/soficis/nanocore-toolkit) — GPL-3.0 tools and reverse-engineered formats (the NA2L amp-model blob, the 31-byte slot-info, SysEx notes), produced while replacing all 30 AMP slots with NAM A2 Lite captures: a CLI that converts `.nam` to the pedal's blob and uploads and verifies over USB MIDI, read-only and flashing WebUSB pages, and a UniVibe patch for firmware 1.2, a build no other public project covers. It writes to the pedal and flashes modified firmware, so back up first.
- [nanohardcore](https://github.com/Plieuw/nanohardcore) — GPL-3.0 Dutch-language effect chain meant as alternative firmware for the NANOCORE: a TR-909 bass drum modelled at component level and calibrated on real units, a Sherman Filterbank-style switched-capacitor filter and a Mackie 1202-VLZ PRO channel, with demos, regression tests and an RV32 build. The beta pre-release (for NANOCORE firmware 1.2) installs from a [browser installer](https://plieuw.github.io/nanohardcore/install/) (desktop Chrome or Edge): after three seconds of stock start-up it replaces the whole effect chain and amp/NAM with its own chain and screen, falls back to the stock chain on CPU overload and keeps the native updater for going back. **Not yet tested on hardware** by the author; back up first. Not affiliated with LIVTRA, Roland, Sherman or Mackie. **AI-assisted** (`CLAUDE.md`, `AGENTS.md`, Claude co-authored commits).
- [PD101 Sound Modules](https://github.com/k2-k3n/pd101-sound-modules) — Chinese-language set of seven independent effect projects for the LIVTRA Resona Box (Touch Wah, Delay, Echo Room, Pixel Crush, Robot Ring, Steel Resonator, Bloom Swell), each with DSP and UI source, a ResonaLab project manifest, an SDK lock file and release notes. No licence is declared.
- **k2-k3n's Resona Box Apps** — Chinese-language Apps with companion audio packs for the Resona Box, each in its own repository with source and a ready `.rpk` (install the audio pack first, then the App); no licence is declared on any of them:
  - [Prism Rack](https://github.com/k2-k3n/prism-rack) — Scene-switchable modular guitar rack with Drive, Echo, Gate and Trim.
  - [Night Rider](https://github.com/k2-k3n/night-rider) — Hold the lower knob to speed a motorbike while the guitar pitch slides to a set interval.
  - [Mutation](https://github.com/k2-k3n/mutation) — Generates two guitar tones, morphs between them and saves favourites.
  - [Time Loom](https://github.com/k2-k3n/time-loom) — Captures the last phrase, repeats it in rhythm and lets it scatter on release.
  - [Gravity](https://github.com/k2-k3n/gravity) — Guitar excites key-tuned resonances; FLOAT sets how long the tail lasts.
  - [Ghost Note](https://github.com/k2-k3n/ghost-note) — Adds a ghost voice and dark reverb that follow the guitar pitch.
  - [Hype Dial](https://github.com/k2-k3n/hype-dial) — Two encoders control electronic rhythm layers, genre, Build, Drop and Stutter.
  - [Creature](https://github.com/k2-k3n/creature) — An on-screen creature opens its mouth with the wah pedal, with adjustable Growl.
  - [Lucky Tone](https://github.com/k2-k3n/lucky-tone) — A slot machine randomly combines a three-effect chain.
  - [Meow Box](https://github.com/k2-k3n/meow-box) — A cat on screen meows at the pitch of each string and grows into a lion as you turn the knob.
  - [Aquarium](https://github.com/k2-k3n/aquarium) — Underwater filter, resonance and echo with a submarine and seascape reacting to the controls.
  - [Robo Voice](https://github.com/k2-k3n/robo-voice) — Turns playing into a fixed-pitch robot voice with vowel, metal and distortion options.
  - [Storm Cloud](https://github.com/k2-k3n/storm-cloud) — Playing dynamics drive rain, wind, thunder and spatial reverb.
  - [CarLoop (1oopsX3)](https://github.com/k2-k3n/carloop) — Four-track playing and recording tool (the 1oopsX3 App) with track editing and a bundled library; the optional 1oopsBoons companion lets a NEXFOOT switch and play the four groups. This one ships the install package as a `.rab` file instead of source, and the README is in Traditional Chinese.
  - [1oopsBoons](https://github.com/k2-k3n/1oopsboons) — Traditional-Chinese-language community controller firmware for the NEXFOOT (`.nexfoot` in the releases, with licence and notice files; based on the upstream NEXFOOT open firmware): the four knobs each hold an A–D slot, FN short-press switches between drums, bass, chords and lead groups, and paired with CarLoop on a Resona Box over BT MIDI or USB MIDI the NEXFOOT plays and picks sounds while the Resona Box records and loops, showing PLAY and PAUSE. It installs with the NEXFOOT community updater via UBOOT after a compatibility pre-check, which the README says to run first. The repository has no licence file of its own; the README says the upstream licence and notices ship in the release.
- **isamutheguitar's Resona Box effects** — GPL-3.0 effects for the Resona Box, each a DSP Sound Module plus a companion Box App with MIDI CC control, built from source with Creator Lab (`resona-lab`, SDK Platform API 1); no releases:
  - [ITG Aurora Delay](https://github.com/isamutheguitar/Resona-ITG-Aurora-Delay) — Pitch-shift delay with the shifter inside the feedback loop (cascading octave climbs and shimmer tails).
  - [ITG Whammy](https://github.com/isamutheguitar/Resona-ITG-Whammy) — Low-latency monophonic pitch bend and dive bomb, ±1 or ±2 octaves.
  - [ITG Harmonizer](https://github.com/isamutheguitar/Resona-ITG-Harmonizer) — Diatonic harmonizer in four scales with 32 preset slots and a web preset editor.
  - [ITG Drop](https://github.com/isamutheguitar/Resona-ITG-Drop) — Low-latency polyphonic drop tuning, with an algorithm spec PDF.
  - [ITG Chaos Freeze](https://github.com/isamutheguitar/Resona-ITG-Chaos-Freeze) — Polyphonic spectral-freeze sustainer with granular pad and destroy modes.
  - [ITG Strobo Tuner](https://github.com/isamutheguitar/Resona-ITG-Strobo-Tuner) — Strobe tuner claimed accurate to ±0.1 cent, with a Peterson-style negative LCD and six offset presets.
  - [ITG Feedbacker](https://github.com/isamutheguitar/Resona-ITG-Feedbacker) — Acoustic feedback generator and multi-harmonic resonator: zero-latency dry path, pitch and harmonic tracker, eight harmonic modes (SUB to BLOOM), `LATCH`/`FREEZE` and an EBow-style swell mode.
- [TOiRE-76_Resona](https://github.com/KianaMirayi/TOiRE-76_Resona) — GPL-3.0 1176-style FET compressor and limiter for the Resona Box (Chinese and English README), ported from the author's TOiRE-76 VST3 plugin: 4× oversampled grey-box model, attack and release steps, ratios up to all-buttons mode, parallel MIX and a live gain-reduction VU meter on a single page. No release: build with the Resona SDK. AI-assisted (`CLAUDE.md`, `AGENTS.md`).
- [TOiRE-2A](https://github.com/KianaMirayi/TOiRE-2A-Resona) — GPL-3.0 LA-2A-style optical compressor for the Resona Box by the author of TOiRE-76: Peak Reduction, Gain, input trim and bypass, with a gain-reduction meter. Source only: no README and no release, so you build it yourself.
- [TOiRE-TuneBoost](https://github.com/KianaMirayi/TOiRE-TuneBoost-Resona) — GPL-3.0 two-page algorithm pack for the Resona Box (Chinese and English README), by the author of TOiRE-76: a full-screen chromatic tuner and a three-voice clean boost, switched with SELECTOR (the tuner engine is bypassed on the boost page), both with bit-identical dry passthrough and click-free 10 ms transitions. No release. **AI-assisted** (`CLAUDE.md` and `AGENTS.md` in the repository).
- [Glottis](https://github.com/itoulee/resona-glottis) — GPL-3.0-or-later (stated in the README; the repository has no LICENSE file) mono Algorithm effect for the Resona Box: a physical vocal tract (source-filter, not a neural model) where the input's pitch drives a glottal buzz or the input itself, talkbox-style, through five formants (vowels A E I O U, `GENDER` tract length) with a `LINK` option that moves the formants with pitch shift. The release ships `glottis-resona.zip`; it takes the whole effect slot, so do not stack it with NAM.
- [TOiRE-FADE](https://github.com/KianaMirayi/TOiRE-FADE) — MIT Resona Box App (Chinese and English README) that turns the Box into a Mackie Control (MCU) and PreSonus FaderPort 8 controller for a DAW: 14-bit fader, transport, rewind and loop, solo and mute, with a `FINE` 0.1 dB mode and level sync over SysEx. The README lists Studio One / Fender Studio Pro (native FaderPort 8 mode) and Cubase 12-14 (with the bundled `.midiremote`) as tested hosts, plus standard MCU hosts. The release ships the `.rpk`. **AI-assisted** (`CLAUDE.md` and `AGENTS.md` in the repository).
- **RBOX95** — Resona Box App by asibal, based on the factory chain SDK code: an effect chain of up to eight slots mixing the five factory engines (Gate, Comp, Resona, NAM, Cab) with RPK effects from Creator Lab, 12 presets with five gapless scenes each, MIDI control over USB and Bluetooth, a USB wet+dry channel, solo-effect mode and about 5 ms of system latency; the README says one chain can run Resona Capture, NAM A2 Lite Native and an IR cab together and that four optional "Micro" effects (Delay, Reverb, EQ, Gain) keep CPU use low. A Web Manager page saves effect IDs, backs up and restores your data. The repository has no licence file and no GitHub release, and the README does not say how to get the app onto the device, so check with the author before relying on it. **AI-assisted** (the repo has a `CLAUDE.md`).
  - [Site](https://asibal.github.io/rbox95/) — Project page.
  - [Web Manager](https://asibal.github.io/rbox95/web/) — Effect IDs, backup and restore (Web MIDI).
  - [Code](https://github.com/asibal/rbox95) — Source repository.
- [Bass Delight (resona_box_modern)](https://github.com/gbenselum/resona_box_modern) — Resona Box App (the README says GPL-3.0, though the repository has no licence file) that replaces the factory UI with a high-contrast one for the 320×172 screen: a "Bass Delight" splash, a rounded preset card, thin level meters, a single-block carousel for the factory chain (enforced as Gate, Comp, NAM, Amp, Cab), direct control on Knob 2, a 5-band Global EQ screen, and a two-way Global EQ SysEx bridge plus BLE-MIDI preset and bypass sync for external controllers. The README gives the build and install steps (`resona-lab build .` then `resona-lab app install`, or the desktop tool) and does not say how much it was tried on a real Resona Box. No GitHub release (you build the `.rpk` yourself). **AI-assisted** (the repository has a `CLAUDE.md`).
- [GoodMood](https://github.com/Cosmo-K-444/goodmood-resona) — GPL-3.0 micro-looper and ambient wet channel for the Resona Box, as a sound module plus a three-page Box App with MIDI learn: the looper records continuously so LOOPER plays back what you just played, with length, clock-based transposition, tape speeds and reverse, and a wet channel with reverb, delay and freeze. The README says core behaviour was verified on hardware. Build and install with Creator Lab; no release.
- [ITG PitchBender](https://github.com/isamutheguitar/Resona-ITG-PitchBender) — GPL-3.0 monophonic whammy and dive-bomb module for the Resona Box with a companion Box App: up or down one or two octaves, with virtual pedal sweeps and MIDI CC. Build with Creator Lab; no release.
- [Vibe LX](https://github.com/vardelean/resona-vibe-lx) — GPL-3.0 rotary-speaker (Leslie-style) sound module for the Resona Box with a companion Box App: the rotor speed follows how hard you play, through seven envelope curves. No release, build it with Creator Lab; the README does not say it was tried on a pedal. **AI-assisted** (commit history includes Claude co-authored commits).
- [Vibe Mini](https://github.com/vardelean/resona-vibe-mini) — GPL-3.0 Uni-Vibe-style chorus sound module for the Resona Box by the Vibe LX author: a simulated lamp drives four photocells that set four phase stages. No release; the README does not say it was tried on a pedal. **AI-assisted** (commit history includes Claude co-authored commits).
- **LiteAmp** — GPL-3.0 Resona Box App (Japanese README): a NAM amp simulator with 16 presets, a mobile and web controller, seven bundled NAM models and three IRs, installed from Creator Lab; the README says it was checked on firmware 1.06. No release.
  - [Site](https://ta-sato-nslab.github.io/RESONABOX-LiteAmp/) — Browser control tool (Web MIDI and BLE MIDI).
  - [Code](https://github.com/ta-sato-nslab/RESONABOX-LiteAmp) — Source repository.
- [ResonaBox (jemaeld)](https://github.com/jemaeld/ResonaBox) — GPL-3.0 personal Spanish-language development repository for Resona Box Sound Modules in C++ with the Creator Lab SDK: a trance saw lead (YIN pitch tracking, scoop, glide, filter envelope, delay) and a Faithless-style resonant pluck, both marked "tested on PC" with a host-side WAV render and stability harness. It holds a copy of the SDK docs and the ISAMU the Guitar repositories as submodules. No release, and the README does not say they were tried on a pedal.
- **audio-events-midi** — Web app (installable PWA) that plays backing-track audio files and fires MIDI events at set points over BLE or USB, mainly to switch presets during a song. It supports the NANOCORE (padded preset numbers 01-64) alongside other multi-effects, and can drive several devices at once; the author notes that USB + BLE and SysEx combinations have had little testing.
  - [Site](https://hnikolov.github.io/audio-events-midi/) — Hosted web app.
  - [Code](https://github.com/hnikolov/audio-events-midi) — Source repository.

## Manuals

- [NANOCORE user manual](https://ae-pic-a1.aliexpress-media.com/kf/Sf935a7af6cb64376869faa22e0bdc334i.pdf) — User manual mirror covering editing, saving tones, connections, and USB-C recording.

## Community and Reviews

- [LIVTRA MOSAIC (VGuitar Forums)](https://www.vguitarforums.com/smf/index.php?topic=40257.0) — Community thread with the firmware 1.10 release notes (new Gate release, Auto Gate sensitivity and release, Motion Wah on FX2, new MOD effects, click fixes) and notes on converting NAM A2 files through RESONA or ToneCommand; it also lists a 1.11 section that could not be confirmed on the official downloads page.
- [Livtra Velrix – new NAM / IR pedal (VGuitar Forums)](https://www.vguitarforums.com/smf/index.php?topic=39838.0) — Thread on the sibling VELRIX pedal that shares the software ecosystem.
- [Broke Beats pt1: A £37 Interface & Multi FX (SonicState)](https://sonicstate.com/news/2026/09/16/broke-beats-synth-hardware-on-a-shoestring/) — Short budget write-up (16 September 2026) of the NanoCore (30 amp slots that load RESONA captures, 30 cabinet slots with third-party IR import, delay, modulation and reverb); not a full review.
- [Livtra Aether Reverb (VGuitar Forums)](https://www.vguitarforums.com/smf/index.php?topic=39965.0) — Thread on the AETHER reverb and its infinite-hold feature.
- [LIVTRA NANOCORE (VGuitar Forums)](https://www.vguitarforums.com/smf/index.php?topic=39964.0) — Community thread on the NANOCORE.
- [Aether by Livtra (rockboard PedalPedia)](https://www.rockboard.de/en/pedalPedia/Livtra/Aether/8578186665/) and [Livtra Aether specs (Stompbox Garden)](https://www.stompboxgarden.com/gear/pedal/17841/livtra-aether) — Spec sheets for the AETHER.
- [LIVTRA NEXFOOT MIDI Controller 2-in-1 Dual Mode Pedal (VGuitar Forums)](https://www.vguitarforums.com/smf/index.php?topic=40241.0) — Community thread on the NEXFOOT.
- [LIVTRA SKYTUNER – Poly Tuner / Oscilloscope / Spectrum Analyser (VGuitar Forums)](https://www.vguitarforums.com/smf/index.php?topic=40242.0) — Community thread on the SKYTUNER; the poster reports that its manual describes spectrum analyzer and oscilloscope views (unverified, no review yet).
- [NexFoot by Livtra (rockboard PedalPedia)](https://www.rockboard.de/en/pedalPedia/Livtra/NexFoot/8754633219/) — Spec sheet for the NEXFOOT.
- [Livtra Mosaic specs (Stompbox Garden)](https://www.stompboxgarden.com/gear/pedal/17848/livtra-mosaic) — Spec sheet: headphone output, Bluetooth audio and MIDI, mobile and desktop editing, built-in battery.
- [altstrument](https://altstrument.org/) — Directory of custom firmware and tools for music hardware, including LIVTRA devices.

## Videos

- [Free NANOCORE tones video](https://www.youtube.com/watch?v=f8z6Z2T2w28) — Video offering four free NANOCORE tones—clean, chorus, crunch, and solo—with download links in the description.
- [NANOCORE review and ToneCommand walkthrough](https://www.youtube.com/watch?v=hIfY65IPULc) — Portuguese review covering ToneCommand, EQ, audio separation, drum loops, capture downloads, themes, and firmware updates.
- [Pocket review Livtra Mosaic (Caverna Guitars)](https://www.youtube.com/watch?v=cVF9JxpcvfQ) — Hands-on pocket review of the MOSAIC.
- [A $60 Quad Cortex? Livtra Mosaic (Vito Astone Music)](https://www.youtube.com/watch?v=pR2kzWjjq5g) — Review and demo of the MOSAIC.
- [MOSAIC working-musician review (note.com)](https://note.com/arai_shoma/n/ne97b8dded8a4) — Written review of the MOSAIC finding its Stomp Mode smooth and usable live, with some reservations about the tuner.
- [Mosaic by Livtra (rockboard PedalPedia)](https://www.rockboard.de/en/pedalPedia/Livtra/Mosaic/8632704377/) — Spec sheet: three metal footswitches, color TFT display, wireless mobile and desktop editing.
- [Livtra Mosaic – Revisión y Test (Daniel Carreto)](https://www.youtube.com/watch?v=jcgCXHJnyzM) — Spanish-language review and test of the MOSAIC.
- [Livtra Mosaic – Tutorial de actualización de firmware (Daniel Carreto)](https://www.youtube.com/watch?v=IAzHk2ILXdU) — Spanish-language walkthrough of updating the MOSAIC firmware.
- [Livtra Corven & Aether (Riffs & Rig)](https://www.youtube.com/watch?v=U2b30Jm7Lvk) — Demo of the CORVEN delay and AETHER reverb together; the same channel's [Brazilian-Portuguese version](https://www.youtube.com/watch?v=jrY1z46dU6g) covers the pair too.
- [Budget Livtra Audio stereo reverb pedal, first impressions (David Greer)](https://www.youtube.com/watch?v=IG6SBNEgHYc) and [Fuzz into held reverb demo (David Greer)](https://www.youtube.com/watch?v=QPW9XNaRmeA) — First impressions of the AETHER and a demo of its hold function.

## Notes

- Independent material is thin for the newer devices (NEXFOOT, SKYTUNER, CORVEN, ZENITH, FLUX, MidiLink, WS15, WS16): mostly official pages and a few forum threads and videos. For the NEXFOOT and SKYTUNER: apart from the official skytuner-ui theme toolkit, LIVTRA's own Nexfoot community firmware and SDK, and the NEXFOOT reverse-engineering notes, no independent editors, firmware projects, or reviews were found, so the entries above are mostly the official pages and early forum threads.
- Always back up presets before updating firmware or importing third-party files.
- Verify exact model and firmware compatibility before using a preset or software package.
- Unofficial mirrors and community resources should be checked against the manufacturer’s documentation.

## Contributing

Pull requests are welcome. Include the tested device, firmware version, operating system, and a short description of the resource.
