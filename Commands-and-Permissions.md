# Commands and Permissions

Main command: `/modelnpcs` (alias `/mnpc`)

| Command | Description |
|---|---|
| `/modelnpcs help` | List the commands. |
| `/modelnpcs reload` | Reload `config.yml`, `npcs.yml` and the language file. Warnings from validation are printed. Changing the model engine needs a restart. |
| `/modelnpcs list` | List NPCs with model, position and how many players currently see them. |
| `/modelnpcs info <id>` | Show details of an NPC. |
| `/modelnpcs tp <id>` | Teleport to an NPC. |
| `/modelnpcs status` | Show model engine, number of NPCs, players, active views, queue and the plugin's average tick time. |
| `/modelnpcs license` | Show the license state and IP slots. |
| `/modelnpcs debug <id>` | Show the NPC's hover box (sparkles) and click zone (crit particles) for 60 seconds. Run again to turn off. |

## Permissions

| Permission | Default | Description |
|---|---|---|
| `modelnpcs.admin` | op | Use `/modelnpcs`. |

You can also set `visibility.permission` on an NPC to make it visible only to players with a permission.
