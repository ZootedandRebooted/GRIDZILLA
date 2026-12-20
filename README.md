# GRIDZILLA 1.4 R3 for Akai MPC Sample

Build a beat on the pads, turn sequences into a song in the Arranger and mix while it plays. GRIDZILLA runs from your SD card and supports up to 128 pad tracks, live looping and nine Henry Skillz effects.

## [Download GRIDZILLA 1.4 R3](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4.zip)

**Required firmware** · MPC Sample **1.4.0.8** (`d87ac8c12e9`)

**Download** · `GRIDZILLA-1.4.zip` · 776 MiB · Compiled app, installer, recovery tool and sound banks

[Installation and recovery](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md) · [Upgrading to R3](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#upgrading-to-r3) · [SHA-256 checksum](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4-SHA256SUMS.txt) · [Verification results](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest/download/GRIDZILLA-1.4-Verification.json)

**[Note Repeat in Grid](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#set-the-note-repeat-rate)** · Hold **NOTE REPEAT** and press **B2** (middle button) for **1/16**. Grid stays in the same view. B1 selects 1/8 and B3 selects 1/32.

**[Loading screen](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#hands-free-startup)** · After the MPC logo, the display briefly goes dark during startup checks. The GRIDZILLA artwork takes over while the workstation loads. Normal Trim controls return when loading finishes.

**[Already on R3?](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#upgrading-to-r3)** Download the new ZIP and run the **full install**. Accept Autorun once for this update, wait for `SUCCESS`, then restart with the SD card inserted. Future starts are hands-free. The `--hands-free` option alone won’t update Grid.

**[MPC Sample test results](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#hardware-test-results)** · B2 selected 1/16 without switching views. On one hands-free boot, the screen was dark for 6.8 seconds, the display matched the GRIDZILLA artwork at about 16.6 seconds and audio initialized at 19.7 seconds. Timing varies by card and project.

> [!IMPORTANT]
> Back up your SD card, leave at least **1 GiB free** and use a spare card for the first install. The installer was tested on simulated cards. Preserve any other app’s root startup script before installing. Clean-card setup and full recovery with this update remain untested on hardware.

## What changed in R3

- The rate menu takes priority over Grid shortcuts while Note Repeat is held or latched. The usual editing shortcuts return when you turn it off.
- The loading screen appears earlier to hide the stock waveform during startup. A timeout restores the backlight if startup stalls.
- The installer recognizes the previous public R3 build, checks its files and saves the previous Grid folder before replacing it. The mixer and all 30 instrument banks are unchanged.

## Get started

1. [Verify the ZIP](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#verify-the-download) before extracting it.
2. Follow the [installation guide](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#install) to prepare the card and enable automatic startup. If you’re upgrading, follow the [R3 upgrade steps](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/INSTALLATION.md#upgrading-to-r3) first.
3. Accept the one-time Autorun prompt. After installation succeeds, restart with the card inserted and allow 20–30 seconds for startup.

## Explore GRIDZILLA

[Official website](https://zootedandrebooted.github.io/GRIDZILLA/) · [Workstation features](https://github.com/ZootedandRebooted/GRIDZILLA-1.4#workstation-features) · [Mixer, Arranger and Articulation guide](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/blob/main/MIXER-GUIDE.md) · [Screenshots](https://zootedandrebooted.github.io/GRIDZILLA/#latest-screens)

The [GRIDZILLA-1.4 repository](https://github.com/ZootedandRebooted/GRIDZILLA-1.4) hosts the current [R3 release](https://github.com/ZootedandRebooted/GRIDZILLA-1.4/releases/latest). For firmware 1.4.0.8, use the R3 ZIP above. The files attached to this website repository’s release are archived for older firmware.

Built by **TechMasterFlex / The Sound Factory NJ**.
