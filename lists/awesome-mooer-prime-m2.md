# Awesome MOOER Prime M2

> A curated list of official and community resources for MOOER Prime M2.

> **No longer maintained:** this list is not updated any more; links and information may be out of date.

## Contents

- [Official](#official)
- [Unofficial Tools and Captures](#unofficial-tools-and-captures)
- [Manuals](#manuals)
- [Videos](#videos)
- [Community and Reviews](#community-and-reviews)

## Official

- [MOOER Prime M2 product page](https://www.mooeraudio.com/products/221.html) — Official product page. Firmware 1.5.0 (September 2026) adds NAM A2 model loading and MOOER AI support; MOOER Studio is available for Windows and Mac.
- [MOOER Prime downloads](https://www.mooeraudio.com/Downloads_xq/2.html) — Official download page for MOOER Studio, Prime firmware, and supported Prime-series devices including M2.
- [MOOER app downloads](https://www.mooeraudio.com/companyfile/App-Downloads-155.html) — Official mobile-app download page; the Prime app supports MOOER Prime models including M2.
- [Prime M2 news page](https://www.mooeraudio.com/news/13.html) — Official MOOER news page featuring Prime M2 information and related downloads.
- [NAM A2 Available Now](https://www.mooeraudio.com/news/29.html) — Official MOOER announcement of NAM A2 support across its devices, with the Prime P2/M2 rollout (A2 Lite).
- [MOOER AI Preset Tutorial](https://www.mooeraudio.com/news/25.html) and [MOOER AI StemLab Tutorial](https://www.mooeraudio.com/news/27.html) — Official tutorials for the AI preset generator and stem separation tools (a [second StemLab tutorial](https://www.mooeraudio.com/news/26.html) is also published).
- [MOOER Audio YouTube channel](https://www.youtube.com/@MooerAudioOfficial) and [official Videos page](https://www.mooeraudio.com/Videos.html) — Official video library, including product tutorials.

## Unofficial Tools and Captures

- **Mooer Prime M2 Web** — Browser-based editor that talks to the pedal over USB (WebHID) or Bluetooth LE (Web Bluetooth) with nothing to install: browse the 80 presets, add/reorder/edit effects with every parameter, mixer, vocal FX, global settings, tuner, drum and looper basics, plus backup and restore of presets over USB; has a `?demo` mode that simulates a pedal. Needs desktop Chrome or Edge, partly derived from mooer-prime-m2-app (MIT); unofficial, use at your own risk. Looper upload/download and the MIDI mapping editor are not implemented.
  - [Site](https://lucanenni.github.io/mooer-prime-m2-web/) — Live editor.
  - [Code](https://github.com/lucanenni/mooer-prime-m2-web) — Source, protocol notes and `TESTING.md` (what is verified on a real pedal).
- [mooer-prime-m2-mcp](https://github.com/lucanenni/mooer-prime-m2-mcp) — MCP server (Node.js 20+, macOS/Linux/Windows, USB only) that lets an AI assistant control the Prime M2 in plain language, with the same functions as the Web editor: list, read, select, save, rename and copy the 80 presets, build a preset from a list of effects, edit effects and parameters by name in real units (including tempo-synced delay times), mixer, Vocal FX, global settings, tuner and drum machine. Unofficial; use at your own risk.
- [mooer-prime-m2-empty-preset](https://github.com/andymann/mooer-prime-m2-empty-preset) — Python tool, built by reverse-engineering the `.preset` file format (tested on firmware 1.50), that inspects and generates Prime M2 presets, including a truly empty preset with no modules (the Mooer app always preloads effect modules you can only bypass); a ready-to-import `empty.preset` is included.
- [mooer-prime-m2-custom-firmware](https://github.com/andymann/mooer-prime-m2-custom-firmware) — Experimental firmware patch that adds MIDI-clock BPM sync on the 3.5 mm TRS MIDI IN (every 24 clock ticks sets the BPM, range-checked to 30–300) by patching the firmware image with a Python script and uploading it. Tested only on the older firmware V100 (the current official firmware is 1.5.0, so the patch must be redone for newer versions); modifying and flashing firmware is unsupported and carries a brick risk.
- [mooer-prime-m2-app](https://github.com/andymann/mooer-prime-m2-app) — Unofficial desktop controller for the Prime M2 over USB (preferred) or Bluetooth LE to create, read and update presets, in two equivalent versions (Swift for macOS 13+, Python/Qt that should also run on Windows and Linux), plus a written description of the pedal's protocol, worked out by observing the official apps; use at your own risk.
- [SignalMatch](https://romanyamal.github.io/signalmatch/) — Single-file web tool ([source](https://github.com/romanyamal/signalmatch)) that converts a Tonebridge (Ultimate Guitar) pedal chain into a matching chain for the MOOER Prime **P1**, matching amps, cabs, and pedals to real hardware; built for the P1, so check M2 compatibility.
- [MOOER MNRS Finder](https://mooer-mnrs-finder.vercel.app) — Searchable static catalog (snapshot of 1 September 2026) of 7,191 MOOER Studio amp (`.gnr`) and cabinet (`.gir`) captures with downloads of the original files; check Prime M2 compatibility before loading.

## Manuals

- [Prime M2 user manual](https://media.rockboard.de/Artikell_PDF/Manual_PDF/Mooer/EN/ME_Prime_M2_Manual_V2.0_EN.pdf) — English manual covering preset editing, Prime App, MOOER Studio, MNRS files, third-party IRs, cloud sharing, looper, and drums.
- [Prime M2 manual mirror](https://manuals.plus/m/36a10f3721014264f30dabce44d787831087fc354a58dbfd7ef728935b015d0f) — Readable manual mirror with detailed Prime App connection and MOOER Studio procedures.
- [Prime M2 quick guide](https://manuals.plus/m/1e8ff20d0eaf1922c812493f580e98bf4cc6855e07557e75cdc0a18128034519) — Concise guide to the touchscreen, looper, drum machine, tuner, Prime App, and desktop software.
- [Prime M2 manual alternative](https://manuals.plus/ru/asin/B0DRCY89TS) — Additional manual page describing Prime App cloud presets, official files, and user-shared patches.

## Videos

- [Prime M2 tutorial video](https://www.youtube.com/watch?v=OqU2Wimi7KA) — Video overview of M2 editing, cloud presets, MNRS/GIR files, IR management, and mobile-app workflows.

## Community and Reviews

- [MusicRadar: Prime Minimax M2 review](https://www.musicradar.com/guitars/guitar-pedals/mooer-prime-minimax-m2-intelligent-pedal-review) — Review rating build 4/5 and sound 3.5/5; notes that all tone tweaking (volume, gain, EQ) happens on a phone or tablet, with 194 effect models and 80 presets.
- [MusicRadar: Prime M2 announcement](https://www.musicradar.com/guitars/mooer-audio-prime-m2-intelligent-pedal) — Launch coverage of the touchscreen pedal.
- [gearnews: Prime M2, the ultimate jam and busking pedal?](https://www.gearnews.com/mooer-prime-m2-guitar/) — Overview and impressions of the pocket-sized pedal.
- [Guitar World: Is Mooer's Prime M2 the new compact multi-FX pedal to beat?](https://guitarworld.com/gear/multi-effect-pedals/mooer-prime-m2) — Article on the pedal's tonal options, MIDI and Bluetooth functions and portability.
- [Premier Guitar: Prime Minimax M2](https://www.premierguitar.com/news/mooer-prime-minimax-m2) — News coverage of the launch.
- [Guitar Pedal X: Prime Minimax M2](https://www.guitarpedalx.com/news/gpx-blog/mooers-prime-minimax-m2-intelligent-pedal-is-a-cool-bluetooth-app-controlled-multi-fx-with-194-effects-onboard) — Blog post on the Bluetooth app-controlled multi-FX with 194 effects.
- [W-Distribution: Prime series AI and NAM update](https://www.w-distribution.de/en/news/2026-09-17/MOOER-Prime-Series-AI-and-NAM-Update) — Distributor news on the September 2026 firmware adding MOOER AI and NAM A2 loading.
- [TONE3000: NAM A2 complete guide](https://www.tone3000.com/guides/nam-a2-the-complete-guide) — Guide to the NAM A2 format, including the A2 Lite variant designed for embedded hardware like this pedal.
- [The Gear Forum: MOOER Prime M2](https://thegearforum.com/threads/mooer-prime-m2.8350/) — Owner discussion of the M2.
- [VGuitar Forums: Mooer PRIME P2](https://www.vguitarforums.com/smf/index.php?topic=36333.0) — Thread on the sibling P2 (same Prime software), including opinions on Mooer Studio as mostly a firmware updater without an editing panel and on MNRS file support.
- [Rig-Talk: thread on the Prime P1](https://www.rig-talk.com/forum/threads/just-when-i-thought-i-was-over-digital-modeling.295193/) — Impressions of the P1, noting similar software to the P2.
- [TalkBass: NPD Mooer Prime M2](https://www.talkbass.com/threads/npd-mooer-prime-m2.1676358/) — Owner thread with practical impressions, including that it sounds better after an analog pedal chain and a report that the IR loader is limited to 512 samples (one user's report, unverified).

## Notes

- Always back up presets before updating firmware or importing third-party files.
- Verify exact model and firmware compatibility before using a preset or software package.
- Unofficial mirrors and community resources should be checked against the manufacturer’s documentation.

## Contributing

Pull requests are welcome. Include the tested device, firmware version, operating system, and a short description of the resource.
