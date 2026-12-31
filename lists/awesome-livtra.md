# Awesome LIVTRA

> A curated list of official and community resources for the LIVTRA range. The NANOCORE, MOSAIC and TPE-S10 multi-effects and the RESONA BOX have their own lists; this page covers the common official resources, the VELRIX amp and cab pedal, the AETHER, CORVEN and ZENITH effects pedals, the NEXFOOT, MidiLink and FLUX controllers, the SKYTUNER tuner and the WS15 and WS16 wireless in-ear systems.

## Contents

- [Device Lists](#device-lists)
- [Official](#official)
- [Devices](#devices)
- [NEXFOOT and SKYTUNER Tools](#nexfoot-and-skytuner-tools)
- [Manuals](#manuals)
- [Community and Reviews](#community-and-reviews)
- [Videos](#videos)

## Device Lists

- [NANOCORE, MOSAIC and TPE-S10](awesome-livtra-nanocore.md) — Multi-effects: editors, tools, custom firmware, manuals and reviews.
- [RESONA BOX](awesome-livtra-resona-box.md) — SDK, Sound Modules and Box Apps.

## Official

- [LIVTRA Music](https://livtramusic.com/) — Official LIVTRA site.
- [LIVTRA products](https://livtramusic.com/products) — Official product index.
- [LIVTRA news](https://livtramusic.com/news) — Official news: the VELRIX firmware and desktop apps added NAM A2 support (June 2026), and updates such as AETHER 1.06, CORVEN 1.05, VELRIX 1.05, and ZENITH 1.05 are announced here.
- [LIVTRA Audio on GitHub](https://github.com/LIVTRA-Audio) — LIVTRA's official GitHub organization, home of the open SDKs and toolkits below (SkyTuner UI, Resona SDK, Nexfoot).
- [LIVTRA downloads](https://livtramusic.com/downloads) — Official download center: software, firmware, manuals and release notes for the whole range.

## Devices

**Amp & cab, delay, reverb, and modulation pedals**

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

## NEXFOOT and SKYTUNER Tools

- [Nexfoot](https://github.com/LIVTRA-Audio/Nexfoot) — Apache-2.0 community firmware for the **NEXFOOT** MIDI foot controller from the same organization: the firmware (USB and Bluetooth MIDI, presets, display), a widget API for display pages, a Python DAW SDK used by the separate Ableton Live and FL Studio integrations, the ENC control protocol and NanoBridge SysEx API docs, and a build tool that makes `.nexfoot` packages with JieLi's q32s toolchain. Its community updater (via UBOOT, power button held at startup) checks compatibility first, backs up, verifies and ships an approved recovery boot, but **the README says it still needs hardware qualification for general use**. No release: you build the package yourself.
- [NEXFOOT Studio Web](https://github.com/sansam1035-ctrl/nexfoot-studio-web) — Korean-language browser studio ([site](https://sansam1035-ctrl.github.io/nexfoot-studio-web/); Web MIDI) that reads and edits a NEXFOOT over MIDI/SysEx: connection check (PING), reading and exporting settings, PEDAL-mode mapping and an editor for MIDI/PEDAL presets (labelled experimental), gestures and a MIDI monitor. Its page warns that values read are the unit's RAM state, not the saved ones. No README, no licence declared, no release; it writes to the device, so back up first.
- [nexfoot-md400-fw-notes](https://github.com/dizplayy/nexfoot-md400-fw-notes) — Reverse-engineering notes and tools for the NEXFOOT (MD400 platform, JieLi AC632N/BD19): `newfw` image format and cipher, UBOOT SCSI flashing, MIDI router, Ghidra workflow, USB host behaviour and the `a2` companion API used by the ToneCommand software. No firmware images distributed; no licence declared, and flashing is at your own risk.
- [1oopsBoons](https://github.com/k2-k3n/1oopsboons) — Traditional-Chinese-language community controller firmware for the NEXFOOT (`.nexfoot` in the releases, with licence and notice files; based on the upstream NEXFOOT open firmware): the four knobs each hold an A–D slot, FN short-press switches between drums, bass, chords and lead groups, and paired with CarLoop on a Resona Box over BT MIDI or USB MIDI the NEXFOOT plays and picks sounds while the Resona Box records and loops, showing PLAY and PAUSE. It installs with the NEXFOOT community updater via UBOOT after a compatibility pre-check, which the README says to run first. The repository has no licence file of its own; the README says the upstream licence and notices ship in the release.
- [CherryPi](https://github.com/stanleygurvich/nexfootcherrypi_cfw) — Free custom firmware for the **NEXFOOT** by Emerald Moon Labs, a modified version of LIVTRA's Apache-2.0 Nexfoot firmware, that keeps the stock features and adds extras such as a bassline generator, with a Windows flasher that offers a backup and saves an undo file, and a [web editor](https://stanleygurvich.github.io/NexfootCFW/) with Bluetooth support and an emulator. Flashing custom firmware is at your own risk. **AI-assisted** (commit history includes Claude co-authored commits).
- [NEXFOOT MMP](https://github.com/Swampguitargear/NEXFOOT_MMP) — Unofficial Apache-2.0 firmware, based on LIVTRA's Nexfoot firmware, that lets a **NEXFOOT** drive a Fender Mustang Micro Plus headphone amp over Bluetooth with no phone or computer: effects on/off, presets, four favourites, tap tempo, tone knobs and tuner mute, with the preset name on the pedal's screen. The README says it is confirmed working on one real pedal and amp; install at your own risk. No GitHub release: the [update page](https://swampguitargear.github.io/NEXFOOT_MMP/) offers a Windows updater or the firmware file. **AI-assisted** (commit history includes Claude co-authored commits).
- [NEXFOOT 8-Step Controller](https://github.com/Swamp82/NEXFOOT_8StepController) — Unofficial Apache-2.0 firmware, based on LIVTRA's Nexfoot firmware and NEXFOOT MMP, that turns a **NEXFOOT** into a MIDI preset remote for the Electro-Harmonix 8-Step Program (TRS type A cable), with rate, glide, depth and step control. The README says preset control is confirmed on a real unit but the control screens are not; install at your own risk. No GitHub release: the [update page](https://swamp82.github.io/NEXFOOT_8StepController/) offers a Windows updater or the firmware file. **AI-assisted** (commit history includes Claude co-authored commits).
- [NEXFOOT Loop 508](https://github.com/Swampguitargear/NEXFOOT_Loop508) — Unofficial Apache-2.0 firmware, based on LIVTRA's Nexfoot firmware, that turns a **NEXFOOT** into the USB foot controller of the Loop 508 looper app on a PC: record, play, overdub, stop and clear on four or eight tracks, with loop position on the rings; the normal Nexfoot modes stay reachable. A Windows updater in the releases saves a full backup first. The README calls it a first version **tested on a PC only, not yet on a real pedal**; install at your own risk. **AI-assisted** (commit history includes Claude co-authored commits).
- [MIDI Patch Studio](https://epo8541.github.io/midi-patch-studio/) — Browser patcher (Japanese interface) that builds footswitch banks and writes them over SysEx to a Chocolate Plus (Advanced Custom mode) or a NEXFOOT with community firmware, with presets for a few effects units, JSON import/export and a demo mode. No licence declared, no release and no hardware test stated; back up first. [Source](https://github.com/epo8541/midi-patch-studio).
- [skytuner-ui](https://github.com/LIVTRA-Audio/skytuner-ui) — Official SkyTuner UI Toolkit 1.00 from the `LIVTRA-Audio` GitHub organization, linked from the SKYTUNER firmware release notes in the LIVTRA download center (22 October 2026): a Python toolkit and desktop app for building your own **SKYTUNER** theme (backgrounds, note fonts, meters, header and footer rows, startup animation), with previews and upload over USB and several examples. Windows is the tested platform and it expects the latest SKYTUNER firmware from ToneCommand.

## Manuals

- [SKYTUNER user manual](https://livtramusic.com/downloads) — Select SKYTUNER in the download center for the official manual (English and Chinese) and firmware.

## Community and Reviews

- altstrument: [NEXFOOT](https://altstrument.org/devices/livtra-nexfoot), [SKYTUNER](https://altstrument.org/devices/livtra-skytuner) — Directory pages of third-party firmware and tools.
- [Livtra Velrix – new NAM / IR pedal (VGuitar Forums)](https://www.vguitarforums.com/smf/index.php?topic=39838.0) — Thread on the sibling VELRIX pedal that shares the software ecosystem.
- [Livtra Aether Reverb (VGuitar Forums)](https://www.vguitarforums.com/smf/index.php?topic=39965.0) — Thread on the AETHER reverb and its infinite-hold feature.
- [Aether by Livtra (rockboard PedalPedia)](https://www.rockboard.de/en/pedalPedia/Livtra/Aether/8578186665/) and [Livtra Aether specs (Stompbox Garden)](https://www.stompboxgarden.com/gear/pedal/17841/livtra-aether) — Spec sheets for the AETHER.
- [LIVTRA NEXFOOT MIDI Controller 2-in-1 Dual Mode Pedal (VGuitar Forums)](https://www.vguitarforums.com/smf/index.php?topic=40241.0) — Community thread on the NEXFOOT.
- [LIVTRA SKYTUNER – Poly Tuner / Oscilloscope / Spectrum Analyser (VGuitar Forums)](https://www.vguitarforums.com/smf/index.php?topic=40242.0) — Community thread on the SKYTUNER; the poster reports that its manual describes spectrum analyzer and oscilloscope views (unverified, no review yet).
- [NexFoot by Livtra (rockboard PedalPedia)](https://www.rockboard.de/en/pedalPedia/Livtra/NexFoot/8754633219/) — Spec sheet for the NEXFOOT.
- [altstrument](https://altstrument.org/) — Directory of custom firmware and tools for music hardware, including LIVTRA devices.

## Videos

- [Livtra Corven & Aether (Riffs & Rig)](https://www.youtube.com/watch?v=U2b30Jm7Lvk) — Demo of the CORVEN delay and AETHER reverb together; the same channel's [Brazilian-Portuguese version](https://www.youtube.com/watch?v=jrY1z46dU6g) covers the pair too.
- [Budget Livtra Audio stereo reverb pedal, first impressions (David Greer)](https://www.youtube.com/watch?v=IG6SBNEgHYc) and [Fuzz into held reverb demo (David Greer)](https://www.youtube.com/watch?v=QPW9XNaRmeA) — First impressions of the AETHER and a demo of its hold function.

## Notes

- Independent material is thin for the newer devices (NEXFOOT, SKYTUNER, CORVEN, ZENITH, FLUX, MidiLink, WS15, WS16): mostly official pages and a few forum threads and videos. The NEXFOOT now has a few independent firmware projects and editors; for the SKYTUNER the only tool listed is the official skytuner-ui theme toolkit.
- Always back up presets before updating firmware or importing third-party files.
- Verify exact model and firmware compatibility before using a preset or software package.
- Unofficial mirrors and community resources should be checked against the manufacturer’s documentation.

## Contributing

Pull requests are welcome. Include the tested device, firmware version, operating system, and a short description of the resource.
