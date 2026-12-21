# factory_mind_releases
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
