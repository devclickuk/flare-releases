# Flare for Fire TV

Flare is an IPTV player for Amazon Fire TV sticks and boxes, with a built-in TV launcher. It works with any
Xtream Codes-compatible provider: you sign in with the username and password your provider gave you.

**Test build.** Flare is not in the Amazon Appstore yet, so you install it yourself (two minutes, below) and it
updates itself from this page afterwards.

## Install on a Fire TV

1. On the Fire TV, search for and install the **Downloader** app (it is in the Appstore).
2. Open Downloader and enter this address: **`is.gd/flaretv`**
   (the same file, spelled out: `https://github.com/devclickuk/flare-releases/releases/latest/download/Flare-latest.apk`)
3. Downloader downloads Flare and Fire OS asks to install it. The first time, allow installs from Downloader when asked.
4. Open **Flare**, sign in with your provider details. Settings > Launcher turns Flare into the TV's home screen (optional).

Updating: Flare checks this page when it starts and offers new versions on screen; press OK twice and it restarts on the
new version. Nothing to reinstall.

### Other ways

- Any file manager or browser on the Fire TV can open the APK from the [latest release](../../releases/latest).
- From a computer with ADB: enable ADB debugging (Settings > My Fire TV > Developer Options), then
  `adb connect <tv-ip>:5555` and `adb install -r Flare-latest.apk`.

## What's in it

- Live TV guide with picture-in-picture preview, catch-up where the provider offers it, categories, favourites, groups.
- Movies and series with continue-watching, search and voice, trailers.
- Your own apps as a grid, optional home-screen launcher.
- Settings for parental locks, hidden categories, EPG offset, diagnostics.

## What changed

See [CHANGELOG.md](CHANGELOG.md) — generated from the commit history with every release, and shown in the app when an
update arrives.

## Reporting a problem

Open an [issue](../../issues) with your Fire TV model, what you pressed, and what happened. The Settings > About >
Diagnostics screen has the numbers we need.

Flare is a player only: it comes with no channels or content and is not affiliated with any provider. Updates are
fetched from this repository; the app talks to nothing else apart from your own provider.
