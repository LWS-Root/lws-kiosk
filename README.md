# LWS Kiosk

LWS Kiosk turns an Android tablet or TV into a single-purpose kiosk for one web app (PWA). It shows the web app full screen, acts as the tablet's home screen, and keeps people from leaving it. The only way out is a hidden corner tap (on a TV, five presses of Back on the remote) followed by an admin PIN.

- Android 7.0 or newer
- Prints the tickets of a web app made for it on a receipt printer: network, USB or Bluetooth
- One small APK with no account and no tracking
- Package name: `com.lexwebstudio.kiosk`

## Download

**[Download LWS Kiosk (APK)](https://raw.githubusercontent.com/LWS-Root/lws-kiosk/main/download/lws-kiosk.apk)**

Open that link in the tablet's browser. The current version is **1.6.0**; its checksum is under [Checking a download](#checking-a-download).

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
3. Open **LWS Kiosk** and tap **Set up**. Choose **Standard lock** to finish on the tablet in a few minutes, or **Full lock** if you have a computer at hand (see below).
4. Follow the steps: the web app's address and which way round the screen should be (follow the tablet, landscape or portrait), an admin PIN, and then what keeps the kiosk running by itself. That last step has a button for each thing Android wants your permission for: letting updates install without asking, and making LWS Kiosk the home app. You can skip them and do them later in the settings.
5. Tap **Start kiosk**. Android asks to pin the app; accept.

Nothing is saved until **Start kiosk**, so leaving set-up half way leaves the tablet as it was. To open the settings afterwards, tap the top-left corner five times, then enter the PIN.

## TVs (Android TV and Google TV)

LWS Kiosk also runs on a TV or TV box, for a screen such as a menu board or a dashboard. Everything is done with the remote.

**Install.** A TV has no browser to download with. Either install a downloader app from the TV's app store and open the download address in it, or install from a computer with `adb install lws-kiosk.apk`. LWS Kiosk then shows among the TV's apps.

**Set up with the remote.**

1. Open **LWS Kiosk** and press **OK** on **Set up**, then choose **Standard (no lock)** or **Full lock**.
2. Move with the arrows. The item in the bright blue frame is the one **OK** acts on: it flips a switch, presses a button, or opens the on-screen keyboard for a text field.
3. Type with the on-screen keyboard. Its confirm key moves on to the next step. **Back** closes the keyboard, and pressing it again goes one step back.
4. On the last step, press **OK** on **Start kiosk**.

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

4. If you chose **Full lock** in set-up, its first step shows these instructions, waits for the command and moves on by itself when it has worked. On a kiosk that is already set up, the settings now show **Fully locked**. USB debugging can be turned off again.

As device owner the app also makes itself the home app, removes the lock screen (if no screen lock is set) so the tablet starts straight into the kiosk, and blocks safe mode.

To undo it, open the settings and tap **Remove device owner**. Until then Android will not let the app be uninstalled.

**If the PIN is lost**, there are two ways back in without wiping the tablet:

- If the tablet uses a settings file (see Remote settings), put a new `pin` in the file.
- From a computer that the tablet already trusts for USB debugging, run `adb shell am broadcast -n com.lexwebstudio.kiosk/.RecoveryReceiver -a com.lexwebstudio.kiosk.RESET_PIN`. This removes the PIN; tap the exit corner five times (on a TV, press Back five times) and set a new one. Android accepts this command only over USB debugging, not from a web page or another app.

Otherwise the only way is a factory reset from the tablet's recovery menu. On a device-owner tablet Android refuses `pm clear` and uninstalling, so those do not help.

### Setting up many tablets with a QR code

A factory-reset tablet running Android 9 or newer can be set up as a kiosk without a computer: tap the welcome screen six times, connect to Wi-Fi, and scan a QR code.

**The ready-made code.** This code holds only the download address and the checksum below, with no settings, so it works for every version. After the scan the tablet downloads LWS Kiosk and makes it the device owner; then open LWS Kiosk and follow the full-lock set-up steps.

![QR code that sets up a factory-reset tablet with LWS Kiosk](download/full-lock-qr.png)

**A code of your own** can also carry settings, so a tablet comes up already configured. Make a QR code from this JSON with any QR code maker:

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

The settings have seven sections: **Web app**, **Lock**, **Screen**, **Printer**, **Network**, **Updates** and **Reset**. On a tablet or TV they are a list on the left, each with what is set now under its name, and the settings of the chosen section are on the right. On a narrow screen the sections are a strip across the top. What you entered in another section is kept until you save or close. With a remote, up and down move through the sections, right or OK goes into one, and left comes back. Switches are for what is on or off, and take effect when you save. Buttons do something right away, such as checking for an update or opening one of Android's own screens. **Save and start kiosk** stays in view at the bottom.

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
| Load the web app afresh every day at | A time of day at which the kiosk loads its start page again. Empty by default. |
| Brightness | A fixed screen brightness in percent, or 0 to leave it to the tablet. |
| Minutes before the screen goes dark | Blacks the screen out at the lowest brightness after that long without a touch or key press. The next touch or key press wakes it and is not passed to the page. |
| Closed hours | Two times of day. The screen goes dark at the first and comes back at the second (see [Closed hours and the daily reload](#closed-hours-and-the-daily-reload)). Empty by default. |
| Camera and microphone, Location | Off by default. When on, only allowed sites can use them. |
| File and photo uploads | Off by default. Lets a page's file field open the tablet's file picker, or its camera for a photo. On a fully locked tablet these two apps are added to the lock so Android will show them. |
| Receipt printer | The printer that a web app made for LWS Kiosk prints its tickets on (see [Receipt printer](#receipt-printer)). Off by default. |
| Wi-Fi, network and Bluetooth | In the **Network** section. Rows that open Android's own Wi-Fi settings, Bluetooth settings, or all of its settings (see [Wi-Fi, network and Bluetooth](#wi-fi-network-and-bluetooth)). |
| Remote settings | The address of a settings file (see below). |
| Updates | The address of the update file, filled in with the official one (see below), and whether to install without asking. |

Links that would open another app (`tel:`, `mailto:`, `intent:`, app store links), downloads and the long-press text menu are always blocked. A page can play sound, such as a chime for a new order, without anyone touching the screen first.

**Erase set-up and start again**, in the red box of the **Reset** section, puts the kiosk back to how it was before set-up: the address, the PIN and every setting, the printer included, are removed and the web app is signed out, and set-up opens again. It keeps the update address, so the kiosk goes on updating. A tablet that is the device owner stays the device owner; removing that is a separate button.

A site that asks for a user name and password (HTTP basic sign-in) gets a prompt once; the answer is saved so the kiosk does not stop there after a restart. **Clear site data** forgets it.

A local server with a certificate from your own certificate authority works once that authority's certificate is installed on the tablet (Android settings, Security, Install a certificate). Certificates Android does not trust are still refused.

### Wi-Fi, network and Bluetooth

The kiosk uses the connections of the tablet or TV; it has no network settings of its own. To join a Wi-Fi network, change a network setting or pair a Bluetooth device on a locked kiosk, open the kiosk's settings (the corner taps or the Back presses, then the PIN) and go to the **Network** section. **Wi-Fi settings**, **Bluetooth settings** and **All Android settings** open Android's own screens. This works with the standard lock and with the full lock: the lock pauses while Android's settings are open, and starts again when you come back to the kiosk with Back or Home. On a fully locked device Android can show its lock screen first; swipe it away. A wired network needs no settings in most cases.

These screens are behind the admin PIN on purpose: from Android's settings a person can change the network and leave the kiosk.

## Receipt printer

A web app that is made for LWS Kiosk, such as the kitchen screen of an LWS Restaurant site, can print its tickets on a receipt printer connected to the tablet or TV. A web page cannot reach a printer by itself, so the kiosk does it: the page hands the finished ticket to the kiosk, and the kiosk sends it to the printer.

Set the printer up in the settings, in the **Printer** section:

1. **Connection**: how the printer is connected (see the table).
2. Choose the printer: type its network address or press **Find printers on this network**, or press **Choose the USB printer** or **Choose the Bluetooth printer**.
3. **Printer language** and **Paper width** (80 mm or 58 mm).
4. Press **Print a test ticket**. It prints with what is on the screen, so you can try a printer before you save. The last line of digits must end at the right edge of the paper.
5. Save.

| Connection | How | Good to know |
|---|---|---|
| Network (Ethernet or Wi-Fi) | The printer's address on the network, such as `192.168.1.50`. Port 9100 unless you add another (`192.168.1.50:9101`). | The printer and the kiosk must be on the same network. Give the printer a fixed address in the router, or the kiosk loses it when the address changes. Most printers print their address when you hold the feed button while switching them on. |
| USB | Plug the printer in and choose it from the list. Android asks whether LWS Kiosk may use it. | Tick "always" if Android offers it, so the kiosk can print again after a restart without anyone answering. The tablet needs a USB port that takes devices (USB host, often with an OTG adapter). |
| Bluetooth | Pair the printer in Android's Bluetooth settings first, then choose it from the list. | For printers with classic Bluetooth (serial port). Printers that only have Bluetooth Low Energy are not supported. |

| Printer language | For |
|---|---|
| ESC/POS | Epson and most other receipt printers (Bixolon, Citizen, Xprinter, Munbyn, Rongta and similar). |
| Star | Star printers that take text commands: TSP650II, TSP700II, mC-Print, mPOP, TSP100IV. |
| Star graphic | Star TSP100, TSP100II and TSP100III, which print pictures only. |

What the kiosk takes care of:

- Only the kiosk's own site can print: the site of the web app's address, not a page on another site and not a frame inside a page.
- Every ticket has a job number from the web app, and a job number is printed one time. If the web app asks again for a ticket that was already sent, nothing is printed twice. The last 300 job numbers are remembered, also across a restart.
- If the connection stops in the middle of a ticket, the web app is told that the ticket possibly printed, and the kiosk does not send it again by itself.
- With ESC/POS on a network printer, the kiosk asks the printer before each ticket and tells the web app when the paper is out or the cover is open. Other connections and languages only tell whether the printer can be reached.

Printing came with version 1.4.0, and version 1.5.0 added it for devices with an old Android System WebView (before version 82), such as kitchen tablets without Play Store. It was tested with simulated network printers, on WebView 74 and WebView 83; USB and Bluetooth have not been tested with real printers yet. Print a test ticket before you rely on it.

### For web developers

On pages of the kiosk's own site, the top frame has an object `window.LWSKioskPrinter` from the moment the page starts. (The user agent also contains `LWSKiosk/<version>`.) It takes requests with `postMessage(text)` and answers through its `message` event; both are JSON text, and an answer carries the `id` of its request.

```js
const printer = window.LWSKioskPrinter;
printer.addEventListener("message", (event) => console.log(JSON.parse(event.data)));
printer.postMessage(JSON.stringify({ v: 1, id: "1", type: "status" }));
```

| Request | Answer |
|---|---|
| `{ v: 1, id, type: "status" }` | `{ v: 1, id, type: "status", configured, ready, name, language, paperWidth, error }`. `language` is `escpos`, `star` or `star-graphic`; `paperWidth` is 80 or 58 (48 or 32 letters in a line). `error`, when not ready: `not_configured`, `offline`, `permission`, `paper`, `cover`. |
| `{ v: 1, id, type: "print", jobId, language, data }` | `{ v: 1, id, type: "print", result, error }`. `data` is the ticket's bytes in the printer's language, as base64. `language` must be the one from the status. |

`result` is `sent` (the whole ticket went to the printer), `failed` (nothing was printed: safe to try again with the same `jobId`) or `unknown` (the ticket possibly printed: let a person decide). `error` adds the reason: the words above, or `language_mismatch`, `bad_request`. The kiosk answers a print request within about 20 seconds. Use one `jobId` for one ticket, and a new one when a person asks for another copy.

The kiosk sends the bytes as they are. The web app makes the ticket: the text, its layout and the commands of the printer language.

#### Old web views (before version 82)

Android System WebView older than version 82 cannot add the object. There the kiosk hands the page a message port instead, each time a page of its own site has loaded:

- The page gets one `message` event on `window`. `event.data` is the text `LWSKioskPrinter`, `event.ports[0]` is the port, `event.source` is `null` and `event.origin` is empty.
- The page sends the same JSON requests with `port.postMessage(text)` and reads the answers from the port's `message` event.
- The kiosk sends the message to the page's own origin only. A page of another site and a frame get no port.
- Take the message only when the user agent contains `LWSKiosk/` and `event.source` is `null`. A message that has a window comes from a web page, not from the kiosk.
- The port comes after the page has loaded, a moment later than the object would. Wait for it before the first ticket. A new page gets a new port; a jump to another `#` place of the same page keeps the one it has.

```js
window.addEventListener("message", (event) => {
  if (event.data !== "LWSKioskPrinter" || event.source || !event.ports[0]) return;
  const port = event.ports[0];
  port.onmessage = (answer) => console.log(JSON.parse(answer.data));
  port.postMessage(JSON.stringify({ v: 1, id: "1", type: "status" }));
});
```

A web view gets the object or the port, never both.

### Closed hours and the daily reload

Both are set with 24-hour times such as `22:30` and `07:00`, and both are off until you enter a time. The settings show what the tablet's clock says: the times follow that clock.

**Closed hours** are in the **Screen** section. From the first time to the second, the screen is dark at its lowest brightness; the hours may run past midnight. A touch or key press wakes the screen for a minute. At the second time the screen comes back by itself.

On a fully locked tablet (device owner, Android 9 or newer) you can also choose **Switch the screen off in these hours**. The screen then sleeps as if the power button was pressed, and an alarm wakes it at the second time. If someone wakes it in between, the app shows for about a minute and the screen sleeps again. Try it once before you rely on it: this has only been tested on an emulator, and some devices may not wake by themselves. While the hours last, the kiosk shortens Android's screen timeout and pauses "stay awake while charging", and puts both back afterwards.

**The daily reload** is in the **Web app** section, under "When nobody is using it". At that time the kiosk loads its start page again, which keeps a web app that runs for weeks from slowing down. It waits until nobody has touched the screen for a minute, and nobody is signed out. If the screen was switched off at that time, the reload happens when it comes back.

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
  "screenOffFrom": "22:30",
  "screenOffUntil": "07:00",
  "screenOffCompletely": false,
  "reloadAt": "04:00",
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

`orientation` is `auto`, `landscape` or `portrait`. `screenOffFrom`, `screenOffUntil` and `reloadAt` are 24-hour times in quotes, or `""` for none. `exitCorner` is `top-left`, `top-right`, `bottom-left` or `bottom-right`. The settings screen shows when the file was last fetched and lists any entry it did not understand.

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

Without device owner, Android 12 and newer let an app install its own updates silently only after "Install unknown apps" was switched on for it. Set-up offers it in its third step, **Keep it running by itself**: press **Allow** and switch LWS Kiosk on. Later, the same button is in the settings under **Updates**, **Let updates install without asking**. From a computer, this does the same:

```
adb shell appops set com.lexwebstudio.kiosk REQUEST_INSTALL_PACKAGES allow
```

LWS Kiosk only ever installs its own updates.

### Opening by itself

After an update the app has to be opened again. A kiosk that is the home app comes back by itself, because Android shows the home app after an update and after a restart. A TV keeps its own home screen, and so does a tablet where you did not make LWS Kiosk the home app. There, Android lets an app open its own screen only if it is the device owner, or if you allowed it to "display over other apps":

- In set-up, or in the settings under **Updates**, choose **Let the kiosk open by itself**, find LWS Kiosk in the list and switch it on.
- Some TVs have no screen for that. From a computer, this does the same: `adb shell appops set com.lexwebstudio.kiosk SYSTEM_ALERT_WINDOW allow`

LWS Kiosk uses this only to open itself; it never draws over another app. Without it, the device shows its own home screen after an update or a restart until someone opens LWS Kiosk again.

## What it cannot do

- Without device owner, a person can get out of the kiosk. See the table above. On a TV there is no lock at all without device owner.
- On a TV the web app is operated with the remote's arrow keys. There is no pointer.
- Holding the power button for about ten seconds still forces the tablet off. No app can prevent that.
- The web app runs in Android System WebView, not Chrome. Service workers and offline caching work; web push notifications and Google sign-in inside the page do not.
- Downloads and PDF viewing are not supported. A page's own print command (`window.print()`) does nothing; receipt printers work through the kiosk (see [Receipt printer](#receipt-printer)).
- A remote settings file cannot set the printer; it is set on the device.
- Uploads take files and photos; recording video for upload is not supported.
- With uploads on, the person at the kiosk can browse the files stored on the tablet in the file picker, and photos they take stay in the app's private storage for up to a day. Keep nothing private on a kiosk tablet.
- "Stay on this site" covers pages and links. It does not filter the images, scripts or embedded frames a page loads.

## Checking a download

| Version | SHA-256 of `lws-kiosk.apk` |
|---|---|
| 1.6.0 | `fa825bee5f241af59ccc9f4dbe7c83e0d7aa8e65de53278638d34827be533805` |
| 1.5.2 | `025df91f375ed8aae217b4887fece528215f796bbca8294685a5c94d176f276e` |
| 1.5.1 | `39068f8c0a14b508935fcf3e10ca364cd17a32c6feda6c0d67bd812a0f9dd1b2` |
| 1.5.0 | `b3a42ee84024cd2bd6a9fe8f1bbd32a3d062d0a364be0e5df7462ee05e295cc8` |
| 1.4.0 | `3d0aceddff94ba1fa055d7c76df8ba6d58d31107bac69786c3ee3344a910c279` |
| 1.3.0 | `70b1bbbdef7da7c5d1e2d9b5cb0d19e3fac90373e908541c67518ddc4a260688` |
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
