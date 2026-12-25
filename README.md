# Beacon releases

Beacon is a player for Android TV, Google TV and Fire TV that plays your own IPTV subscription like a cable box. It includes no channels: you need a subscription from a TV provider.

This repository holds only the finished app. Beacon isn't in an app store, so you install it yourself, which is called sideloading. You only do this once: after that, Beacon finds its own updates.

## Screenshots

![The TV guide: channels with their numbers, what's on, and a live preview](screenshots/guide.png)

| Sports | Several channels at once |
|---|---|
| ![Games on your channels, with the teams you follow first](screenshots/sports.png) | ![Four channels side by side, one with sound](screenshots/multiview.png) |
| **Movies and series** | **Search** |
| ![A movie's page, with a button to resume it](screenshots/movie.png) | ![Search results for movies, next to the on-screen keyboard](screenshots/search.png) |

The channels, games and movies are made up. Beacon shows what your own provider offers.

## Features

### Live TV

- **A guide like a cable box:** a fast grid with channel numbers, logos, picture quality and a live preview. Open a program for its details.
- **Change channels your way:** up and down, by number, or from the channel list. Back returns you to the list you came from.
- **Several channels at once:** watch 2 to 4 side by side and move the sound between them with the arrows. TVs with 2 GB of memory or less, such as Fire TV Sticks, show two.
- **Pause and rewind live TV:** go back 10 seconds, skip ahead 30, or jump back to live.
- **Sports:** see the games on your own channels, by sport: what's on now, later today and in the next days. Follow a team to have its games listed first.
- **Backup sources:** when a channel stops, another source for it takes over, and Beacon goes back once the first one works again.
- **Picture-in-picture:** keep watching in a small window while you use other apps, on TVs that have it.

### Your channels, your numbers

- **Works with what you have:** a Stalker portal, an M3U playlist or an Xtream Codes login. Use several together, and mix their channels in one lineup.
- **Your own lineup:** import a channel list from your phone, a USB drive or a link to keep the numbers you know. Beacon finds the matching channels, and you check the ones it isn't sure about.
- **Easy to correct:** add, renumber, rename, reorder and remove channels. If one plays the wrong thing, hold OK on it and choose another source.
- **Favorites, groups and recent channels:** find what you watch quickly, and hide what you don't.
- **Your own guide:** add XMLTV guide links if your provider's guide is missing or incomplete, and shift the times if they're off.

### Movies and series

- **Browse by category**, with posters and favorites.
- **Continue watching:** pick up where you stopped. The next episode starts by itself, unless you cancel it.
- **One search** for channels, programs, movies and series, by typing or by voice.

### Picture and sound

- **Three video players:** ExoPlayer, VLC and MPV. If ExoPlayer can't play a channel, Beacon switches to VLC by itself and remembers it.
- **Audio language:** pick a track once, and Beacon uses that language on other channels and movies too.
- **Picture size:** original, zoom, stretch or 4:3, remembered for each channel.
- **Smoother motion:** Beacon can match the TV's refresh rate to the picture. It's off at first.

### Made for the living room

- **Set up from your phone:** scan a code on the TV and type there instead of with the remote.
- **Profiles for up to five people:** each has their own favorites, lineup, history and audio language.
- **On your TV's home screen:** open a recent channel, or carry on with a movie, without opening Beacon first.
- **Backup and restore:** Beacon makes a backup every day. Take one along on a USB drive or your phone to set up a new TV.
- **Updates from inside the app:** Beacon tells you when there's a new version.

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

3. Scroll down to **Assets** and select the `.apk` file for your device. Ignore the two **Source code** files: GitHub adds them to every release, and they hold only this page and its pictures, not the app.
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
