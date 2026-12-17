# Install ExpressiveOS Vanilla

For the **Pixel 11 Pro (`grizzly`) only**. Do not use these files on another phone.

Vanilla has no Google apps or services. microG is an optional, open source replacement for
Google Play services. You can install it yourself like any other app, no root needed. The
[microG guide](microg.md) also lists what does not work without Google, like RCS and Google
Wallet.

## Before you start

- **Installing wipes the phone.** Back up first.
- **Your bootloader must be unlocked.** Unlocking it also wipes the phone.
- You need **platform-tools** on your computer:
  <https://developer.android.com/tools/releases/platform-tools>

## 1. Firmware

You don't need to flash full stock, only the bootloader and radio from Google's December 2026
release (`CP4A.261205.008.B2`). Download link: at release.

Put the phone in Fastboot Mode and run these in the folder you downloaded the files to:

```
fastboot flash bootloader bootloader-grizzly-spacecraft-17.4-16778810.img
fastboot reboot-bootloader
fastboot flash radio radio-grizzly-a900a-qpr_261007-261007-m-16537144.img
fastboot reboot-bootloader
```

## 2. Install

Download the fastboot zip (link at release). With the phone still in Fastboot Mode:

```
fastboot -w update <fastboot zip>
```

After a clean install, your eSIM comes back by itself. Turn Wi-Fi calling on again in Settings
if you use it.

## Restoring a backup

If you made a backup with the built-in backup app, choose **Restore from backup** in the setup
wizard and enter your 12-word recovery code. Afterwards:

- **Turn backups on again** in Settings. Restoring leaves them switched off.
- If you use microG, open **microG Settings > Self-Check** and allow what is unticked again.

## Root

BakaSU is built into the kernel, and nothing gets root until you allow it in the BakaSU app. Use
the nightly from a run on the main branch at <https://github.com/Baka-SU/BakaSU/actions>, and
don't tap "Direct install" in it.

Don't want it? After installing, go back to Fastboot Mode and flash the no-root boot image from
the release folder:

```
fastboot flash --slot=all boot <boot-stock.img>
```

Updates bring the BakaSU kernel back, so flash it again after each one.

## Updates

Updates arrive in the built-in Updater. No computer needed.

## Keep the bootloader unlocked

Locking it with ExpressiveOS installed stops the phone from starting.
