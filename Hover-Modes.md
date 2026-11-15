# Hover Modes

When a player aims at an NPC, the NPC reacts, **only for that player**. You choose how with `hover.mode`.

## `HOVER_LOOP` (default)

```
idle  ->  hover_in (once)  ->  hover_loop (loops)  ->  hover_out (once)  ->  idle
```

The enlargement is part of your animations: build it into `hover_in` / `hover_loop` / `hover_out` in Blockbench. The plugin only switches between animations at the right time.

Your model needs these animations:

| Animation | Loop setting in Blockbench | Purpose |
|---|---|---|
| `idle` | loop | Resting animation |
| `hover_in` | once | Transition when aiming starts (e.g. scale up) |
| `hover_loop` | loop | Plays while aiming (should stay at the enlarged scale) |
| `hover_out` | once | Transition back (scale down) |

Timing is configured in ticks (20 ticks = 1 second). Set these to roughly the length of the animations:

```yaml
hover:
  mode: HOVER_LOOP
  animations:
    idle: idle
    hover-in: hover_in
    hover-loop: hover_loop
    hover-out: hover_out
  timing:
    hover-in-ticks: 8
    hover-out-ticks: 8
```

## `IDLE_SCALE`

`idle` keeps playing the whole time. When aiming starts, an optional `hover` animation plays **once** and the model **smoothly grows** (done by the plugin, no scaling animation needed in the model). When the player looks away, it smoothly shrinks and stays in `idle`.

```yaml
hover:
  mode: IDLE_SCALE
  animations:
    idle: idle
    hover: hover          # optional, leave empty ("") to skip
  timing:
    hover-ticks: 10       # how long the hover animation lasts before idle returns
  scale:
    amount: 1.15          # 1.15 = 15 % bigger
    ticks: 6              # length of growing / shrinking
    easing: EASE_OUT      # LINEAR | EASE_OUT | EASE_IN_OUT
```

Your model needs only `idle` and, optionally, `hover`.

## Which one should I use?

- Want full control of the look (custom grow motion, bounce)? Use `HOVER_LOOP` and animate it in Blockbench.
- Want a simple grow effect with any model? Use `IDLE_SCALE`.

## Notes

- Hover affects only the player who is aiming. Other players see the NPC in its normal state.
- With **ModelEngine**, whether an animation loops or plays once comes from its setting in Blockbench.
- If an animation name does not exist in your model, the console shows a warning on startup and that animation is simply skipped.
- The text above the NPC can grow independently of the model. See [Title Text](Title-Text).
