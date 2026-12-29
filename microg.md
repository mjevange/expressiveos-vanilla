# microG on ExpressiveOS Vanilla

ExpressiveOS Vanilla ships with no Google apps and no microG. If you want apps that
depend on Google Play services (push notifications, network location, Google sign-in),
you can install microG yourself as a normal app. No root, module or computer is needed.

## Read this first: what microG cannot do YET

microG keeps improving, so check the links for the current state.

- **RCS** (chat features in Google Messages) does not work yet. SMS and MMS do. It is
  being worked on: <https://github.com/microg/GmsCore/issues/2994>
- **Google Wallet / tap to pay** does not work, and there is no date for it:
  <https://github.com/microg/GmsCore/issues/361>
- **Casting** I have tested this my self using unreleased commits, it works, but is not released. The fix is written and waiting to be added to microG:
  <https://github.com/microg/GmsCore/pull/4001>
- **Banking and payment apps:** many work fine, but some check the phone strictly (Play
  Integrity) and may refuse to run. Keep another way to bank
  or pay until you have tried yours.

If you can't do without one of these, use the standard ExpressiveOS build with Google apps.

## Install

### The easy way: with Droid-ify

This way microG gets its updates like any other app.

1. In the browser, download and install **Droid-ify**, an F-Droid store client with a nicer
   UI (<https://github.com/Droid-ify/client/releases>).
2. Turn on microG's own source. Droid-ify already has it: open Repositories in its settings,
   scroll to the very bottom of the list, and tap the check mark next to
   **microG F-Droid repo**.

   <img src="images/microg-droidify-repo.png" alt="Droid-ify's Repositories list, with the check mark next to microG F-Droid repo marked" width="270">

3. Search for **microG**, open **microG Services** and **microG Companion**, and tap **Install**
   at the top of each. Droid-ify installs the latest version. Leave out Services Framework Proxy, see below.

   <img src="images/microg-droidify-search.png" alt="microG Services and microG Companion in Droid-ify" width="270">

### By hand

From the official microG releases page, <https://github.com/microg/GmsCore/releases>
(take the latest release), download two files on the phone:

- **microG Services** (`com.google.android.gms-<version>.apk`)
- **microG Companion** (`com.android.vending-<version>.apk`)

Take the plain files, not the ones with `-hw` or `-user` in the name. Then open **Files**,
go to Downloads, tap the microG Services file, allow Files to install apps when asked, and
install it. Do the same with microG Companion.

You do **not** need GsfProxy (Services Framework Proxy) either way. It is obsolete and
cannot be installed on Android 17.

## Set up

1. **Turn on notifications.** Settings > Apps > microG Services > Notifications > on. This is
   the one thing Self-Check doesn't ask for by itself.
2. Open **microG Settings** from the app drawer and tap **Self-Check**. Tap every line that
   is not ticked and allow what it asks for, for example display over other apps, ignoring
   battery optimisations, and location ("Allow all the time").
3. If you want push notifications: in microG Settings, turn on **Google device registration**
   and **Cloud Messaging**.
4. If you want location from Wi-Fi and mobile networks: turn on the **Location** modules there
   too.

Self-Check should now show every line ticked except two, and both are fine to leave:

- "Play Services Framework (GSF)" stays unticked. It refers to GsfProxy, which is
  obsolete and cannot be installed on Android 17. microG Services covers its job.
- "Permission to interact with work profiles" (see below).

If Android says "Restricted setting": Settings > Apps > microG Services, three-dot menu in the
top right, "Allow restricted settings".

Signature spoofing needs no action: ExpressiveOS grants it to microG automatically.

## After restoring a backup

A restore brings microG back, but not every permission. Run **Self-Check** again and allow what
is unticked, for example display over other apps.

## Getting apps from Google Play

Vanilla has no Play Store, but you can still get the apps that are on it.

**Aurora Store (recommended).** An open source app that downloads apps straight from Google
Play's own library, without Google's Play Store app. Install it from Droid-ify.

- You can use it without a Google account, with one of Aurora's anonymous accounts.
- For apps you have paid for, sign in with your own Google account. Google's terms don't cover
  third-party apps like this, so use your own account at your own risk.
- It also updates the apps you installed with it.

**Google's own Play Store.** It can be installed on top of microG, in place of microG Companion.
It is not part of this guide. If you want the Play Store and Google's apps to work out of the box,
the standard ExpressiveOS edition with Google apps is the better choice.

Aurora Store does not need microG. Many apps from Google Play do, though: without microG they may
complain that Google Play services are missing, or get no notifications. Apps you installed before
microG may need to be reinstalled to receive push notifications.

For open source apps, use Droid-ify.

## Work profiles (optional)

The "work profiles" line in Self-Check only matters if you use a work profile
(for example with Shelter, or a company profile). Install microG in the work profile
too, allow cross-profile interaction for it in the profile's admin app, then tap the
Self-Check line and allow it.

## Root manager note

Vanilla builds ship the Wild kernel with BakaSU. microG does not need root. If you use
the root manager, install it from the BakaSU v1.0.0 release
(<https://github.com/Baka-SU/BakaSU/releases/tag/v1.0.0>), and do not use its "Direct install"
button on these builds.

## Removing microG

Uninstall microG Services and microG Companion from Settings > Apps. Nothing in the
system is changed by installing them.
