# AGENTS.md

Instructions for coding agents on this branch. It is a cut-down copy of CleanYourTV for **one TV**: a TCL G13
(`G13_2K_GB`, Google TV 14, `UKN2.241110.001 AU13`, 1 GB RAM). [README.md](README.md) (Spanish) has the commands and what
is known about the set. The full project, its tests and its docs are on `main`; bring a file back with
`git checkout main -- <path>`. The owner speaks Spanish and works on Windows PowerShell.

## State of the TV

- [`work/tcl-g13/debloat.txt`](work/tcl-g13/debloat.txt) is the applied list. Add to this file; do not move, rename or
  copy it. The recovery record in `~/.cleanyourtv/` is named after the TV's address and a hash of this path.
- `launcher/` (`com.gathin.tvhome`) is Home, installed with `-HomeKeyService`. launcherx was disabled by the install script,
  so it is not in the list.
- Kept by the owner's choice: Netflix, YouTube, Disney+, Movistar, Chromecast (`mediashell`), firmware updates (`com.tcl.ttvs`).
  Ask before touching any of them.
- `com.google.android.katniss` comes back at every boot, re-enabled by `com.mediatek.wwtv.tvcenter`. Leave it commented out;
  do not keep disabling it.

## Safety rules

- **Disable, never uninstall.** `pm disable-user --user 0`, one package per shell call, through `tools/disable.ps1`. No
  `pm uninstall`, no root, nothing flashed. `tools/restore.ps1` must be able to undo every step.
- **Back up first**: package lists, `getprop` and settings into `backup/` before a change.
- **Never disable what this TV needs:** `com.mediatek.wwtv.tvcenter`, `com.mediatek.tvinput`, `com.mediatek.tv.service`,
  `com.google.android.tv.inputplayer`, `com.tcl.partnercustomizer`, `com.tcl.suspension` (the Input button), `com.tcl.keyhelp`,
  `com.tcl.useragreement`, `com.mediatek.wwtv.setupwizard`, `com.google.android.tv.remote.service`, `com.mediatek.MtkDemo`
  (it holds `TV_INPUT_HARDWARE`), the on-screen keyboard, Bluetooth, Play Store and Play Services.
- **Never disable Android's core packages.** `tools/disable.ps1` and `check.py --fix` refuse them, with no override. Do not
  weaken that check, the Home guard or the input guard.
- **Never start a factory package** (`com.tcl.factory.view`, `mediatek.factorymenu.ui`), not even to look.
- **setupwraith:** before disabling it again after a firmware update, check `dumpsys wifi | grep -o 'cname=[^ ]*'`. If it owns
  the saved Wi-Fi network, the owner must forget the network and join it again first, or the TV drops off Wi-Fi and ADB.
- **Home:** disable launcherx only after the new launcher runs and is Home. `launcher/build-and-install.ps1` does this in order.
- **Small batches**, with a screenshot between them (`tools/tv.py --screenshot shots/x.png`), and a reboot check at the end.
  Wait about 15 seconds after the last change before rebooting.
- **Injected keys prove nothing** for buttons handled by `HomeKeyService`: ask the owner to press the real remote.
  `am force-stop com.gathin.tvhome` switches that service off.
- **Close ADB afterwards.** USB debugging off, reboot, then `tools/adb-closed.py <tv ip>` must say "closed".
- Stop and say so when the TV refuses a change; do not retry in a loop.

## Building

`tools/docker-build.ps1` builds the APK; install with `SKIP_BUILD=1`. Tests and lint:
`tools\docker-build.ps1 -Project launcher -Tasks testReleaseUnitTest,lintRelease,assembleRelease`. The signing key is in the
Docker volume `cleanyourtv-gradle`: a build signed with another key cannot update the installed launcher. Keep the launcher
without the `INTERNET` permission and without background polling. Only English and Spanish strings are on this branch.

## Privacy

This branch is public. Never commit `backup/`, `shots/`, `tools/adbkey/`, IP addresses, Wi-Fi names, account names, serial
numbers or MAC addresses. Write `<IP del TV>` in docs.
