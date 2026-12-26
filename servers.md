# Server owners

[Home](README.md) | [Português](pt/servers.md)

## World setup

Before the world is created, set this in `server.properties`:

```
level-type=voxyskyblock\:voxy_skyblock
```

In single player, pick the **Voxy Skyblock** world type. The overworld is empty, the Nether generates fortresses and bastions, and the End keeps the dragon island and generates End cities far from it. Change both lists with `netherStructures` and `endStructures` (see [Configuration](configuration.md)); only new chunks change. Worlds made with another skyblock mod are not converted.

To keep a normal overworld and put islands in their own dimension, set `separateDimension = true` before the first island.

On a new world the mod builds a small platform at spawn, once, with a sign. It is made of normal blocks and is not protected by the mod. Set your own spawn with `/is setspawn`.

## Your own starting islands

The mod has two: **Classic** and **Void**. To make your own, as an operator:

1. Build the island and place a **Spawn Marker** where players will appear.
2. Holding the **Island Saver**, left click one corner and right click the opposite one.
3. Sneak and right click to open the menu and save.

Both items are in the creative tools tab. Saved islands go to `config/voxyskyblock/islands/` as `.nbt` (with chest contents) and `.json` (name, description, order). When the folder has files, only those are offered. On the first save the two built in islands are copied there.

If an island is wider than the starting border (`islandSize`), the border cuts it and the Island Saver warns you when saving. Players reach the rest with the size upgrades. To give one island its own starting border, add `"size": 60` to its `.json`; the config `islandSize` is the default.

## Protection

Island protection comes only from Voxy Claims: each island becomes a group with claimed chunks, which also covers explosions, pistons and machines. Island members are the group members, trusted friends become allies, and the claims ignore the claim limit and reach one chunk beyond the border. Without Voxy Claims the mod protects nothing. FTB Chunks and FTB Teams are no longer used.

`/is bypass` lets an operator cross island borders.

## Payments

With Vault and an economy plugin on a hybrid server, upgrades are charged in money (`upgradeMoney`, `growthMoney`, `yieldMoney`). The speed and harvest upgrades are only sold with Vault. Without it, only the size upgrade is sold, paid with `paymentItem` (a dragon egg by default, `upgradePrices` for the amounts). The mod does not sell island flight; use a plugin for that.

## Quest rewards

`/is upgrade <player>` gives the next island size and `/is size <player> <blocks>` sets it.

## Good to know

- Make a backup before adding the mod to a world you care about.
- Deleted or restarted islands stay in the world; their space is not reused yet.
- Shops, warps, generators and banks are not part of the mod.
