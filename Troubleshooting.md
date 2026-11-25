# Troubleshooting

## The plugin stops right after start
Read the console. The step that failed is shown with a red mark. The most common causes are a missing license key ([Licensing](Licensing)) or no model engine installed (install BetterModel or ModelEngine).

## I do not see the NPC
1. Run `/modelnpcs list`. Is the NPC there? If not, read the warnings printed on startup or `/modelnpcs reload` (wrong world name, missing model).
2. Are you within `visibility.view-distance`?
3. Is `enabled: true`?
4. Does the model exist in your model engine? The console warns about missing models.
5. Do you have the resource pack? Without it the model is **purple and black** or invisible. See [Resource Pack](Resource-Pack).
6. Does the NPC have a `visibility.permission` you do not have?

## The model is purple and black
The client does not have the current resource pack. See [Resource Pack](Resource-Pack).

## Hover triggers when I am not aiming at the NPC
The hover box is too big. Keep `hover.box` about the size of the NPC and the click zone, then check it with `/modelnpcs debug <id>`. Players standing inside the box always count as hovering. If you changed the defaults in an existing `npcs.yml`, remember that updates never overwrite your values, so edit the numbers yourself.

## Hover animations do not play
- The console prints a warning if an animation name is not found in the model. Fix the names under `hover.animations`.
- In `HOVER_LOOP`, set the right loop mode in Blockbench (`idle` and `hover_loop` loop, `hover_in` and `hover_out` play once).
- Set `hover.timing` to match the length of your animations.

## The text above the NPC shows `%something%`
PlaceholderAPI is missing or the expansion is not installed. Install PlaceholderAPI, then for example `/papi ecloud download Player` and `/papi reload`. `%player%` and `%npc%` always work.

## The text grows off-center
Long lines wrap, and the plugin does not know about wrapping. Set `title.block-height` (add about 0.225 per extra line) or try `scale-origin: BOTTOM`.

## Clicking does nothing
- `click.enabled` must be `true`.
- Check the **click zone** with `/modelnpcs debug <id>`.
- Wait for the cooldown (`click.cooldown-ticks`).
- Only NPCs you currently see can be clicked.
- Read the console for warnings about your action lines.

## `[connect]` does not move players
Your proxy must support the BungeeCord messaging channel (on Velocity this is the `bungee-plugin-message-channel` setting, enabled by default). The server name must match the name registered in your proxy configuration exactly.

## The NPC disappears after a restart or when nobody is near
Keep `force-load-chunk: true`.

## A typo in my config
A misspelled value (for example a mode name) falls back to the default and prints a warning with the allowed values. Broken YAML or text where a number belongs can prevent the file from loading; the console shows the reason. If a file gets too messy, delete it and the plugin recreates it with defaults.

## Still stuck?
Contact me on **[Discord](https://discord.com/users/670268804034723843)** (Discord ID: `670268804034723843`) and include:
- the console output from startup,
- your `npcs.yml` (remove your license key),
- the output of `/modelnpcs status`,
- your Paper version and your model engine version.