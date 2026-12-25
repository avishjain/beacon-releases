# Beacon releases

Beacon is a player for Android TV, Google TV and Fire TV that plays your own IPTV subscription like a cable box. It includes no channels: you need a subscription from a TV provider.

This repository holds only the finished app. Beacon isn't in an app store, so you install it yourself, which is called sideloading. You only do this once: after that, Beacon finds its own updates.

## Features

**Live TV**

- **A guide like a cable box:** a fast grid with channel numbers, logos and a live preview
- **Several channels at once:** watch 2 to 4 side by side, or two on a Fire TV Stick
- **Pause and rewind live TV**, then jump back to live
- **Sports:** the games on your own channels, by sport, with the teams you follow first
- **Backup sources:** when a channel stops, another source for it takes over

**Your channels, your numbers**

- **Works with what you have:** a Stalker portal, an M3U playlist or an Xtream Codes login, or several of them together
- **Your own lineup:** import a channel list to keep the numbers you know, or build one from your provider's channels
- **Favorites, groups and recent channels**, and a way to hide the channels you don't want

**Movies and series**

- **Continue watching:** pick up where you stopped, and go straight on to the next episode
- **One search** for channels, programs, movies and series

**Made for the living room**

- **Set up from your phone:** scan a code instead of typing with the remote
- **Profiles** for up to five people, each with their own favorites, lineup and history
- **Three video players:** if one can't play a channel, Beacon can switch to another by itself
- **Backup and restore**, also to move to a new TV
- **Updates from inside the app**

What works depends on your provider and your TV. For example, watching several channels at once needs an account that allows several streams.

## Before you start

**Check that your device can run Beacon.** It needs Android 9 or later, or a Fire TV with Fire OS 7 or later.

Some newer Fire TV Sticks run Vega OS instead of Fire OS, and can't install Beacon at all. They include the Fire TV Stick 4K Select and the 2026 Fire TV Stick HD. To check, open **Settings > My Fire TV > About**: a software version that starts with "1." means Vega OS.

**Pick the right file.** Each [release](../../releases/latest) has two:

| Device | File name ends in |
|---|---|
| Most Fire TV Sticks | `armeabi-v7a.apk` |
| 64-bit TVs | `arm64-v8a.apk` |

Not sure? Try `armeabi-v7a` first. If the device won't install it, use the other one.

## Install on a Fire TV

1. From the Fire TV's app store, install **Downloader** by AFTVnews.
2. Open **Settings > My Fire TV > About**, and press OK on the device's name seven times, until it says you're a developer.
3. Press Back, then open **Developer options > Install unknown apps** and turn on **Downloader**.
4. Follow [Download Beacon](#download-beacon) below.

If Downloader isn't in the list in step 3, open it once, restart the Fire TV and look again. If it's still missing, [install from a computer](#install-from-a-computer) instead.

## Install on Android TV or Google TV

Menu names differ a little between brands.

1. From Google Play on the TV, install **Downloader** by AFTVnews.
2. In the TV's settings, find **Security & restrictions > Unknown sources** and turn on **Downloader**. It's usually under **Apps**, **Privacy** or **Device Preferences**. If you can't find it, carry on: the TV asks for this permission when you install.
3. Follow [Download Beacon](#download-beacon) below.

## Download Beacon

1. Open Downloader. If it asks for access to files, allow it.
2. Enter this address and select **Go**:

   ```
   github.com/avishjain/beacon-releases/releases/latest
   ```

3. Scroll down to **Assets** and select the file for your device.
4. When the download finishes, select **Install**.
5. Open Beacon from your apps, and add your provider's details.

You can then delete the downloaded file in Downloader to free up space.

## Install from a computer

This needs [adb](https://developer.android.com/tools/releases/platform-tools) on a computer on the same network as the TV.

1. On the computer, download the file for your device from [Releases](../../releases/latest).
2. On a Fire TV, show the developer options as in step 2 of [Install on a Fire TV](#install-on-a-fire-tv), then turn on **ADB debugging** there. On other TVs, press OK seven times on the build number in the settings' About page, then turn on **USB debugging** or **Network debugging** in the developer options.
3. Find the TV's IP address in its network settings, and connect to it. Accept the question that appears on the TV:

   ```bash
   adb connect <tv-ip>:5555
   ```

4. Install the file you downloaded:

   ```bash
   adb install -r <file>.apk
   ```

5. Turn debugging off again on the TV.

Some TVs offer only **Wireless debugging**. There, choose to pair with a code, run `adb pair <tv-ip>:<port>` with the address the TV shows, then connect with the port on the Wireless debugging page instead of 5555.

## Updates

Beacon looks here for new versions by itself. To update, open **Settings > About this device** in Beacon and select **Update Beacon**. The first time, the TV asks you to allow Beacon to install apps.

Versions up to 1.1.0 don't look for updates. Install the next version over them with the steps above; your channels and settings stay.

## If it doesn't install

- **"App not installed" or "There was a problem parsing the package":** try the other file. If neither works, check that the device meets the requirements above.
- **Not enough space:** remove apps you don't use, then try again.
- **The TV says installing from this source isn't allowed:** go back to the unknown apps setting and turn on Downloader.

Only install Beacon from this page. Copies from elsewhere may have been changed.
