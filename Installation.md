# Installation

## Requirements

- A **Paper** server (Paper only; Folia is not supported)
- One model engine:
  - **BetterModel** (recommended), or
  - **ModelEngine** (R4) - *beta support*
- Optional: **PlaceholderAPI** for placeholders in the text above NPCs and in actions
- The Java version required by your model engine (BetterModel 3.x runs on Java 25)
- A valid license key (see [Licensing](Licensing))

The plugin does not use NMS, so one jar works across Minecraft versions supported by your model engine.

## Compatibility

Each release is tested on the Minecraft versions and model engines named in its [Changelog](Changelog) entry. Other versions may work, but are not supported.

A few features depend on Paper events that older or newer servers may not have. If one is missing, the plugin still starts and the console shows a warning (for example, left-click actions would not run while right-click keeps working).

## First start

1. Put `ModelNPCs.jar` into `plugins/` (together with BetterModel or ModelEngine).
2. Start the server. The plugin creates:
   - `plugins/ModelNPCs/config.yml`
   - `plugins/ModelNPCs/npcs.yml`
   - `plugins/ModelNPCs/lang/en.yml`
3. The plugin stops with a message because the license key is missing. Open `config.yml`, set `license.key` and restart (or run `/modelnpcs reload`).
4. Put your model into the model engine:
   - **BetterModel**: `plugins/BetterModel/models/<name>.bbmodel`
   - **ModelEngine**: the blueprint ID
5. In `npcs.yml` set `model:` to that name, set the NPC's `position`, and run `/modelnpcs reload`.

## What a healthy startup looks like

The console shows six steps with timings: configuration, environment, license, model engine, NPCs, systems. Warnings (for example a missing animation) appear directly under the step they belong to.

## Updating

Replace the jar and restart. New configuration keys are added to your files automatically and your existing values are kept. Check the [Changelog](Changelog) first.
