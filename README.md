# LWS Kiosk

LWS Kiosk turns an Android tablet or TV into a single-purpose kiosk for one web app (PWA). It shows the web app full screen, acts as the tablet's home screen, and keeps people from leaving it. The only way out is a hidden corner tap (on a TV, five presses of Back on the remote) followed by an admin PIN.

- Android 7.0 or newer
- One small APK with no third-party libraries, no account and no tracking
- Package name: `com.lexwebstudio.kiosk`

## Download

**[Download LWS Kiosk (APK)](https://raw.githubusercontent.com/LWS-Root/lws-kiosk/main/download/lws-kiosk.apk)**

Open that link in the tablet's browser. The current version is **1.2.1**; its checksum is under [Checking a download](#checking-a-download).

## How strong the lock is

Android only lets an app fully lock a device when that app is the **device owner**. LWS Kiosk works without it, but the lock is weaker.

| | Home app only | Screen pinning (default) | Device owner |
|---|---|---|---|
| Full screen, no browser bar | Yes | Yes | Yes |
| Home button returns to the kiosk | Yes | Yes | Yes |
| Recents and app switching blocked | No | Yes | Yes |
| Notification shade blocked | No | Yes | Yes |
| Person at the tablet can undo it | Yes | Yes, with the button hold or swipe Android describes when it pins | No |
| Survives a restart without anyone tapping | Yes | No, Android asks to pin again | Yes |
| Needs a computer once to set up | No | No | Yes |

For an unattended tablet in a public place, use device owner. A TV is different: see [TVs](#tvs-android-tv-and-google-tv).

## Install

1. On the tablet, open the [download link](https://raw.githubusercontent.com/LWS-Root/lws-kiosk/main/download/lws-kiosk.apk) in a browser and download the APK.
2. Open the downloaded file. Android asks to allow the browser to install apps; allow it, then install. Google Play Protect may show a warning for an app it has not seen before.
3. Open **LWS Kiosk**, tap **Set up**, and enter the web app's address and an admin PIN.
4. Tap **Save and start kiosk**. Android asks to pin the app; accept.
5. Open the settings again (tap the top-left corner five times, then enter the PIN) and tap **Make LWS Kiosk the home app**.

## TVs (Android TV and Google TV)

LWS Kiosk also runs on a TV or TV box, for a screen such as a menu board or a dashboard. Everything is done with the remote.

**Install.** A TV has no browser to download with. Either install a downloader app from the TV's app store and open the download address in it, or install from a computer with `adb install lws-kiosk.apk`. LWS Kiosk then shows among the TV's apps.

**Set up with the remote.**

1. Open **LWS Kiosk** and press **OK** on **Set up**.
2. Move with the arrows. The row in the blue frame is the one **OK** acts on: it flips a switch, opens a list, or opens the on-screen keyboard for a text field.
3. Type with the on-screen keyboard, then press **Back** once to close it. If you press Back again with changes not yet saved, the app asks before it leaves.
4. Go down to **Save and start kiosk** and press **OK**.

**Open the settings again:** press **Back** five times quickly, then enter the PIN.

**The lock on a TV.** A TV has no screen pinning, and its own home screen stays the home app. So without device owner, a TV is not locked: the Home button on the remote leaves the kiosk, and after a power-on the TV shows its own home screen. For a TV that people cannot take out of the kiosk, make the app the device owner as described below. The TV must have no accounts on it, which on Google TV means setting it up as a basic TV without signing in. Most TVs offer debugging over the network instead of USB: turn it on in the developer options, then run `adb connect <the TV's address>` before the `dpm` command. As device owner, the kiosk opens by itself after the TV starts, and the Home button stays in it.

**The web app has to work with arrow keys.** There is no pointer. The remote's keys go to the page: the arrows move between its links, buttons and fields, and OK presses the one in focus. How well that goes depends on the page and on the TV, so try your web app before you rely on it. A page that only reacts to touch or a mouse cannot be operated; a page that is only shown, such as a menu board, needs nothing.

## Full lock: make the app the device owner

Android refuses this if the tablet has any account on it (Google or otherwise), so do it on a new or factory-reset tablet before adding accounts, or remove the accounts first.

1. Install the APK as above.
2. On the tablet, turn on Developer options and USB debugging.
3. Connect the tablet to a computer that has [adb](https://developer.android.com/tools/adb) and run:

   ```
   adb shell dpm set-device-owner com.lexwebstudio.kiosk/.KioskAdminReceiver
   ```

4. Open LWS Kiosk. The settings screen now shows **Fully locked**. USB debugging can be turned off again.

As device owner the app also makes itself the home app, removes the lock screen (if no screen lock is set) so the tablet starts straight into the kiosk, and blocks safe mode.

To undo it, open the settings and tap **Remove device owner**. Until then Android will not let the app be uninstalled.

**If the PIN is lost**, there are two ways back in without wiping the tablet:

- If the tablet uses a settings file (see Remote settings), put a new `pin` in the file.
- From a computer that the tablet already trusts for USB debugging, run `adb shell am broadcast -n com.lexwebstudio.kiosk/.RecoveryReceiver -a com.lexwebstudio.kiosk.RESET_PIN`. This removes the PIN; tap the exit corner five times (on a TV, press Back five times) and set a new one. Android accepts this command only over USB debugging, not from a web page or another app.

Otherwise the only way is a factory reset from the tablet's recovery menu. On a device-owner tablet Android refuses `pm clear` and uninstalling, so those do not help.

### Setting up many tablets with a QR code

A factory-reset tablet running Android 9 or newer can be set up as a kiosk without a computer: tap the welcome screen six times, connect to Wi-Fi, and scan a QR code that contains this JSON.

```json
{
  "android.app.extra.PROVISIONING_DEVICE_ADMIN_COMPONENT_NAME": "com.lexwebstudio.kiosk/.KioskAdminReceiver",
  "android.app.extra.PROVISIONING_DEVICE_ADMIN_PACKAGE_DOWNLOAD_LOCATION": "https://raw.githubusercontent.com/LWS-Root/lws-kiosk/main/download/lws-kiosk.apk",
  "android.app.extra.PROVISIONING_DEVICE_ADMIN_SIGNATURE_CHECKSUM": "SbPUWsNmdDuoMKJT_7egxm93MBSNIpawcyrCnqPDiUw",
  "android.app.extra.PROVISIONING_LEAVE_ALL_SYSTEM_APPS_ENABLED": true,
  "android.app.extra.PROVISIONING_ADMIN_EXTRAS_BUNDLE": {
    "url": "https://app.example.com",
    "pin": "1234",
    "remoteUrl": "https://example.com/kiosk/settings.json",
    "updateUrl": "https://example.com/kiosk/update.json"
  }
}
```

The checksum is the SHA-256 of the APK's signing certificate, in URL-safe base64 without padding. Every entry in the extras bundle is optional; anyone who can read the QR code can read the PIN. With `remoteUrl` alone a tablet gets all its settings from the settings file (see below).

This path has not been tested on a physical tablet yet.

## Settings

| Setting | What it does |
|---|---|
| Address of the web app | The page the kiosk opens. `https://` is added if you leave it out. |
| Stay on this site | Blocks pages on any other site. On by default. |
| Other sites to allow | Sites the web app needs to open as pages, such as a sign-in or payment provider. Each entry also allows its subdomains. |
| Admin PIN | At least 4 digits. Wrong guesses are slowed down after five tries. |
| Use screen pinning | The lock used when the app is not the device owner. |
| Allow the power menu | Device owner only. Off means a long press on the power button does nothing. |
| Corner to tap 5 times | Where the hidden way into the settings is. With a remote it is five quick presses of Back instead. |
| Keep the screen on | Stops the tablet from sleeping while the kiosk is showing. |
| Orientation | Follow the tablet, landscape or portrait. |
| Minutes without a touch | Returns to the start page after that long without a touch or key press. Can also sign out and clear site data. |
| Brightness | A fixed screen brightness in percent, or 0 to leave it to the tablet. |
| Minutes before the screen goes dark | Blacks the screen out at the lowest brightness after that long without a touch or key press. The next touch or key press wakes it and is not passed to the page. |
| Camera and microphone, Location | Off by default. When on, only allowed sites can use them. |
| File and photo uploads | Off by default. Lets a page's file field open the tablet's file picker, or its camera for a photo. On a fully locked tablet these two apps are added to the lock so Android will show them. |
| Remote settings | The address of a settings file (see below). |
| Updates | The address of the update file, filled in with the official one (see below), and whether to install without asking. |

Links that would open another app (`tel:`, `mailto:`, `intent:`, app store links), downloads and the long-press text menu are always blocked.

A site that asks for a user name and password (HTTP basic sign-in) gets a prompt once; the answer is saved so the kiosk does not stop there after a restart. **Clear site data** forgets it.

A local server with a certificate from your own certificate authority works once that authority's certificate is installed on the tablet (Android settings, Security, Install a certificate). Certificates Android does not trust are still refused.

## Remote settings

To change many tablets at once, or without walking to them, host a settings file and enter its address under **Remote settings**. Each tablet fetches the file when it starts and every 15 minutes, and what the file says replaces the tablet's own settings. Settings the file leaves out stay as they are on the tablet.

```json
{
  "url": "https://app.example.com",
  "extraHosts": ["accounts.example.com", "pay.example.com"],
  "restrictToSite": true,
  "pin": "4821",
  "keepScreenOn": true,
  "orientation": "landscape",
  "brightness": 80,
  "dimMinutes": 30,
  "idleMinutes": 5,
  "clearOnIdle": false,
  "allowCamera": false,
  "allowLocation": false,
  "allowUploads": false,
  "screenPinning": true,
  "allowPowerMenu": false,
  "exitCorner": "top-left",
  "updateUrl": "https://example.com/kiosk/update.json",
  "autoUpdate": true
}
```

`orientation` is `auto`, `landscape` or `portrait`. `exitCorner` is `top-left`, `top-right`, `bottom-left` or `bottom-right`. The settings screen shows when the file was last fetched and lists any entry it did not understand.

- Whoever can change this file controls the tablets, and whoever can read it can read the PIN. Host it over `https` at an address you do not publish, or leave `pin` out and set it on each tablet.
- This is also the way back in after a forgotten PIN: put a new `pin` in the file.
- Camera, microphone and location still need Android's permission. A device-owner tablet grants it by itself; on any other tablet someone has to open the settings once and save.

## Updates

The app keeps itself up to date. From version 1.2.1 the address of the official releases is built in, so there is nothing to enter:

```
https://raw.githubusercontent.com/LWS-Root/lws-kiosk/main/download/update.json
```

It shows under **Updates** in the settings. Clear the field and save to turn updates off. Versions 1.2.0 and older have no address built in: download and install the current version once, and it updates itself from then on.

To run your own update channel instead, host the APK together with a small update file like this one and enter its address:

```json
{
  "versionCode": 4,
  "versionName": "1.2.1",
  "apkUrl": "lws-kiosk-1.2.1.apk",
  "sha256": "the SHA-256 of the APK, as 64 hex characters"
}
```

`apkUrl` can be a full address or a file name next to the update file. Kiosks check when they start and every six hours, download a version newer than their own, and check it against `sha256`.

| Device | What happens |
|---|---|
| Device owner | Installs by itself once nobody has touched the kiosk for five minutes, then reopens the kiosk. |
| Android 12 or newer, not device owner | Installs by itself the same way, once you have allowed it (see **Allowing updates** below). Until then, an update waits for an admin to tap **Install** in the settings. |
| Android 11 or older, not device owner | Each update needs an admin to tap **Install** in the settings and confirm Android's prompt. |

A check that cannot connect, for example because the network was not up yet, is repeated ten minutes later.

Android refuses any update that is not signed with the same key as the installed app, so a file someone has tampered with cannot replace it.

### Allowing updates

Without device owner, Android 12 and newer let an app install its own updates silently only after "Install unknown apps" was switched on for it. The settings offer this the first time they open: choose **Open the setting** and allow LWS Kiosk. Later, the same switch is under **Tools**, **Let the kiosk install its updates by itself**. From a computer, this does the same:

```
adb shell appops set com.lexwebstudio.kiosk REQUEST_INSTALL_PACKAGES allow
```

LWS Kiosk only ever installs its own updates.

### Opening by itself

After an update the app has to be opened again. A kiosk that is the home app comes back by itself, because Android shows the home app after an update and after a restart. A TV keeps its own home screen, and so does a tablet where you did not make LWS Kiosk the home app. There, Android lets an app open its own screen only if it is the device owner, or if you allowed it to "display over other apps":

- In the settings, under **Tools**, choose **Let the kiosk open by itself after a restart or update**, find LWS Kiosk in the list and switch it on.
- Some TVs have no screen for that. From a computer, this does the same: `adb shell appops set com.lexwebstudio.kiosk SYSTEM_ALERT_WINDOW allow`

LWS Kiosk uses this only to open itself; it never draws over another app. Without it, the device shows its own home screen after an update or a restart until someone opens LWS Kiosk again.

## What it cannot do

- Without device owner, a person can get out of the kiosk. See the table above. On a TV there is no lock at all without device owner.
- On a TV the web app is operated with the remote's arrow keys. There is no pointer.
- Holding the power button for about ten seconds still forces the tablet off. No app can prevent that.
- The web app runs in Android System WebView, not Chrome. Service workers and offline caching work; web push notifications and Google sign-in inside the page do not.
- Downloads, PDF viewing and printing from the page are not supported.
- Uploads take files and photos; recording video for upload is not supported.
- With uploads on, the person at the kiosk can browse the files stored on the tablet in the file picker, and photos they take stay in the app's private storage for up to a day. Keep nothing private on a kiosk tablet.
- "Stay on this site" covers pages and links. It does not filter the images, scripts or embedded frames a page loads.

## Checking a download

| Version | SHA-256 of `lws-kiosk.apk` |
|---|---|
| 1.2.1 | `b6d67a62db8851734e8b6a84ebc24be8ca28de1b5cf520dfd8233edf7200b6b3` |
| 1.2.0 | `12320ff88abcc705a01cdecffe6b2c29b0396ee9370a979b8d6f3f74979142d8` |
| 1.1.0 | `4f06902c513098bfcefa5b6a6296d6eb18380b6527d3b78e25d59755c048e06a` |

All official builds are signed with the same key; the SHA-256 of the signing certificate is:

```
49b3d45ac366743ba830a253ffb7a0c66f7730148d2296b0732ac29ea3c3894c
```

`apksigner verify --print-certs lws-kiosk.apk` shows it. Android refuses to install an update signed with any other key over an installed copy.

## Source code

This repository holds the app to download (in `download/`) and this guide. The source code is not published here yet.
