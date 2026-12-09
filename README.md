[README.md](https://github.com/user-attachments/files/36087665/README.md)
# Glass Island

A lightweight liquid-glass island for Windows. It sits at the top (or side) of your screen and shows what's playing, controls your music and keeps a few handy tools close.

<img src="icon.png" width="96" alt="Glass Island icon">

## Features

- **Now playing:** works with any player that reports to Windows media controls (YouTube Music in a browser, Spotify, etc.):
  - album art on a spinning disc;
  - play/pause, next and previous;
  - a seek slider and a system volume slider.
- **Spotify integration (optional):** sign in to browse and play your playlists right from the island.
- **Clipboard history:** reopen anything you copied recently.
- **Timer** and a **resource monitor** (CPU and memory).
- **Notifications** when the track changes.
- **Liquid-glass design:** transparent, blurred look; 5 color schemes; adjustable opacity; smooth animations everywhere.
- **Flexible placement:**
  - dock to the top or to the left or right edge (the island turns vertical there);
  - drag it anywhere;
  - pick which monitor it's on.
- **Smart hiding:** auto-hides to the screen edge, and hides in fullscreen apps and games.
- **Lightweight:** a single small native `.exe` with no installer.

## Requirements

- Windows 10 or 11
- .NET Framework 4.x (built into Windows)

## Build

No Visual Studio needed: the project compiles with the C# compiler that ships with Windows.

1. Download or clone this repository.
2. Double-click `build.bat`.
3. `GlassIsland.exe` is created and launched.

Keep `GlassIsland.ico` next to `build.bat`.

## Usage

- **Alt + Space:** expand or collapse the island.
- **Click** the island to expand it. Use the tabs for music, clipboard, timer, monitor and settings.
- **Tray icon:**
  - right-click it for settings, the log folder and Exit;
  - choose **"Открыть папку с журналами"** ("Open log folder") to find diagnostic logs.

Settings are stored in `%APPDATA%\GlassIsland\settings.ini`.

### Spotify setup (optional)

1. Create an app at the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard).
2. Add `http://127.0.0.1:8888/callback` as a Redirect URI.
3. Paste the app's Client ID into the island's settings and sign in.

## Troubleshooting

If music info doesn't show or controls misbehave, open an issue and attach `media.log` and `error.log` from `%APPDATA%\GlassIsland\`. The logs contain only track titles and technical events.

Windows SmartScreen may warn about the unsigned `.exe`. Click **More info → Run anyway**, or build the app yourself from source.

## License

MIT
