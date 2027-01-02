# Library

## Beta 35 review

Original OP-1 · HK 3.4 beta 35 · Blackfin GCC 7.3.0. Local SDK checks only. Hardware testing pending.

- [library.knl](dist/library.knl?raw=true) · 171,214 bytes of RAM


Browse, record and reuse audio on Tape.

0.7.4 · HK 3.4 beta 35 · experimental · OP-1 original

[Download library.knl](dist/library.knl?raw=true) · [Guide](https://nicolasfpauly.github.io/Qennel/knl/#library)

## Controls

Stop Tape and press **Shift + Tape**. Turn blue to choose a source and green to browse. Click blue to cycle through names, duration and size. **Play** previews audio and **Stop** silences it.

### Clips

<img src="images/library-clips.svg" alt="Library with Clips selected" width="640">

Hold **Lift** over a stopped clip for 2 seconds to save it. Keep holding for 3 seconds to edit its name.

**Shift + green** starts or confirms a rename. Green advances and orange cancels. **Scissors** opens Clip Editor. Hold orange for 2 seconds to delete a clip and stay in the list. Press **Tape** to leave.

### Loops

<img src="images/library-loop-solo.svg" alt="Loop with T2 solo and T1, T3 and T4 dimmed" width="640">

Set IN and OUT. Hold **Shift + Lift** for 2 seconds to save all four tracks. Wait for confirmation. A short tap can cut audio.

In Loop, tap **T1–T4** to select tracks. During playback, hold a track key for 300 ms to solo it. Release to restore the selection. **Lift** takes the selected tracks. Press **Tape**, then **Drop** to paste on empty, stopped Tape. **Stop** cancels a pending drop.

### Sources

<img src="images/library-sources.svg" alt="Library sources with Recording selected and + New highlighted" width="640">

#### Recording

Select **+ New** and click green. Choose an input with **Shift + Mic** and switch it on with **Mic**. Press **Rec** to start and **Stop** to save. If Clip Editor is installed, the take opens there. **Shift + white** duplicates a selected recording outside rename mode.

#### Files

Browse the internal `.raw` audio library. Click green on a folder to open it or on `..` to go back. See [Finder sync](#finder-sync) to import samples.

#### Sampler

Browse the audio behind sampled synth presets. Only folders with playable samples appear. Preview a sound, then press **Lift** to copy the sample for Tape.

#### Drum

Browse the audio behind sampled drum kits. **Play** previews the source recording. **Lift** copies the audio without the kit’s pad assignments. Open it with **Scissors** in Clip Editor to isolate a hit.

## Finder sync

Press **Shift + COM → T3 (DISK)**. Open `library` in Finder. Rename or delete individual files in `clips`, `loops`, `recordings` or `files`. Keep the extension and limit clip and loop names to 14 characters. Use letters, digits, spaces, dots, hyphens and underscores.

Add WAV or AIFF samples to `files`, including subfolders. Library converts them to 44.1 kHz mono, up to 90 seconds. Use a new name to import a different sound. Removing a whole folder leaves its contents on the OP-1.

**Eject the volume in Finder before leaving DISK.** Library retries a failed disk read twice. Check Qennel’s device log if an edit fails.

Finder deletions are permanent once synced. If Library detects older recovery copies, the first **Shift + Tape** after startup offers to clear those archives. Press **Shift + T1** to permanently remove them or **T2** to keep them for now.

## Install

Install [Gestures 0.4.0](https://github.com/nicolasfpauly/hundekraft-mods/raw/f8b23564c784e08769c8dadc712d1ea5e0621144/dist/gestures.knl) alongside Library and restart. Disable legacy TapeEdit if it owns Shift + Tape.

[Clip Editor](https://github.com/nicolasfpauly/clipeditor.knl) is optional.

## Credits

Nicolas Franck Pauly · Hundekraft · pcppcp (op1r) · [Licence](LICENSE) · [Notice](NOTICE)
