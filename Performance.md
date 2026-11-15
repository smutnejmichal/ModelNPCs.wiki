# Performance

The defaults are designed for hundreds of players on a lobby. This page explains how it works and what to tune.

## How it stays fast

- **One scheduler** for everything instead of tasks per player or per NPC.
- **Range-based visibility.** A player only gets a model and text for NPCs within `visibility.view-distance`. NPCs far away cost nothing for that player.
- **Players are processed in batches** spread over `performance.visibility-interval-ticks`, never all in one tick.
- **Fast NPC lookup.** NPCs near a player are found through a spatial grid, not by checking every NPC.
- **Spread-out creation.** When many players join at once, models are created at most `performance.views-per-tick` per tick, so there is no lag spike.
- **Cheap hover checks.** Only players who have an NPC with hover nearby are checked. The aim test uses no allocations, and it is skipped while the player stands still and does not look around.
- **Smart text updates.** Placeholders are only recalculated for text that contains them, and the client only receives a change when the text really changed.

## Settings

| Setting | Default | When to change it |
|---|---|---|
| `visibility.view-distance` (per NPC) | `48` | Lower it for NPCs that are only interesting up close. |
| `visibility.mode: ALWAYS` | - | Use only for a few NPCs. Every player then gets a copy. |
| `performance.views-per-tick` | `3` | Raise for faster display after mass joins (bigger spike), lower to be gentler. |
| `performance.visibility-interval-ticks` | `10` | Raise for very large servers. NPCs appear a little later. |
| `performance.hover-interval-ticks` | `2` | Raise to check hover less often. |
| `performance.skip-unchanged-hover` | `true` | Leave it on. |
| `title.update-interval-ticks` | `20` | Raise (or set `0`) if you have many placeholder texts. |

## Measuring

`/modelnpcs status` shows the number of active views, the creation queue and the average time the plugin spends per tick. For a deeper look use the `spark` profiler.

## Honest note

Each visible NPC costs one model instance **per player who sees it**, plus a text entity. That is what makes the effects personal, but it is also the main cost on very large servers. Keeping `DISTANCE` visibility and sensible `view-distance` values matters more than any other setting.
