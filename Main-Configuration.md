# Main Configuration (`config.yml`)

NPCs are configured in `npcs.yml` (see [NPC Configuration](NPC-Configuration)). This file holds plugin-wide settings. Apply changes with `/modelnpcs reload` (changing the model engine needs a restart).

```yaml
language: en

license:
  key: "XXXXX-XXXXX-XXXXX-XXXXX"

backend: AUTO
backend-priority:
  - BETTERMODEL
  - MODELENGINE

updates:
  enabled: true
  notify-admins: true

startup:
  banner: true
  model-wait-seconds: 15

performance:
  visibility-interval-ticks: 10
  hover-interval-ticks: 2
  views-per-tick: 3
  join-delay-ticks: 10
  skip-unchanged-hover: true

debug: false
```

## Options

| Option | Default | Description |
|---|---|---|
| `language` | `en` | Message language. Files live in `lang/`. Copy `en.yml` to `lang/xx.yml` and set `language: xx` to add your own. |
| `license.key` | - | Your license key. |
| `backend` | `AUTO` | `AUTO`, `BETTERMODEL` or `MODELENGINE`. `AUTO` picks the first installed engine from `backend-priority`. |
| `backend-priority` | BetterModel, ModelEngine | Order used by `AUTO`. |
| `updates.enabled` | `true` | Checks for a newer plugin version at startup and every 12 hours. It only tells you (one console line), it never downloads or changes anything. Only the plugin name is sent to the license server. |
| `updates.notify-admins` | `true` | Also tells players with the `modelnpcs.admin` permission when they join. |
| `startup.banner` | `true` | Colorful banner and summary box in the console. |
| `startup.model-wait-seconds` | `15` | After startup the plugin waits up to this long for the model engine to load the models you use. |
| `performance.*` | see above | See [Performance](Performance). |
| `debug` | `false` | Extra console output for troubleshooting. |

## Language files

`lang/en.yml` and `lang/cs.yml` are generated automatically. Edit the values freely and do not remove keys. When the plugin is updated, missing keys are added without touching your changes. Texts use [MiniMessage](https://docs.advntr.dev/minimessage/format.html) formatting.
