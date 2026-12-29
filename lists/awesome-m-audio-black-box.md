# Awesome M-Audio Black Box

> A curated list of official and community resources for the M-Audio Black Box and Black Box Reloaded, the guitar effects processor, drum machine and USB audio interface built around Roger Linn's amp modelling and beat-synced effects.

The product is discontinued and M-Audio's [legacy download page](https://www.m-audio.com/support/legacy-downloads) did not list it in December 2026.

## Contents

- [Firmware and Drivers](#firmware-and-drivers)
- [Manuals](#manuals)
- [Editors and Tools](#editors-and-tools)
- [Community and Reviews](#community-and-reviews)

## Firmware and Drivers

No official download is currently available. The firmware was distributed with M-Audio's Windows driver package: installing the driver copies the firmware files to the computer, and you then send the chosen version to the unit from the Black Box control panel (**Copy to Device**), as the manual describes. The last driver package is usually listed as `BlackBox_Installer_6_0_3_Driver_5_10_0_5131.zip` (Windows XP, Vista and 7); search for that file name, and treat copies from third-party driver sites as unverified.

**Brick risk:** the manual warns that disconnecting power during a firmware update can leave the unit permanently inoperable.

## Manuals

- [Black Box Reloaded user guide (PDF)](https://www.musicorama.gr/wp-content/uploads/manuals/2785_060609_BlkBox_UG_EN01.pdf) — English guide for the unit with updated firmware and added features, mirrored by a Greek distributor.
- [Black Box Reloaded user guide (Internet Archive)](https://archive.org/details/manuallib-id-2659622) — Archived copy.
- [Black Box user guide (Internet Archive)](https://archive.org/details/manualzz-id-940965) — Another archived edition of the guide.
- [Black Box Pedal Board quick start guide](https://archive.org/details/manuallib-id-2658029) — Archived guide for the foot controller.
- [Black Box manual (manua.ls)](https://www.manua.ls/m-audio/black-box/manual) — Online reader for the 56-page guide.

## Editors and Tools

- [SoundTower Black Box Editor](https://www.soundtower.com/blackbox/) — Third-party commercial editor for preset and global parameters, for Black Box and Reloaded (OS version 2 or higher); [help file (PDF)](https://www.soundtower.com/blackbox/help/black_box_se.pdf).
- [BlackBox (sp-pinkeye)](https://github.com/sp-pinkeye/BlackBox) — Qt program that edits the unit's parameters over MIDI; the author calls it a work in progress. Source only, no licence.
- [m-audio_blackbox](https://github.com/scottjgibson/m-audio_blackbox) — Small C and Python experiments that decode a `.mwp` preset file from its SysEx encoding. Unfinished, no licence.

## Community and Reviews

- [Sound on Sound review](https://www.soundonsound.com/reviews/m-audio-black-box) — Review by Paul White.
- [Macworld review](https://www.macworld.com/article/1052695/blkbox.html) — Review from a Mac user's point of view.
- [Sonic State at Winter NAMM 2005](https://sonicstate.com/amped/2005/01/29/wnamm05-roger-linn-designs-m-audio-black-box/) — Launch video with Roger Linn's design.
- [Roger Linn AdrenaLinn III](awesome-roger-linn-adrenalinn-iii.md) — The list for Roger Linn's own pedal, which shares the beat-synced approach.

## Contributing

Pull requests are welcome, especially a lasting source for the driver and firmware. Include the tested device, firmware version, operating system, and a short description of the resource.
