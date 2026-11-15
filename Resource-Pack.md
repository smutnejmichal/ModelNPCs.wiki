# Resource Pack

3D models need a **resource pack** on the player's client. ModelNPCs does not create it. Your **model engine** does:

- **BetterModel** generates a pack automatically from the models in `plugins/BetterModel/models/`.
- **ModelEngine** generates its pack according to its own settings.

Players who do not have the pack see **purple-and-black** models (or nothing at all).

## What you need to do

1. Find the generated pack (see your model engine's configuration for its location and format).
2. Host it somewhere reachable by direct link (not a download page).
3. Make players use it, for example through `server.properties`:
   ```properties
   resource-pack=https://your-site.example/pack.zip
   resource-pack-sha1=<sha1 of the file>
   require-resource-pack=true
   ```
   or with a resource-pack plugin.
4. Whenever you add or change a model, regenerate and re-upload the pack and update its SHA-1. Clients cache old versions.

If you already use a pack from Oraxen, Nexo, ItemsAdder or CraftEngine, BetterModel can merge its pack with them, so players get one combined pack. See the BetterModel documentation.

**Quick local test:** copy the generated pack into your own `.minecraft/resourcepacks/`, enable it, press `F3 + T` and join your server.
