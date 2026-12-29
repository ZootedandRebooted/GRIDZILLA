# GRIDZILLA 1.4 R3 for Akai MPC Sample

Build a beat on the pads, turn sequences into a song in the Arranger and mix while it plays. GRIDZILLA supports up to 128 pad tracks, live looping and bundled insert effects.

## [Download GRIDZILLA 1.4 R3](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4.zip)

**Required firmware** · MPC Sample **1.4.0.8** (`d87ac8c12e9`)

**Download** · `GRIDZILLA-1.4.zip` · 770 MiB · Compiled app, drag-and-drop installer and sound banks

[Installation and recovery](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md) · [Hardware test results](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#hardware-test-results)

**New: drag-and-drop installer and automatic articulation audition.** Includes 196 original presets. Highlight a picture to audition automatically while stopped; while a sequence plays, the focused pad auditions the selected pattern without committing.

1. Download the official ZIP and unzip it. Save your projects and use a spare SD card.
2. Drag `autorun.sh`, `GRIDZILLA-Setup` and `WaveGrid` to the root of the spare SD card. Eject it.
3. Insert the card in the MPC, approve the expected official Autorun prompt, and wait for setup to finish. Power off normally and turn it back on with the card inserted. No Terminal or manual verification steps required.

## What changed in R3

- **[Select All in Row](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#select-all-in-row)** · With playback and recording stopped, choose **Select All in Row → Apply** in Pad Bank Tools. Grid closes the menu and outlines every hit on the pad across bars. Reopen Tools for Velocity, Nudge, Length, Transpose MIDI or Tune Pad. Press **Back** to keep the selection without editing.
- **[Plug-ins and presets](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION-R3.md#security-and-row-selection-update)** · GRIDZILLA uses verified copies of recognized older effects and refuses unknown SD plug-ins. Use regular folders for effect presets. Symbolic links are blocked.
- **[Mixer](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#read-the-mixer-levels)** · The physical fader changes the selected pad’s level and keeps Mixer open. Each strip shows its audio peak in dBFS for about 0.6 seconds. The number beside the fader shows the level setting.
- **[Grid scrolling](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#scroll-through-grid)** · Turn the wheel quickly in either direction while stopped. The red cursor moves through visible steps and note outlines follow the selection when you change pads. Fast turns can combine wheel movements.
- **[Master inserts](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#master-channel)** · New projects start empty. Reopening a project clears a recognized automatic three-effect chain. Edited chains stay in place. An exact manual copy of the default can also match.
- **[Note Repeat in Grid](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#set-the-note-repeat-rate)** · Hold NOTE REPEAT and press B2 for **1/16** without changing views. B1 selects 1/8 and B3 selects 1/32.
- **[Startup](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#hands-free-startup)** · The MPC checks the installed runtime before launch. GRIDZILLA artwork appears after the MPC logo. The prepared card holds sound banks and user files.

**[Test results](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#hardware-test-results)** · On an MPC Sample, Grid kept all 68 B01 notes selected across eight bars. All five notes in bar 1 showed white outlines, including the last hit. No notes changed. Earlier tests confirmed Mixer stayed open during fader moves, one hit read −12.0 dBFS and Grid displayed all 107 accepted cursor steps.

The new picture-gallery update passed 197 selection/render checks and real MPC Sample automatic audio preview, live playback audition, cancel, apply, save/reopen and Flex Beat tests. The installer verifies its files and sound banks automatically.

## Explore GRIDZILLA

[Official website](https://zootedandrebooted.github.io/GRIDZILLA/) · [Workstation features](https://github.com/ZootedandRebooted/GRIDZILLA-1.4#workstation-features) · [Mixer, Arranger and Articulation guide](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/MIXER-GUIDE.md) · [Screenshots](https://zootedandrebooted.github.io/GRIDZILLA/#latest-screens)

The [GRIDZILLA-1.4 repository](https://github.com/ZootedandRebooted/GRIDZILLA-1.4) hosts the current [R3 release](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest). For firmware 1.4.0.8, use the R3 ZIP above. The files attached to this website repository’s release are archived for older firmware.

Built by **TechMasterFlex / The Sound Factory NJ**.
