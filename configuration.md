# Configuration

[Home](README.md) | [Português](pt/configuration.md)

File: `config/voxyskyblock-server.toml`.

| Key | Default | Meaning |
| --- | --- | --- |
| `islandSize` | 32 | Starting island width |
| `upgradeSizes` / `upgradePrices` / `upgradeMoney` | 64, 96, 128, 150 / 16, 48, 128, 256 / 50000, 250000, 1000000, 4000000 | Size upgrades: sizes, prices in items (no Vault) and in money (Vault) |
| `islandDistance` | 512 | Distance between islands. Do not change on a world in use |
| `reservedRadius` | 1024 | Area around 0 0 without islands |
| `islandHeight` | 64 | Height of new islands |
| `separateDimension` | false | Islands in their own dimension |
| `spawnPlatform` / `spawnPlatformHeight` | true / 120 | Platform at spawn of a new world |
| `visitorPermissions`, `trustedPermissions`, `memberPermissions`, `moderatorPermissions`, `coownerPermissions` | see [Players](players.md) | Default permissions of each rank |
| `newIslandVisits` / `newIslandColor` | locked / indigo | How a new island starts |
| `flightPrice` / `flightMoney` | 64 / 5000000 | Flight price in items and in money |
| `sizeUpgradesEnabled`, `flightEnabled`, `growthEnabled`, `yieldEnabled` | true | Turns the sale of each upgrade on or off |
| `newIslandVisitorAllowed` | #minecraft:all_signs | What visitors may use on a new island (needs FTB Chunks) |
| `growthPercent` / `growthPrices` / `growthMoney` | 1, 3, 5, 10 / 16, 32, 64, 128 / 100000, 250000, 500000, 1000000 | Growth speed levels |
| `yieldPercent` / `yieldPrices` / `yieldMoney` | 1, 3, 5, 10 / 32, 64, 128, 256 / 200000, 500000, 1000000, 2000000 | Harvest levels |
| `paymentItem` | minecraft:nether_star | Item used to pay when there is no Vault |
| `blockValues` | storage blocks and beacon | Island value per block, `namespace:block=value` |
| `biomes` | 19 surface biomes | Biomes offered, empty to disable |
| `biomeItem` / `biomeCost` / `biomeFreeChanges` | minecraft:dragon_egg / 1 / 1 | Biome change cost |
| `inviteSeconds` / `visitRequestSeconds` | 300 / 120 | How long invitations and requests last |
| `trustOptions` / `trustDefaultMinutes` / `trustMaxMinutes` | 30, 120, 1440, 10080 / 60 / 43200 | Temporary trust, in minutes |
| `homeCooldown` / `visitCooldown` / `spawnCooldown` | 300 / 600 / 180 | Cooldowns in seconds |
| `bypassLevel` | 2 | Operator level that ignores protection and cooldowns |
| `netherStructures` | minecraft:fortress, minecraft:bastion_remnant | Structures generated in the Nether, empty for none |
| `endStructures` | minecraft:end_city | Structures generated in the End, empty for none |
| `voidRescue` | true | Takes players who fall into the void back to the island |
| `resetCooldownHours` / `clearInventoryOnReset` | 24 / false | Starting over |
| `clearInventoryOnDelete` | false | Empties members' inventories when an island is deleted |
| `teamNameLength` / `valueCooldown` / `saverMaxWidth` | 24 / 60 / 128 | Team name length, value count wait, Island Saver width |

Crop blocks boosted by the speed upgrade can be changed with a datapack (tags `voxyskyblock:growth_boost` and `voxyskyblock:growth_machines`), and texts with a resource pack.
