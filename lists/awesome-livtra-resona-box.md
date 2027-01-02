# Awesome LIVTRA RESONA BOX

> A curated list of official and community resources for the LIVTRA RESONA BOX open amp and cab pedal: SDK, Sound Modules and Box Apps. For the rest of the range see the [LIVTRA list](awesome-livtra.md); for NANOCORE, MOSAIC and TPE-S10, their [own list](awesome-livtra-nanocore.md).

## Contents

- [Official](#official)
- [Sound Modules and Apps](#sound-modules-and-apps)
- [Community and Reviews](#community-and-reviews)
- [Videos](#videos)

## Official

- [LIVTRA RESONA BOX](https://livtramusic.com/products/resona-box) — Open amp and cab pedal (marked New): five blocks in any order (Gate, Comp, Resona, NAM A2 Lite, Cab), 50 presets, 30 slots each for tones, NAM models and IRs, a 320 × 172 colour screen with two push knobs, 48 kHz USB audio with loopback, Bluetooth audio. Install Sound Modules from the browser, swap the Apps that drive the screen and knobs, or write your own in Creator Lab (C++ SDK); the factory App is always one click away.
- [Creator Lab](https://livtramusic.com/creator-lab) — Official hub for the RESONA BOX: browse community Sound Modules (effects) and Apps (screen and knob replacements) and install them to the pedal from Chrome or Edge over USB-C, or make your own in the Creator Lab desktop app.
- [resona-sdk](https://github.com/LIVTRA-Audio/resona-sdk) — GPL-3.0 Resona SDK from the same `LIVTRA-Audio` GitHub organization: build your own effects (`.rpk`) and whole Apps for the Resona Box in C or C++ with Creator Lab, try them in its Simulator and install over USB. The Box's own firmware, built-in effects (Gate, Comp, Resona, NAM, Cab) and models are not part of the SDK. The repository has an `AGENTS.md` and agent guides, so it is written with AI coding assistants in mind.
- [LIVTRA downloads](https://livtramusic.com/downloads) — Official download center: firmware, manuals and release notes (select RESONA BOX), and Creator Lab.

## Sound Modules and Apps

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
- **isamutheguitar's Resona Box effects** — GPL-3.0 effects for the Resona Box, each a DSP Sound Module plus a companion Box App with MIDI CC control, built from source with Creator Lab (`resona-lab`, SDK Platform API 1); no releases:
  - [ITG Aurora Delay](https://github.com/isamutheguitar/Resona-ITG-Aurora-Delay) — Pitch-shift delay with the shifter inside the feedback loop (cascading octave climbs and shimmer tails).
  - [ITG Whammy](https://github.com/isamutheguitar/Resona-ITG-Whammy) — Low-latency monophonic pitch bend and dive bomb, ±1 or ±2 octaves.
  - [ITG Harmonizer](https://github.com/isamutheguitar/Resona-ITG-Harmonizer) — Diatonic harmonizer in four scales with 32 preset slots and a web preset editor.
  - [ITG Drop](https://github.com/isamutheguitar/Resona-ITG-Drop) — Low-latency polyphonic drop tuning, with an algorithm spec PDF.
  - [ITG Chaos Freeze](https://github.com/isamutheguitar/Resona-ITG-Chaos-Freeze) — Polyphonic spectral-freeze sustainer with granular pad and destroy modes.
  - [ITG Strobo Tuner](https://github.com/isamutheguitar/Resona-ITG-Strobo-Tuner) — Strobe tuner claimed accurate to ±0.1 cent, with a Peterson-style negative LCD and six offset presets.
  - [ITG Feedbacker](https://github.com/isamutheguitar/Resona-ITG-Feedbacker) — Acoustic feedback generator and multi-harmonic resonator: zero-latency dry path, pitch and harmonic tracker, eight harmonic modes (SUB to BLOOM), `LATCH`/`FREEZE` and an EBow-style swell mode.
  - [ITG BombDrop](https://github.com/isamutheguitar/Resona-ITG-BOMBDROP) — Polyphonic drop tuning plus a -24 semitone dive bomb: a sound module and a companion Box App, built from source with Creator Lab.
- [TOiRE-76_Resona](https://github.com/KianaMirayi/TOiRE-76_Resona) — GPL-3.0 1176-style FET compressor and limiter for the Resona Box (Chinese and English README), ported from the author's TOiRE-76 VST3 plugin: 4× oversampled grey-box model, attack and release steps, ratios up to all-buttons mode, parallel MIX and a live gain-reduction VU meter on a single page. No release: build with the Resona SDK. AI-assisted (`CLAUDE.md`, `AGENTS.md`).
- [TOiRE-2A](https://github.com/KianaMirayi/TOiRE-2A-Resona) — GPL-3.0 LA-2A-style optical compressor for the Resona Box by the author of TOiRE-76: Peak Reduction, Gain, input trim and bypass, with a gain-reduction meter. Source only: no README and no release, so you build it yourself.
- [TOiRE-TuneBoost](https://github.com/KianaMirayi/TOiRE-TuneBoost-Resona) — GPL-3.0 two-page algorithm pack for the Resona Box (Chinese and English README), by the author of TOiRE-76: a full-screen chromatic tuner and a three-voice clean boost, switched with SELECTOR (the tuner engine is bypassed on the boost page), both with bit-identical dry passthrough and click-free 10 ms transitions. No release. **AI-assisted** (`CLAUDE.md` and `AGENTS.md` in the repository).
- [Glottis](https://github.com/itoulee/resona-glottis) — GPL-3.0-or-later (stated in the README; the repository has no LICENSE file) mono Algorithm effect for the Resona Box: a physical vocal tract (source-filter, not a neural model) where the input's pitch drives a glottal buzz or the input itself, talkbox-style, through five formants (vowels A E I O U, `GENDER` tract length) with a `LINK` option that moves the formants with pitch shift. The release ships `glottis-resona.zip`; it takes the whole effect slot, so do not stack it with NAM.
- [TOiRE-FADE](https://github.com/KianaMirayi/TOiRE-FADE) — MIT Resona Box App (Chinese and English README) that turns the Box into a Mackie Control (MCU) and PreSonus FaderPort 8 controller for a DAW: 14-bit fader, transport, rewind and loop, solo and mute, with a `FINE` 0.1 dB mode and level sync over SysEx. The README lists Studio One / Fender Studio Pro (native FaderPort 8 mode) and Cubase 12-14 (with the bundled `.midiremote`) as tested hosts, plus standard MCU hosts. The release ships the `.rpk`. **AI-assisted** (`CLAUDE.md` and `AGENTS.md` in the repository).
- [AC Sim](https://github.com/vardelean/resona-ac-sim) — GPL-3.0 acoustic-guitar simulator for an electric with magnetic pickups: a Sound Module with three modelled bodies, limiter, chorus and reverb, an optional Box App with eight presets and MIDI, and a [web editor](https://vardelean.github.io/resona-ac-sim/). No release. **AI-assisted** (commit history includes Claude co-authored commits).
- [Multiverb](https://github.com/vardelean/resona-multiverb) — GPL-3.0 reverb Sound Module for the Resona Box with fourteen modes (plates, rooms, halls, spring, cloud, shimmer) and a companion Box App that turns it into a dedicated reverb pedal. No release: build it with Creator Lab (`resona-lab`). **AI-assisted** (commit history includes Claude co-authored commits).
- **RBOX95** — Resona Box App by asibal, based on the factory chain SDK code: an effect chain of up to eight slots mixing the five factory engines (Gate, Comp, Resona, NAM, Cab) with RPK effects from Creator Lab, 12 presets with five gapless scenes each, MIDI control over USB and Bluetooth, a USB wet+dry channel, solo-effect mode and about 5 ms of system latency; the README says one chain can run Resona Capture, NAM A2 Lite Native and an IR cab together and that four optional "Micro" effects (Delay, Reverb, EQ, Gain) keep CPU use low. A Web Manager page saves effect IDs, backs up and restores your data. The repository has no licence file and no GitHub release, and the README does not say how to get the app onto the device, so check with the author before relying on it. **AI-assisted** (the repo has a `CLAUDE.md`).
  - [Site](https://asibal.github.io/rbox95/) — Project page.
  - [Web Manager](https://asibal.github.io/rbox95/web/) — Effect IDs, backup and restore (Web MIDI).
  - [Code](https://github.com/asibal/rbox95) — Source repository.
- [Bass Delight (resona_box_modern)](https://github.com/gbenselum/resona_box_modern) — Resona Box App (the README says GPL-3.0, though the repository has no licence file) that replaces the factory UI with a high-contrast one for the 320×172 screen: a "Bass Delight" splash, a rounded preset card, thin level meters, a single-block carousel for the factory chain (enforced as Gate, Comp, NAM, Amp, Cab), direct control on Knob 2, a 5-band Global EQ screen, and a two-way Global EQ SysEx bridge plus BLE-MIDI preset and bypass sync for external controllers. The README gives the build and install steps (`resona-lab build .` then `resona-lab app install`, or the desktop tool) and does not say how much it was tried on a real Resona Box. No GitHub release (you build the `.rpk` yourself). **AI-assisted** (the repository has a `CLAUDE.md`).
- [GoodMood](https://github.com/Cosmo-K-444/goodmood-resona) — GPL-3.0 micro-looper and ambient wet channel for the Resona Box, as a sound module plus a three-page Box App with MIDI learn: the looper records continuously so LOOPER plays back what you just played, with length, clock-based transposition, tape speeds and reverse, and a wet channel with reverb, delay and freeze. The README says core behaviour was verified on hardware. Build and install with Creator Lab; no release.
- [tapetweakecho](https://github.com/samuelwbaird/tapetweakecho) — Randomised tape loop echo effect for the Resona Box, source only: no README, no licence and no release, so you build it with Creator Lab.
- [ITG PitchBender](https://github.com/isamutheguitar/Resona-ITG-PitchBender) — GPL-3.0 monophonic whammy and dive-bomb module for the Resona Box with a companion Box App: up or down one or two octaves, with virtual pedal sweeps and MIDI CC. Build with Creator Lab; no release.
- [Vibe LX](https://github.com/vardelean/resona-vibe-lx) — GPL-3.0 rotary-speaker (Leslie-style) sound module for the Resona Box with a companion Box App: the rotor speed follows how hard you play, through seven envelope curves. No release, build it with Creator Lab; the README does not say it was tried on a pedal. **AI-assisted** (commit history includes Claude co-authored commits).
- [Vibe Mini](https://github.com/vardelean/resona-vibe-mini) — GPL-3.0 Uni-Vibe-style chorus sound module for the Resona Box by the Vibe LX author: a simulated lamp drives four photocells that set four phase stages. No release; the README does not say it was tried on a pedal. **AI-assisted** (commit history includes Claude co-authored commits).
- **LiteAmp** — GPL-3.0 Resona Box App (Japanese README): a NAM amp simulator with 16 presets, a mobile and web controller, seven bundled NAM models and three IRs, installed from Creator Lab; the README says it was checked on firmware 1.06. No release.
  - [Site](https://ta-sato-nslab.github.io/RESONABOX-LiteAmp/) — Browser control tool (Web MIDI and BLE MIDI).
  - [Code](https://github.com/ta-sato-nslab/RESONABOX-LiteAmp) — Source repository.
- [ResonaBox (jemaeld)](https://github.com/jemaeld/ResonaBox) — GPL-3.0 personal Spanish-language development repository for Resona Box Sound Modules in C++ with the Creator Lab SDK: a trance saw lead (YIN pitch tracking, scoop, glide, filter envelope, delay) and a Faithless-style resonant pluck, both marked "tested on PC" with a host-side WAV render and stability harness. It holds a copy of the SDK docs and the ISAMU the Guitar repositories as submodules. No release, and the README does not say they were tried on a pedal.
- [UnusualFxs](https://github.com/ta-sato-nslab/RESONABOX-UnusualFxs) — GPL-3.0 pack (English and Japanese README) of seven special effects (feedbacker, pitch bend, frequency shifter, glitch freeze, slicer, tape warble, tape stop) plus a tuner. Build and install with Resona Lab; no release.

## Community and Reviews

- altstrument: [RESONA BOX](https://altstrument.org/devices/livtra-resona-box) — Directory pages of third-party firmware and tools.
- [LIVTRA RESONA BOX (VGuitar Forums)](https://www.vguitarforums.com/smf/index.php?topic=40277.0) — Community thread on the Resona Box.

## Videos

- [LIVTRA RESONA BOX: a new device is coming (LIVTRA)](https://www.youtube.com/watch?v=uTe4G21a8B8) — Official announcement video.
- [Resona Box with the RBOX95 app (The Tonio Method)](https://www.youtube.com/watch?v=faUsgQTp_38) — Italian video on the pedal running the RBOX95 multi-effects app.

## Notes

- Always back up presets before updating firmware or importing third-party files.
- Verify exact model and firmware compatibility before using a preset or software package.
- Unofficial mirrors and community resources should be checked against the manufacturer’s documentation.

## Contributing

Pull requests are welcome. Include the tested device, firmware version, operating system, and a short description of the resource.
