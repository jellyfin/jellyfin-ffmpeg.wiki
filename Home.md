# FFmpeg for Jellyfin

[![https://github.com/jellyfin/jellyfin/releases](https://img.shields.io/github/release/jellyfin/jellyfin-ffmpeg.svg)](https://github.com/jellyfin/jellyfin-ffmpeg/releases)
[![https://github.com/jellyfin/jellyfin/releases](https://img.shields.io/github/downloads/jellyfin/jellyfin-ffmpeg/total?label=Download)](https://github.com/jellyfin/jellyfin-ffmpeg/releases)
[![Commit RSS Feed](https://img.shields.io/badge/rss-commits-ffa500?logo=rss)](https://github.com/jellyfin/jellyfin-ffmpeg/commits/jellyfin.atom)

Jellyfin-FFmpeg is a FFmpeg fork which includes improvements and additional custom code to support more transcoding use cases in [Jellyfin](https://jellyfin.org).

## Additional Features
- **Enhanced HDR Support**  
  - Improved support for Dolby Vision videos.
  - Supports Dolby Vision remux to HLS with both fMP4 and MPEG-TS containers.
  - Faster and higher-quality HDR to SDR tone mapping.

- **Improved Hardware Acceleration Pipeline**  
  - Faster hardware filters across all supported platforms.
  - Enhanced support for Apple and Rockchip platforms.
  - Extra workarounds for certain driver bugs.

- **Additional Codec Support**  
  - Includes support for extra codecs like AC-4.