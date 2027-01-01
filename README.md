# FactoryMind

FactoryMind turns a factory's everyday production and quality records into management
information: shift reports, OEE, waste, downtime, stock, maintenance, deliveries and money, on a
live picture of the plant. It is built for small and medium manufacturers, starting with food
processing.

Everything runs on the factory's own computers. The data stays on site, encrypted, and the app
works without the internet.

This repository holds the installers. The source code is private.

## Download

Open [Releases](https://github.com/codesculpt/factory_mind_releases/releases), pick the newest
version and download the file for your system under Assets:

- **Windows:** `FactoryMind-Setup-<version>.exe`
- **Mac** (Apple silicon and Intel): `FactoryMind-<version>-mac.dmg`
- **Linux** (Ubuntu, Debian, Linux Mint, Zorin OS): `FactoryMind-<version>-linux.deb`
- **Another kind of Linux, or no administrator rights:** `FactoryMind-<version>-linux.AppImage`

## What you need

- Windows 10 or 11, macOS 13 or newer, or Linux (Ubuntu 22.04 or newer, or a system as recent), 64-bit
- 8 GB of memory (16 GB to use the local AI assistant comfortably)
- About 1 GB of free disk space for the app and its data, plus 3 to 6 GB if you install the local AI
- One PC on site runs the Site Hub, which holds the data. Other PCs on the same network connect to it.

## Install on Windows

1. Run `FactoryMind-Setup-<version>.exe`.
2. The installer is signed by CODESCULPT from version 0.12.1 on. Windows may still show **"Windows protected
   your PC"** while the signature is new to it. Click **More info**, check that the publisher is CODESCULPT,
   then click **Run anyway**.
3. Choose where to install and whether to set up the local AI now or later.
4. When the app opens the first time, it asks for the site: its name, **country** (which sets the
   currency and time zone, taken from the PC's clock and region) and the administrator's sign-in.
   The app starts empty: add or upload your own lines, products, shifts and KPI formulas during
   setup, or later in Settings.

## Install on a Mac

1. Open `FactoryMind-<version>-mac.dmg` and drag FactoryMind into Applications.
2. Open it from Applications. macOS asks once to allow access to the local network. FactoryMind needs it
   to reach other PCs, machines and sensors.

The local AI is offered inside the app. There is no offline picture drawing on a Mac; the 3D and 2D plant views work without it.

## Install on Linux

1. Open a terminal in the Downloads folder and run
   `sudo apt install ./FactoryMind-<version>-linux.deb`
2. Open FactoryMind from your applications menu.

For the AppImage, run `chmod +x FactoryMind-<version>-linux.AppImage` and open it. If it says that it needs
FUSE, install the `libfuse2` package (`libfuse2t64` on Ubuntu 24.04 and newer).

To check a download, put `FactoryMind-<version>-linux-SHA256SUMS.txt` beside it and run
`sha256sum --ignore-missing -c FactoryMind-<version>-linux-SHA256SUMS.txt`. It should say OK.

If other PCs connect to this one and it has a firewall, open the port: `sudo ufw allow 7443/tcp`.

The local AI is offered inside the app and can be installed at any time. Drawing the plant picture offline needs Ubuntu 24.04 or
newer.

## Updating

FactoryMind finds new versions by itself when there is internet, downloads them in the background and asks before
it restarts. Settings, Connection, Updates shows the version and lets you turn this off.

Version 0.11.0 and older do not have this. From those, or on a PC with no internet, run the newer installer, or
install the newer package, over the old one. Your data, users and settings are kept.

## Where the data is

`%APPDATA%\FactoryMind` (Mac: `~/Library/Application Support/FactoryMind`, Linux: `~/.local/share/FactoryMind`) on the Site Hub PC: the encrypted database, backups and the local AI.
Make a backup from Settings before moving to a new PC. Uninstalling the app leaves this folder in
place; on Windows it asks whether to remove it.

## Help

Settings in the app explain each part. For anything else, contact CodeSculpt at
[codesculpt.ca](https://codesculpt.ca).

What changed in each version is listed in the release notes on the Releases page.

## Local AI model list

`model-catalogue.json` is the list of local AI models FactoryMind can offer. When a PC is online,
FactoryMind reads this file. If its `version` number is higher than the list built into the app, and
a model in it is stronger than the one the PC uses and fits the PC, the app offers an upgrade.

To add a model:

1. Add an entry to `models` with the Ollama tag (`id`), a `name`, its `tier` (higher is stronger),
   `downloadGb`, the `ramGb` it needs without a graphics card, the `vramGb` it needs on one,
   `cpuOk` (true if it answers in reasonable time without a graphics card), `vision`, `license`
   (only `Apache 2.0` or `MIT` are accepted) and the one-line `note` shown under it in the app.
2. Raise `version` by one and set `updated` to today's date.

The app never changes its AI engine from this file. The engine only changes with a FactoryMind update.
