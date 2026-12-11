# Vinyl Player for macOS

<p align="center">
  <strong>A record-inspired Spotify widget for your desktop.</strong><br />
  See what’s playing, follow the progress, and control Spotify without opening its main window.
</p>

<p align="center">
  <a href="https://github.com/georgialive/vinyl-player-macos/releases/latest"><strong>Download the latest release</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/georgialive/vinyl-player-macos/releases">All releases</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-14%2B-30352c?style=flat-square" alt="Requires macOS 14 or later" />
  <img src="https://img.shields.io/badge/Spotify-desktop%20app-1DB954?style=flat-square&logo=spotify&logoColor=white" alt="Requires Spotify for Mac" />
  <img src="https://img.shields.io/badge/License-MIT-c49a52?style=flat-square" alt="MIT License" />
</p>

<p align="center">
  <img src="vinyl-turntable-hero.jpg" width="760" alt="Vinyl Player’s warm, turntable-inspired product artwork" />
</p>

Vinyl Player brings Spotify playback to a small desktop widget with a warm, analog look. Album art and track details stay close at hand, with playback controls built into the widget.

## Features

- Current album artwork, track title, artist, and playback state
- Playback progress and play/pause, previous, and next controls
- Small, medium, and large widget layouts
- A lightweight menu-bar companion that checks Spotify’s local macOS interface and requests widget updates
- No Spotify API key or separate player window required

## Install

### Requirements

- macOS 14 or later
- Spotify for Mac
- Permission for Vinyl Player to control Spotify

### Set up the widget

1. Download **VinylPlayer-macOS.zip** from the [latest release](https://github.com/georgialive/vinyl-player-macos/releases/latest).
2. Open the ZIP file and drag **Vinyl Player.app** into **Applications**.
3. Open Vinyl Player. This community build is not notarized, so macOS may ask you to confirm the first launch. In Finder, Control-click the app, choose **Open**, then confirm **Open** again.
4. When macOS asks whether Vinyl Player can control Spotify, choose **Allow**.
5. Control-click the desktop, choose **Edit Widgets**, search for **Vinyl Player**, then add your preferred size to the desktop.
6. Open Spotify and start playback. Track information and controls will appear in the widget.

If you previously denied Spotify access, open **System Settings → Privacy & Security → Automation** and allow Vinyl Player to control Spotify.

## Playback updates

The menu-bar companion monitors Spotify’s local AppleScript interface and asks WidgetKit to refresh when playback changes. macOS schedules widget refreshes, so artwork, track details, and progress can sometimes update with a short delay.

## Privacy

Vinyl Player reads playback information from Spotify on your Mac. It does not require a Spotify API key or sign-in to a separate service, and playback details are not sent to a Vinyl Player server.

## Build from source

1. Download and unzip [VinylPlayer-Source.zip](https://github.com/georgialive/vinyl-player-macos/blob/main/VinylPlayer-Source.zip).
2. Open **RecordPlayer.xcodeproj** in Xcode.
3. Select the **RecordPlayer** scheme and **My Mac** as the run destination.
4. Click **Run**.

A paid Apple Developer account, Spotify API key, and Spotify Premium subscription are not required to build and run the app locally.

## Support

Vinyl Player is free. If you find it useful, you can leave an optional [one-time tip through Stripe](https://buy.stripe.com/bJe00iagrf9o1LceU4fYY00).

## License

See [LICENSE](LICENSE).
