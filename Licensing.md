# Licensing

ModelNPCs needs a license key to run.

## Using your key

Put it into `config.yml`:

```yaml
license:
  key: "XXXXX-XXXXX-XXXXX-XXXXX"
```

Then restart the server or run `/modelnpcs reload`.

## How it works

- A license is valid for **one year** and has a limited number of **IP slots**.
- An IP slot is the public IP address of a server running the plugin. Running the same key on more IPs than you have slots is not possible.
- The key is verified **when the server starts** and **every 6 hours**.
- If the license server is unreachable, the plugin keeps running for up to **72 hours** from its last successful check. A brand-new key needs a connection the first time.
- A slot that has not been used for **30 days** is released automatically.

Check your license any time with `/modelnpcs license`.

## What the messages mean

| Message | Meaning and fix |
|---|---|
| License key is missing | Set `license.key` in `config.yml` |
| Invalid license key | Check the key for typos |
| License has expired | Renew it, then run `/modelnpcs reload` |
| License has been revoked | Contact support |
| Already used on the maximum number of IP addresses | Buy another slot, or ask support to free a slot if you moved servers |
| License server is unreachable and there is no valid offline copy | First check needs internet access; make sure the server can reach the license server over HTTPS |
| Response has no valid signature | A proxy or firewall is changing the response; contact support |

If the license becomes invalid while the server is running, the NPCs disappear and return automatically once the license is valid again. The plugin itself stays loaded.

## Renewing, extra slots, moving servers

Contact me on **[Discord](https://discord.com/users/670268804034723843)** (Discord ID: `670268804034723843`).
