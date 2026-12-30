# TVgg

Watch the channels, movies and series of your IPTV provider, with a TV guide. For Android TV, Google TV, Fire TV and Linux computers.

TVgg comes without any channels. You need a provider with an Xtream login or a link to an M3U playlist.

- [Android TV, Google TV and Fire TV](#android-tv-google-tv-and-fire-tv)
- [Linux](#linux)
- [Updates](#updates)
- [Licenses](#licenses)

## Android TV, Google TV and Fire TV

It needs Android 9 (Fire OS 7) or newer. TVgg isn't in the app stores, so your device asks you to allow the installation.

1. Install the app **Downloader** from your device's app store.
2. Allow it to install apps:
   - **Android TV and Google TV:** Settings → Apps → Security & restrictions → Unknown sources → Downloader. On some devices, this is under Settings → Privacy → Security & restrictions.
   - **Fire TV:** Settings → My Fire TV → Developer options → Install unknown apps → Downloader. If Developer options are missing, open About there and press OK on the name of your device seven times.
3. Enter this address in Downloader, and choose Install:
   `https://github.com/GostLy/TVgg-releases/releases/latest/download/TVgg.apk`

Or download [TVgg.apk](https://github.com/GostLy/TVgg-releases/releases/latest/download/TVgg.apk) on a computer and install it with `adb install TVgg.apk`.

## Linux

1. Download [TVgg-x86_64.AppImage](https://github.com/GostLy/TVgg-releases/releases/latest/download/TVgg-x86_64.AppImage).
2. Move it to where it can stay, such as a folder `Applications` in your home folder.
3. Make it executable: in the file's properties, or with `chmod +x TVgg-x86_64.AppImage`.
4. Open it.

It needs a 64-bit Intel or AMD computer, a system from 2022 or newer (glibc 2.35, as in Ubuntu 22.04), and a graphics driver with OpenGL.

## Updates

TVgg looks once a day for a new version here, and tells you when there is one. You choose when to install it, in the settings. You can turn off the notices under Settings → General.

- **On a TV**, your device asks you to confirm each update. The first time, it also wants you to allow TVgg to install apps, just as you did for Downloader. TVgg closes during the update, so open it again afterwards.
- **On Linux**, the version before is kept as `~/.local/share/tvgg/previous/TVgg.AppImage`. To go back, put it in the place of the new one.

Each update is signed, and the app refuses any other file. Your playlists and settings stay.

## Licenses

TVgg itself is free to use, but its code isn't public. It uses many open-source libraries, such as FFmpeg and mpv under the LGPL. Their licenses are inside the app:

- **Android:** open `TVgg.apk` like a zip file, and look in `assets/licenses`.
- **Linux:** run it with `--appimage-extract` and open `squashfs-root/licenses.txt`.

The source of the libraries that ask for it is in the release [libraries-1](https://github.com/GostLy/TVgg-releases/releases/tag/libraries-1).
