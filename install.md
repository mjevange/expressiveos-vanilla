# Install ExpressiveOS Vanilla

For the **Pixel 11 Pro (`grizzly`)**, the **Pixel 11 Pro XL (`kodiak`)** and the **Pixel 8
(`shiba`)**. Use only the files for your model: they don't work on any other phone. In the
commands below, `<device>` is `grizzly` or `kodiak`; the Pixel 8 has its own lines.

Vanilla has no Google apps or services. microG is an optional, open source replacement for
Google Play services. You can install it yourself like any other app, no root needed. The
[microG guide](microg.md) also lists what does not work without Google, like RCS and Google
Wallet.

## Before you start

- **Installing wipes the phone.** Back up first.
- **Your bootloader must be unlocked.** Unlocking it also wipes the phone.

## Two ways to install

On **Windows**, both ways need Google's USB driver first: see
[Windows only: USB driver](#windows-only-usb-driver).

- **Web installer (easiest):** Chrome or Edge required. Visit
  [EOS Flash](https://expressiveos-flash.daryldenson-apps.workers.dev), choose your model, then
  **Vanilla**, then **root** or **no root**. The Pixel 8 isn't in the web installer yet: install
  it by hand.
  - If it says your bootloader is too old, flash the firmware as in [1. Firmware](#1-firmware)
    below, then try again.
  - It runs on a computer, or on another Android phone with Chrome: connect the two with a USB
    cable.
- **By hand**, with the steps below.

## By hand

You need **platform-tools** on your computer:
<https://developer.android.com/tools/releases/platform-tools>

### Windows only: USB driver

macOS and Linux need nothing. On Windows, install Google's USB driver once:

1. Download the **Google USB Driver** from
   <https://dl.google.com/android/repository/usb_driver_r13-windows.zip> and unzip it.
2. Put the phone in Fastboot Mode and connect it. Open **Device Manager**.
3. Right-click the phone (often an "Android" device with a yellow triangle) → **Update driver**
   → **Browse my computer** → **Let me pick** → **Have Disk** → select `android_winusb.inf`
   from the unzipped folder → **Android Bootloader Interface**.
4. During the install the phone switches to **fastbootd** (a menu with "Enter recovery").
   Windows can see it as a new device: if the install stops there, repeat step 3 for it,
   then run the install again.

### 1. Firmware

You don't need to flash full stock, only the bootloader and radio from Google's December 2026
release (`CP4A.261205.008.B2`). Download both files for your phone:

- Pixel 11 Pro: <https://eos.mje.ninja/grizzly/firmware/CP4A.261205.008.B2/>
- Pixel 11 Pro XL: <https://eos.mje.ninja/kodiak/firmware/CP4A.261205.008.B2/>
- Pixel 8: <https://eos.mje.ninja/shiba/firmware/CP4A.261205.008.B2/>

Put the phone in Fastboot Mode and run these in the folder you downloaded the files to.

Pixel 11 Pro and Pixel 11 Pro XL:

```
fastboot flash bootloader bootloader-<device>-spacecraft-17.4-16778810.img
fastboot reboot-bootloader
fastboot flash radio radio-<device>-a900a-qpr_261007-261007-m-16537144.img
fastboot reboot-bootloader
```

Pixel 8 (this works from any older Android version too):

```
fastboot flash bootloader bootloader-shiba-ripcurrent-17.0-16433839.img
fastboot reboot-bootloader
fastboot flash radio radio-shiba-g5300i-260818-261007-b-16536936.img
fastboot reboot-bootloader
```

### 2. Install

Download the `-fastboot.zip` for your phone:

- Pixel 11 Pro: <https://eos.mje.ninja/grizzly/ExpressiveOS-17.0-20261229-grizzly-2.0.3-Vanilla-Official/>
- Pixel 11 Pro XL: <https://eos.mje.ninja/kodiak/ExpressiveOS-17.0-20261229-kodiak-2.0.3-Vanilla-Official/>
- Pixel 8: <https://eos.mje.ninja/shiba/ExpressiveOS-17.0-20261230-shiba-2.0.3-Vanilla-Official/>

With the phone still in Fastboot Mode:

```
fastboot -w update ExpressiveOS-17.0-20261229-<device>-2.0.3-Vanilla-Official-fastboot.zip
```

Pixel 8:

```
fastboot -w update ExpressiveOS-17.0-20261230-shiba-2.0.3-Vanilla-Official-fastboot.zip
```

Pixel 8, if you just updated its bootloader: restart the phone once after the first start. On
that first start the fingerprint sensor may not be found yet.

After a clean install, your eSIM comes back by itself. Turn Wi-Fi calling on again in Settings
if you use it.

## Restoring a backup

If you made a backup with the built-in backup app, choose **Restore from backup** in the setup
wizard and enter your 12-word recovery code. Afterwards:

- **Turn backups on again** in Settings. Restoring leaves them switched off.
- If you use microG, open **microG Settings > Self-Check** and allow what is unticked again.

## Root

BakaSU is built into the kernel, and nothing gets root until you allow it in the BakaSU app.
Install the app from the BakaSU v1.0.0 release:
<https://github.com/Baka-SU/BakaSU/releases/tag/v1.0.0>. Don't tap "Direct install" in it.

Don't want it? Choose **no root** in the web installer. If you install by hand, go back to Fastboot Mode afterwards and flash the no-root boot image from
the same download folder:

```
fastboot flash --slot=all boot ExpressiveOS-17.0-20261229-<device>-2.0.3-Vanilla-Official-boot-stock.img
```

Pixel 8:

```
fastboot flash --slot=all boot ExpressiveOS-17.0-20261230-shiba-2.0.3-Vanilla-Official-boot-stock.img
```

Updates bring the BakaSU kernel back, so flash it again after each one.

## Updates

Updates arrive in the built-in Updater. No computer needed.

## Keep the bootloader unlocked

Locking it with ExpressiveOS installed stops the phone from starting.
