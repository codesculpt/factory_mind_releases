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
version and download `FactoryMind-Setup-<version>.exe` under Assets.

## What you need

- Windows 10 or 11, 64-bit
- 8 GB of memory (16 GB to use the local AI assistant comfortably)
- About 1 GB of free disk space for the app and its data, plus 3 to 6 GB if you install the local AI
- One PC on site runs the Site Hub, which holds the data. Other PCs on the same network connect to it.

## Install

1. Run `FactoryMind-Setup-<version>.exe`.
2. Windows may show **"Windows protected your PC"**. The installer is not code-signed yet, so
   Windows does not know the publisher. Click **More info**, then **Run anyway**. This notice goes
   away once the app is signed.
3. Choose where to install and whether to set up the local AI now or later.
4. When the app opens the first time, it asks for the site: its name, **country** (which sets the
   currency and time zone, taken from the PC's clock and region) and the administrator's sign-in.
   The app starts empty: add or upload your own lines, products, shifts and KPI formulas during
   setup, or later in Settings.

## Updating

Run the newer installer over the old one. Your data, users and settings are kept.

## Where the data is

`%APPDATA%\FactoryMind` on the Site Hub PC: the encrypted database, backups and the local AI.
Make a backup from Settings before moving to a new PC. Uninstalling the app leaves this folder in
place unless you choose to remove it.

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
