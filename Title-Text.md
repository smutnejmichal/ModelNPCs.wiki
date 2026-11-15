# Title Text

The text above an NPC is a Minecraft **TextDisplay**. Everything it supports is configurable, per NPC, under `title`.

```yaml
title:
  enabled: true
  lines:
    - "<gold><bold>Guide</bold></gold>"
    - "<gray>Hello, <white>%player_name%</white>!"
  height: 2.3
  billboard: CENTER
  alignment: CENTER
  text-shadow: true
  see-through: false
  line-width: 200
  opacity: 255
  background-mode: NONE
  background-color: "#40000000"
  scale: 1.0
  hover-scale: 1.25
  hover-scale-ticks: 4
  scale-origin: CENTER
  update-interval-ticks: 20
```

## Text and lines

`lines` is a list. **Each entry is one line**, formatted with [MiniMessage](https://docs.advntr.dev/minimessage/format.html) (colors, gradients, bold, ...).

```yaml
lines:
  - "<gradient:#f6d365:#fda085><bold>Shop</bold></gradient>"
  - "<gray>Click to open"
```

## Placeholders

- **PlaceholderAPI** placeholders work (install PlaceholderAPI and the needed expansions): `%player_name%`, `%server_online%`, ...
- `%player%` (player name) and `%npc%` (NPC ID) work too, even without PlaceholderAPI.
- Every player sees **their own values**.
- Text containing `%` is refreshed every `update-interval-ticks` (default 20 = 1 second). Set `0` to never refresh. Players are only sent an update when the text actually changed.

## All options

| Option | Default | Description |
|---|---|---|
| `enabled` | `true` | Show the text. |
| `lines` | one line | Text lines. |
| `height` | `2.3` | Height above the NPC's feet to the **bottom** of the text. |
| `offset-x`, `offset-z` | `0.0` | Move the text sideways. |
| `billboard` | `CENTER` | `CENTER` (always faces the player), `VERTICAL`, `HORIZONTAL`, `FIXED`. |
| `alignment` | `CENTER` | `CENTER`, `LEFT`, `RIGHT`. |
| `text-shadow` | `true` | Shadow behind the letters. |
| `see-through` | `false` | Visible through blocks. |
| `line-width` | `200` | Width in pixels before a line wraps. |
| `opacity` | `255` | Text opacity, 0-255. |
| `background-mode` | `NONE` | `NONE`, `DEFAULT` (vanilla dark), `COLOR`. |
| `background-color` | `#40000000` | `#RRGGBB` or `#AARRGGBB` (only for `COLOR`). |
| `scale` | `1.0` | Normal text size. |
| `hover-scale` | `1.25` | Text size while the player aims at the NPC (only for that player). |
| `hover-scale-ticks` | `4` | Length of the size transition. |
| `scale-origin` | `CENTER` | `CENTER`: the text grows evenly in all directions around its middle. `BOTTOM`: vanilla behavior, grows upward and sideways. |
| `block-height` | `0.0` | Height of the text block in blocks, used by `CENTER`. `0` = automatic (0.225 per line). Increase it by about 0.225 for every extra line if long lines wrap and the growth looks off-center. |
| `view-range` | `1.0` | How far away players still see the text. |
| `brightness.enabled/block/sky` | off | Fixed brightness 0-15. |
| `glow-color` | empty | Outline color `#RRGGBB`. |
| `shadow-radius`, `shadow-strength` | `0.0`, `1.0` | Entity shadow under the text. |
| `update-interval-ticks` | `20` | Placeholder refresh interval. |
