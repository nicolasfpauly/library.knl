# Library

Browse clips, loops and recordings.

0.5.6 · HK 3.4 beta 27 · experimental · OP-1 original

[Download library.knl](https://github.com/nicolasfpauly/hundekraft-mods/raw/f8b23564c784e08769c8dadc712d1ea5e0621144/dist/library.knl) · [Guide](https://nicolasfpauly.github.io/Qennel/knl/#library)

<img src="images/library-loop-solo.svg" alt="Loops with track 2 solo" width="640">

## Controls

### Clips

Stop Tape. Hold **Tape** for 2 seconds to save or 3 seconds to rename. Open **Shift + Tape**. Turn blue for the source and green to browse. Press blue to cycle names, duration and size. [Clips screen](images/library-clips.svg)

**Shift + green** starts or confirms a rename. Green advances and orange cancels. **Scissors** opens Clip Editor.

### Loops

Set IN and OUT. Hold **Shift + Lift** for 2 seconds to save all four tracks. Wait for confirmation. A short tap can cut audio.

In Loop, tap **T1–T4** to select tracks. During playback, hold a track key for 300 ms to solo it. Release to restore the selection. **Lift** takes the selected tracks. **Drop** places them on empty, stopped Tape. **Stop** cancels a pending drop.

## Install

Install [Gestures 0.4.0](https://github.com/nicolasfpauly/hundekraft-mods/raw/f8b23564c784e08769c8dadc712d1ea5e0621144/dist/gestures.knl) alongside Library and restart. Disable legacy TapeEdit if it owns Shift + Tape.

The current [0.5.6 source](https://github.com/nicolasfpauly/hundekraft-mods/tree/f8b23564c784e08769c8dadc712d1ea5e0621144/modules/library) is in Hundekraft Mods. This repository’s local files are [0.3.0 for beta 25](dist/library.knl), with an 800 ms loop hold and no temporary solo.

## Credits

Nicolas Franck Pauly · Hundekraft · [Licence](LICENSE) · [Notice](NOTICE)
