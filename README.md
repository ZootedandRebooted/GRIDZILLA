# GRIDZILLA 1.4 R3 for Akai MPC Sample

Build a beat on the pads, turn sequences into a song in the Arranger and mix while it plays. GRIDZILLA runs from your SD card and supports up to 128 pad tracks, live looping and nine Henry Skillz effects.

## [Download GRIDZILLA 1.4 R3](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4.zip)

**Required firmware** · MPC Sample **1.4.0.8** (`d87ac8c12e9`)

**Download** · `GRIDZILLA-1.4.zip` · 776 MiB · Compiled app, installer, recovery tool and sound banks

[Installation and recovery](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md) · [Upgrading to R3](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#upgrading-to-r3) · [SHA-256 checksum](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4-SHA256SUMS.txt) · [Verification results](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4-Verification.json)

**[Hands-free startup](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#hands-free-startup)** · Approve Autorun once during setup. After installation succeeds, leave the card inserted and power on. No further button presses are needed. If another app has an `autorun.sh` at the top of the card, use a separate card or back up that script first. Moving it disables that app’s automatic startup.

**[Tested on an MPC Sample](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#hardware-test-results)** · R3 started hands-free at 20 seconds. Audio was ready at about 26 seconds. All 16 Bank A sounds in the 909 Crisp kit responded to MIDI. The player also confirmed pad response and audible sound. A 36-hit beat at 100 BPM played without clipping or dropped frames in the stereo USB recording.

> [!IMPORTANT]
> Back up your SD card, leave at least **1 GiB free** and use a spare card for the first install. The updated computer installer passed 14 checks on simulated cards. Clean-card setup and full recovery with this update remain untested on hardware.

## What changed in R3

- The updated Mac and Linux installer detects competing startup scripts and offers a verified backup. If R3 already starts hands-free, you can keep your current installation.
- The launcher skips a second start if GRIDZILLA is already running.
- The installer checks the launcher and setup files before copying them. The runtime checks preset paths and bank checksum fields.
- Upgrades preserve earlier release folders on the card. The compiled app, live mixer and 30 sound banks are unchanged.

## Get started

1. [Verify the ZIP](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#verify-the-download) before extracting it.
2. Follow the [installation guide](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#install) to prepare the card and enable automatic startup. If you’re upgrading, follow the [R3 upgrade steps](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#upgrading-to-r3) first.
3. Accept the one-time Autorun prompt. After installation succeeds, restart with the card inserted and allow 20–30 seconds for startup.

## Explore GRIDZILLA

[Official website](https://zootedandrebooted.github.io/GRIDZILLA/) · [Workstation features](https://github.com/ZootedandRebooted/GRIDZILLA-1.4#workstation-features) · [Mixer, Arranger and Articulation guide](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/MIXER-GUIDE.md) · [Screenshots](https://zootedandrebooted.github.io/GRIDZILLA/#latest-screens)

The [GRIDZILLA-1.4 repository](https://github.com/ZootedandRebooted/GRIDZILLA-1.4) hosts the current [R3 release](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest). For firmware 1.4.0.8, use the R3 ZIP above. The files attached to this website repository’s release are archived for older firmware.

Built by **TechMasterFlex / The Sound Factory NJ**.
