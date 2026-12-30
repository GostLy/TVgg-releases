# TVgg

Watch the channels, movies and series of your IPTV provider, with a TV guide. This page has the finished app for Linux computers.

TVgg comes without any channels. You need a provider with an Xtream login or a link to an M3U playlist.

## Install

1. Download [TVgg-x86_64.AppImage](https://github.com/GostLy/TVgg-releases/releases/latest/download/TVgg-x86_64.AppImage).
2. Move it to where it can stay, such as a folder `Applications` in your home folder.
3. Make it executable: in the file's properties, or with `chmod +x TVgg-x86_64.AppImage`.
4. Open it.

It needs a 64-bit Intel or AMD computer, a system from 2022 or newer (glibc 2.35, as in Ubuntu 22.04), and a graphics driver with OpenGL.

## Updates

TVgg looks once a day for a new version here, and asks before it installs one. You can turn that off under Settings → General. Each update is signed, and the app refuses any other file.

The version before is kept as `~/.local/share/tvgg/previous/TVgg.AppImage`. To go back, put it in the place of the new one.

## Licenses

TVgg itself is free to use, but its code isn't public. It uses many open-source libraries. Their licenses are inside the app: run it with `--appimage-extract` and open `squashfs-root/licenses.txt`. The source of the libraries that ask for it is in the release [libraries-1](https://github.com/GostLy/TVgg-releases/releases/tag/libraries-1).
