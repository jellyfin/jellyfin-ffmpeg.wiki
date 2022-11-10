# FFmpeg for Jellyfin

[![https://github.com/jellyfin/jellyfin/releases](https://img.shields.io/github/release/jellyfin/jellyfin-ffmpeg.svg)](https://github.com/jellyfin/jellyfin-ffmpeg/releases)
[![https://github.com/jellyfin/jellyfin/releases](https://img.shields.io/github/downloads/jellyfin/jellyfin-ffmpeg/total?label=Download)](https://github.com/jellyfin/jellyfin-ffmpeg/releases)
[![Commit RSS Feed](https://img.shields.io/badge/rss-commits-ffa500?logo=rss)](https://github.com/jellyfin/jellyfin-ffmpeg/commits/jellyfin.atom)

Jellyfin-FFmpeg is a FFmpeg fork which includes improvements and additional custom code to support more transcoding use cases in [Jellyfin](https://jellyfin.org).

## Additional Features
* Compiled with the lastest versions of FFmpeg dependency libraries
* Debian/Ubuntu packages additionally include:
  * `vainfo` compiled against latest `libva` version
  * latest [Intel Media Driver](https://github.com/intel/media-driver)