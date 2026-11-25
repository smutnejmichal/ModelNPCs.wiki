# NPC Configuration (`npcs.yml`)

Every NPC is one entry under `npcs`. The key (`guide`, `shop`, ...) is the NPC's ID. **Any setting you leave out uses its default**, so a minimal NPC is tiny:

```yaml
npcs:
  guide:
    model: guide
    position:
      world: world
      x: 100.5
      y: 64.0
      z: 200.5
      yaw: 180
```

Apply changes with `/modelnpcs reload`.

## A complete example

```yaml
npcs:
  guide:
    enabled: true
    model: guide
    position:
      world: world
      x: 100.5
      y: 64.0
      z: 200.5
      yaw: 180
    force-load-chunk: true
    visibility:
      mode: DISTANCE
      view-distance: 48.0
      hide-buffer: 8.0
      permission: ""
    hover:
      enabled: true
      mode: HOVER_LOOP
      range: 8.0
      box:
        x: 1.2
        y: 2.0
        z: 1.2
        offset-y: 0.0
      sound: "block.note_block.bell;0.6;1.6"
    click:
      enabled: true
      cooldown-ticks: 10
      width: 1.2
      height: 2.0
    title:
      lines:
        - "<gold><bold>Guide</bold></gold>"
    actions:
      click:
        - "[message] <gray>Hello, <white>%player%</white>!"
```

## Basic settings

| Option | Default | Description |
|---|---|---|
| `enabled` | `true` | Turn the NPC off without deleting it. |
| `model` | `guide` | BetterModel: the `.bbmodel` file name without extension. ModelEngine: the blueprint ID. |
| `position.world/x/y/z` | - | Where the NPC stands. `y` is the feet level. |
| `position.yaw` | `180` | Facing direction: `0` south, `90` west, `180` north, `-90` east. |
| `force-load-chunk` | `true` | Keeps the NPC's chunk loaded. If you turn this off the NPC vanishes when no player is nearby. |

## Visibility

Each player gets their own copy of the NPC, **only while they are in range**. This keeps big servers fast.

| Option | Default | Description |
|---|---|---|
| `visibility.mode` | `DISTANCE` | `DISTANCE`: shown nearby, hidden far away. `ALWAYS`: always shown (use for a few NPCs only, e.g. at spawn). |
| `visibility.view-distance` | `48.0` | Blocks within which the NPC appears. |
| `visibility.hide-buffer` | `8.0` | Anti-flicker margin. The NPC disappears at `view-distance + hide-buffer`. |
| `visibility.permission` | empty | Permission needed to see the NPC. Empty means everyone. |

## Hover box and click zone

There are two invisible boxes:

- The **hover box** decides when a player counts as "aiming at the NPC".
- The **click zone** is what a player must click.

Keep them about the same size. If the hover box is much bigger than the NPC, hover triggers when players aim *near* the NPC, and players standing close to it are inside the box and always count as hovering.

Use **`/modelnpcs debug <id>`** to see both boxes as particles (sparkles = hover box, crit particles = click zone) and adjust until they fit your model.

| Option | Default | Description |
|---|---|---|
| `hover.enabled` | `true` | Turn hover effects off for this NPC. |
| `hover.range` | `8.0` | Maximum distance from which hovering works. |
| `hover.box.x / y / z` | `1.2 / 2.0 / 1.2` | Hover box size (width, height, depth). |
| `hover.box.offset-y` | `0.0` | Move the hover box up or down. |
| `hover.sound` | bell | `id;volume;pitch;category` (category optional). Vanilla id or a custom one from your resource pack (`mypack:npc.hello`). Empty means no sound. |
| `click.enabled` | `true` | Whether the NPC can be clicked. |
| `click.cooldown-ticks` | `10` | Minimum pause between clicks of one player (20 ticks = 1 second). |
| `click.width / height / offset-y` | `1.2 / 2.0 / 0.0` | Click zone size and vertical offset. |

Animations and the grow effect are covered on the [Hover Modes](Hover-Modes) page. The text is covered on [Title Text](Title-Text). What happens on click is covered on [Actions](Actions).

## Tips

- Disable an NPC with `enabled: false` instead of deleting it.
- You can have several NPCs using the same model.
- A misspelled *value* such as a mode name falls back to the default and prints a warning with the allowed values. Broken YAML (bad indentation) or the wrong type (text where a number is expected) can still stop the file from loading, and the console then shows the reason.
