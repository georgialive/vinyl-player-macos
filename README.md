# Vinyl Player for macOS

A record-player inspired Spotify widget for your desktop. Vinyl Player shows live album art, track details, playback progress, and play/pause and skip controls without opening a separate player window.

![A warm, analog-inspired turntable](vinyl-turntable-hero.jpg)

## Install

1. Download VinylPlayer-macOS.zip from the [latest release](https://github.com/georgialive/vinyl-player-macos/releases/latest).
2. Open the ZIP and move Vinyl Player.app into Applications.
3. Launch it once. This community build is not notarized; if macOS blocks it, Control-click the app, choose Open, and confirm. Allow the Spotify automation permission when prompted.
4. Open Notification Center → Edit Widgets, search Vinyl Player, and add the widget to your desktop.

Requirements: macOS 14 or newer, Spotify for Mac installed and running, and permission for Vinyl Player to control Spotify.

[☕ Buy me a coffee](https://buy.stripe.com/bJe00iagrf9o1LceU4fYY00) — a one-time, optional tip supporting my independent software development work.

## Build from source

Download [VinylPlayer-Source.zip](VinylPlayer-Source.zip), unzip it, and open RecordPlayer.xcodeproj in Xcode. Choose the RecordPlayer scheme and My Mac, then click Run. No Apple Developer account, Spotify API key, or Spotify Premium subscription is required to build and run locally.

## Details

The menu-bar helper reads Spotify’s local AppleScript interface and requests WidgetKit refreshes as playback changes. macOS decides the final refresh timing, so a widget may occasionally update a little later. Playback details stay on your Mac; the app does not sign in to Spotify or send playback data to a server.

![A moonlit forest desktop artwork](moonlit-forest-art.jpg)

## License

MIT. See LICENSE.
