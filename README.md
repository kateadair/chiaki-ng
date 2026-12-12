
![chiaki-ng Logo](gui/res/chiaking-logo.svg)

# [chiaki-ng](https://chiaki-ng.github.io/chiaki-ng/)

An open source PlayStation remote play project serving as the next-generation of Chiaki with improvements and ongoing support now that the original Chiaki project is in maintenance mode only. [Click here to see the accompanying site for documentation, updates and more](https://chiaki-ng.github.io/chiaki-ng/).

## Discord
[chiaki-ng community Discord](https://discord.gg/tAMbRuwXDH)

## Official downloads
Only download chiaki-ng from these sources:

- [GitHub Releases](https://github.com/chiaki-ng/chiaki-ng/releases)
- [Flathub](https://flathub.org/apps/io.github.streetpea.Chiaki4deck)
- winget: `winget install --id=StreetPea.chiaki-ng -e`
- Homebrew: `brew install --cask streetpea/streetpea/chiaki-ng`

Other websites offering chiaki-ng downloads, such as chiaki-ng.com, are not run by this project, and we can't vouch for the files they serve.

## Disclaimer
This project is not endorsed or certified by Sony Interactive Entertainment LLC.

Chiaki is a Free and Open Source Software Client for PlayStation 4 and PlayStation 5 Remote Play
for Linux, FreeBSD, OpenBSD, Android, macOS, Windows, Nintendo Switch and potentially even more platforms.


## Experimental PS5 2160p profile

This fork includes an **experimental** 2160p (3840×2160) PS5 video-profile request.
It is exposed in the PS5 local and remote resolution settings, and is deliberately
not the default. The request uses a 50,000 kbit/s target bitrate.

**Important:** Sony's published Remote Play guidance says PS5 Remote Play can
automatically stream at up to 1080p. A 4K-capable HDMI output does not establish
that the Remote Play encoder or protocol accepts 2160p. Selecting this option
therefore does not guarantee a native 4K stream. The console may reject, ignore,
or downgrade the requested profile. Keep 1080p selected if the experimental
profile fails to connect or produces an unstable stream.

### 4K client-side output

The existing GUI build uses libplacebo for video presentation and already
provides configurable scaling/upscaling filters and custom display sizing.
For a 4K display, set the stream window/output to 3840×2160 (or use fullscreen
on a 4K desktop) and choose an appropriate libplacebo upscaler in the Placebo
settings. This increases the client output resolution; it does **not** create
new source detail or turn a 1080p Remote Play stream into a native 4K capture.

The experimental profile is intended for protocol research and must be tested
against real PS5 firmware. No claim of successful native 4K negotiation is made
until a captured stream reports 3840×2160 frames.
