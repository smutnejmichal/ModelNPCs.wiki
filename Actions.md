# Actions

Actions are what happens when a player clicks or aims at an NPC. They are lists of lines under `actions`:

```yaml
actions:
  click:                # right click
    - "[sound] entity.player.levelup;1;1"
    - "[message] <green>Welcome, %player%!"
  shift-click:          # shift + right click (if empty, "click" is used)
    - "[connect] lobby2"
  left-click:           # left click
    - "[player] spawn"
  hover-enter:          # the player started aiming at the NPC
    - "[actionbar] <gray>Right click to talk"
  hover-exit: []        # the player stopped aiming
```

## Line format

```
[type] arguments
```

Arguments are separated by `;` where a type takes several. Lines run from top to bottom.

**Placeholders:** `%player%` (player name), `%npc%` (NPC ID) and any **PlaceholderAPI** placeholder.

## Action types

| Type | Arguments | Example |
|---|---|---|
| `[console]` | command | `[console] give %player% apple 1` |
| `[player]` | command | `[player] spawn` |
| `[message]` | text (MiniMessage) | `[message] <green>Hello %player%!` |
| `[actionbar]` | text | `[actionbar] <gray>Right click to talk` |
| `[title]` | `title;subtitle;fadeIn;stay;fadeOut` (ticks) | `[title] <gold>Welcome;<gray>to the server;10;40;10` |
| `[sound]` | `id;volume;pitch;category` (category optional) | `[sound] entity.player.levelup;1;1` |
| `[connect]` | server name | `[connect] lobby2` |
| `[teleport]` | `world;x;y;z[;yaw;pitch]` | `[teleport] world;100;64;200;90;0` |
| `[permission]` | permission node | `[permission] vip.use` |
| `[delay]` | ticks | `[delay] 20` |

### `[delay]`

Pauses the list. Everything below it runs after the given number of ticks (20 ticks = 1 second):

```yaml
click:
  - "[message] <gray>Teleporting in 3 seconds..."
  - "[delay] 60"
  - "[teleport] world;0;64;0"
```

### `[permission]`

If the player does not have the permission, **the rest of the list is skipped**:

```yaml
click:
  - "[permission] vip.shop"
  - "[player] vipshop"
```

### `[connect]`

Sends the player to another server of your network through the BungeeCord messaging channel. It works with **BungeeCord** and **Velocity**. The server name must match the name registered in your proxy. On Velocity the `bungee-plugin-message-channel` setting must be enabled (it is by default).

### `[sound]`

The `id` can be a **vanilla sound** (`entity.player.levelup`, `block.note_block.bell`) or a **custom sound from your resource pack** (`mypack:npc.hello`).

The optional 4th value is the sound category, which decides which volume slider in the player's settings controls it: `MASTER` (default), `MUSIC`, `RECORDS`, `WEATHER`, `BLOCKS`, `HOSTILE`, `NEUTRAL`, `PLAYERS`, `AMBIENT`, `VOICE`. An unknown name falls back to `MASTER`.

```yaml
- "[sound] mypack:npc.hello;1;1;VOICE"
```

## Good to know

- Clicking has a **cooldown** per player and NPC (`click.cooldown-ticks`), so spamming cannot trigger an action many times.
- A player can only click an NPC they currently see.
- Only the main hand triggers a right click, so actions never run twice.
- Unknown types or malformed lines are skipped and reported in the console on startup and on `/modelnpcs reload`.
