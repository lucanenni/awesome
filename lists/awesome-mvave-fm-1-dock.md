# Awesome M-VAVE FM-1: fm1-dock and its modules

> The fm1-dock platform and the modules that load into it. Some other entries in the category lists also ship a module. Part of the [Awesome M-VAVE FM-1](awesome-mvave-fm-1.md) list.

- **fm1-dock** — One firmware installed once, with synths as modules in flash slots: hold HOME, pick another synth, play, with no reinstall (based on Dinghy, GPL-3.0); [fm1-sid](https://github.com/joakimeriksson/fm1-sid) is a prototype C64 music module for it (cycle-exact 6510, reSID, GoatTracker songs).
  - [Site](https://joakimeriksson.github.io/fm1-dock/) — Project page.
  - [Code](https://github.com/joakimeriksson/fm1-dock) — Source repository.
- [ORRERY](https://github.com/joakimeriksson/orrery-fm1) — GPL-3.0 fm1-dock module (`.dock`): the seventies' synths of a Jarre record playing together (string ensemble, ARP 2600 lead and bass with a sequencer, Korg Mini Pops drums). The repository carries `AGENTS.md` and `CLAUDE.md`, so it looks AI-assisted.
- [M-3rd-VAVE](https://github.com/hamperj/m-3rd-vave) — GPL-3.0 fm1-dock module (`.dock`): 24-voice wavetable polysynth after the Groove Synthesis 3rd Wave, on the PPG Wave 2.2's own wavetables (three wavetable oscillators, noise, resonant 4-pole low-pass, amp, filter and wave envelopes; 12 voices without fm1-dock's second core). **AI-assisted** (commit history includes Claude co-authored commits).
- [A Damn Fine Cup of Synths](https://github.com/Santein/fm1-damnfine) — GPL-3.0 fm1-dock module (`.dock`, needs fm1-dock 1.1 or later) made for Emuwave: thirteen rooms with an instrument each, an unofficial fan tribute to the mood of Twin Peaks; playable in the browser in Emuwave. AI-assisted (Claude co-authored commits).
- [Pazziate Pazzià Pazziatatà](https://github.com/Santein/fm1-pazziate) — GPL-3.0 fm1-dock module (`.dock`, needs fm1-dock 1.1 or later) made for Emuwave: a Neapolitan street band that follows the tune you play, with seven styles. AI-assisted (Claude co-authored commits).
- [Walk of Life](https://github.com/Santein/fm1-walkoflife) — GPL-3.0 fm1-dock module (`.dock`, needs fm1-dock 1.1 or later) made for Emuwave: a generative garden where four walkers play slowly changing loops while you set the harmony. AI-assisted (Claude co-authored commits).
- [Fizzy-Fm](https://github.com/Tehennete/Fizzy-Fm) — GPL-3.0 wavetable synth for fm1-dock, as a dock module or a firmware of its own with Bluetooth MIDI: eight notes each with its own filter (20 types), three envelopes, two LFOs and mod matrix, two wavetable oscillators (64 tables plus 3 made from your WAVs), sub, noise and a seven-slot effects rack, with a browser editor. **Not yet played on a real FM-1** (tested on a computer only); no release.
- [Freeverb for the FM-1 Dock](https://github.com/Jeremy-MW/freeverb-fm1-dock) — GPL-3.0 fm1-dock effect plugin: Jezar's Freeverb under whatever synth is playing (ROOM with FREEZE, DAMP, WIDTH, MIX on the four knobs), integer-only C running at 22.05 kHz; its load figure was measured in fm1-emu. No release: build it yourself with the fm1-dock toolchain. **AI-assisted** (commit history includes Claude co-authored commits).
- [KLINGKLANG](https://github.com/joakimeriksson/fm1-klingklang) — GPL-3.0 pack of four fm1-dock modules after the instruments on Kraftwerk's "The Robots" (Minimoog, vocoder, Polymoog, drums), with songs to load; FM-1 and SMK-37. `.dock` files in the releases. **AI-assisted** (commit history includes Claude co-authored commits).
- [NESTALGIA](https://github.com/mashedbymachines/fm1-nestalgia) — MIT fm1-dock module that plays the NES 2A03 sound chip. `.dock` in the releases. **AI-assisted** (the repository carries a `CLAUDE.md`).
- [NASTRO](https://github.com/santein/fm1-nastro) — GPL-3.0 tape-loop instrument as an fm1-dock module, made for Emuwave. `.dock` in the repository and releases. **AI-assisted** (commit history includes Claude co-authored commits).
- [WORKORDER](https://github.com/holyymelon/fm1-dock/tree/main/modules/workorder) — GPL-3.0 module in a fork of fm1-dock: rolls a ticket of creative rules (genre, key, tempo, chords) with a four-track sketch. No release. **AI-assisted** (commit history includes Claude co-authored commits).
- [KR-1 for fm1-dock](https://github.com/cmatsuoka/fm1-dock-module-kr-1) — GPL-3.0. KR-1 rhythm box as an fm1-dock module. `.dock` in the releases.
- [BLONDA ONE](https://github.com/victorysvensson-dev/blonda-fm1) — GPL-3.0. BLONDA ONE polysynth module for fm1-dock with two engines and 140 sounds. No packaged release. **AI-assisted** (commit history includes Claude co-authored commits).
- **Santein's fm1-dock instruments** — GPL-3.0 modules (`.dock` in the releases); the READMEs say they have been played in the emulator only so far. **AI-assisted** (commit history includes Claude co-authored commits).
  - [HERO'S JOURNEY](https://github.com/Santein/fm1-herosjourney) — medieval music in twelve illuminated stages
  - [IBISCUS](https://github.com/Santein/fm1-ibiscus) — one-finger chords with strums, bass, beats and looper
  - [CONTINUE?](https://github.com/Santein/fm1-continue) — chiptune with a bug game
  - [ORGANS IMPLANT](https://github.com/Santein/fm1-organs) — ten drawbar organs
  - [GET IN THE ROBOT, SHINJI](https://github.com/Santein/fm1-getintherobot) — giant-robot synth
  - [CARPENTERIAN](https://github.com/Santein/fm1-carpenterian) — horror-score polysynth
  - [COSMIQUE](https://github.com/Santein/fm1-cosmique) — space disco
  - [EFFIN GUITARS](https://github.com/Santein/fm1-effin) — electric guitar
  - [HARDER BETTER FARTER STRONGER](https://github.com/Santein/fm1-farter) — fart synthesizer
  - [HOLLY JOLLY XMAS](https://github.com/Santein/fm1-hollyjolly) — Christmas songs
  - [KILT](https://github.com/Santein/fm1-kilt) — Highland bagpipe
  - [LA DISCO GIGIQUE](https://github.com/Santein/fm1-gigique) — italodisco
  - [ROBOTIQUE](https://github.com/Santein/fm1-robotique) — French-touch robot with talk box
  - [TOKYO TWILIGHT](https://github.com/Santein/fm1-citypop) — City Pop
- [Pendulum](https://github.com/G33nn4ro/fm1-pendulum) — GPL-3.0 fm1-dock module (Italian and English READMEs): two pendulums with pitch and material, 20 resonant materials and two recordable loops. The README explains playing it in Emuwave; no release.

## Contributing

Pull requests are welcome. Include the tested firmware version, operating system, and a short description of the resource.
