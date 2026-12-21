# GRIDZILLA 1.4 R3 for Akai MPC Sample

Build a beat on the pads, turn sequences into a song in the Arranger and mix while it plays. GRIDZILLA supports up to 128 pad tracks, live looping and nine Henry Skillz effects.

## [Download GRIDZILLA 1.4 R3](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4.zip)

**Required firmware** · MPC Sample **1.4.0.8** (`d87ac8c12e9`)

**Download** · `GRIDZILLA-1.4.zip` · 770 MiB · Compiled app, installer, recovery tool and sound banks

[Installation and recovery](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md) · [Upgrading to R3](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#upgrading-to-r3) · [SHA-256 checksum](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4-SHA256SUMS.txt) · [Verification results](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4-Verification.json)

**Latest R3 update** · [Select All in Row](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#select-all-in-row) keeps the last note outlined as you scroll. This download also addresses two Daybreak findings affecting plug-ins and preset folders. [Read the upgrade notes](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#security-and-row-selection-update).

**Setup changed in R3.** Installation and removal require a trusted Mac or Linux computer and an existing SSH connection to the MPC with a verified host key and administrator access. Leave your current installation in place if you don’t have that connection.

1. [Verify the ZIP](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#verify-the-download). Extract it on your computer. Save your work and use a spare card with at least 1 GiB free.
2. [Prepare the SD card](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#install) with the computer installer. Start the MPC without the card, then check and activate it from the computer.
3. After the installer confirms activation, power off and insert the prepared card. Later starts are [hands-free](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#hands-free-startup). **Decline any SD Autorun prompt.**

[Already on R3?](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#upgrading-to-r3) The filename is unchanged. Download this update and follow **both setup steps**. The installer reuses matching banks. Keep the installer on the computer for [removal](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#disable-or-remove-automatic-startup).

## What changed in R3

- **[Select All in Row](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#select-all-in-row)** · With playback and recording stopped, choose **Select All in Row → Apply** in Pad Bank Tools. Grid closes the menu and outlines every hit on the pad across bars. Reopen Tools for Velocity, Nudge, Length, Transpose MIDI or Tune Pad. Press **Back** to keep the selection without editing.
- **[Plug-ins and presets](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#security-and-row-selection-update)** · GRIDZILLA uses verified copies of recognized older effects and refuses unknown SD plug-ins. Use regular folders for Henry Skillz presets. Symbolic links are blocked.
- **[Mixer](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#read-the-mixer-levels)** · The physical fader changes the selected pad’s level and keeps Mixer open. Each strip shows its audio peak in dBFS for about 0.6 seconds. The number beside the fader shows the level setting.
- **[Grid scrolling](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#scroll-through-grid)** · Turn the wheel quickly in either direction while stopped. The red cursor moves through visible steps and note outlines follow the selection when you change pads. Fast turns can combine wheel movements.
- **[Master inserts](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#master-channel)** · New projects start empty. Reopening a project clears a recognized automatic three-effect chain. Edited chains stay in place. An exact manual copy of the default can also match.
- **[Note Repeat in Grid](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#set-the-note-repeat-rate)** · Hold NOTE REPEAT and press B2 for **1/16** without changing views. B1 selects 1/8 and B3 selects 1/32.
- **[Startup](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#hands-free-startup)** · The MPC checks the installed runtime before launch. GRIDZILLA artwork appears after the MPC logo. The prepared card holds sound banks and user files.

**[Test results](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#hardware-test-results)** · On an MPC Sample, Grid kept all 68 B01 notes selected across eight bars. All five notes in bar 1 showed white outlines, including the last hit. No notes changed. Earlier tests confirmed Mixer stayed open during fader moves, one hit read −12.0 dBFS and Grid displayed all 107 accepted cursor steps.

The updated package passed 40 setup checks and 69 startup simulations. Daybreak scanned the previous ZIP. The two fixes passed local tests. A repeat Daybreak scan and a full hardware test of this combined build are pending.

## Explore GRIDZILLA

[Official website](https://zootedandrebooted.github.io/GRIDZILLA/) · [Workstation features](https://github.com/ZootedandRebooted/GRIDZILLA-1.4#workstation-features) · [Mixer, Arranger and Articulation guide](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/MIXER-GUIDE.md) · [Screenshots](https://zootedandrebooted.github.io/GRIDZILLA/#latest-screens)

The [GRIDZILLA-1.4 repository](https://github.com/ZootedandRebooted/GRIDZILLA-1.4) hosts the current [R3 release](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest). For firmware 1.4.0.8, use the R3 ZIP above. The files attached to this website repository’s release are archived for older firmware.

Built by **TechMasterFlex / The Sound Factory NJ**.
