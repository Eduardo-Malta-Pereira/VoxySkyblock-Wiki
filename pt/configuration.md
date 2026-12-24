# Configuração

[Início](README.md) | [English](../configuration.md)

Arquivo: `config/voxyskyblock-server.toml`.

| Chave | Padrão | O que é |
| --- | --- | --- |
| `islandSize` | 32 | Largura inicial da ilha |
| `upgradeSizes` / `upgradePrices` / `upgradeMoney` | 64, 96, 128, 150 / 16, 48, 128, 256 / 50000, 250000, 1000000, 4000000 | Melhorias de tamanho: tamanhos, preços em item (sem Vault) e em dinheiro (com Vault) |
| `islandDistance` | 512 | Distância entre ilhas. Não mude em um mundo em uso |
| `reservedRadius` | 1024 | Área em volta do 0 0 sem ilhas |
| `islandHeight` | 64 | Altura das ilhas novas |
| `separateDimension` | false | Ilhas em uma dimensão própria |
| `spawnPlatform` / `spawnPlatformHeight` | true / 120 | Plataforma no spawn de um mundo novo |
| `visitorPermissions`, `trustedPermissions`, `memberPermissions`, `moderatorPermissions`, `coownerPermissions` | ver [Jogadores](players.md) | Permissões padrão de cada cargo |
| `newIslandVisits` / `newIslandColor` | locked / indigo | Como uma ilha nova começa |
| `flightPrice` / `flightMoney` | 64 / 5000000 | Preço do voo em item e em dinheiro |
| `sizeUpgradesEnabled`, `flightEnabled`, `growthEnabled`, `yieldEnabled` | true | Liga ou desliga a venda de cada melhoria |
| `newIslandVisitorAllowed` | #minecraft:all_signs | O que visitantes podem usar numa ilha nova (precisa do FTB Chunks) |
| `growthPercent` / `growthPrices` / `growthMoney` | 1, 3, 5, 10 / 16, 32, 64, 128 / 100000, 250000, 500000, 1000000 | Níveis de velocidade |
| `yieldPercent` / `yieldPrices` / `yieldMoney` | 1, 3, 5, 10 / 32, 64, 128, 256 / 200000, 500000, 1000000, 2000000 | Níveis de colheita |
| `paymentItem` | minecraft:nether_star | Item usado para pagar quando não há Vault |
| `blockValues` | blocos de minério e sinalizador | Valor da ilha por bloco, `namespace:bloco=valor` |
| `biomes` | 19 biomas da superfície | Biomas oferecidos, vazio para desligar |
| `biomeItem` / `biomeCost` / `biomeFreeChanges` | minecraft:dragon_egg / 1 / 1 | Custo da troca de bioma |
| `inviteSeconds` / `visitRequestSeconds` | 300 / 120 | Validade de convites e pedidos |
| `trustOptions` / `trustDefaultMinutes` / `trustMaxMinutes` | 30, 120, 1440, 10080 / 60 / 43200 | Confiança temporária, em minutos |
| `homeCooldown` / `visitCooldown` / `spawnCooldown` | 300 / 600 / 180 | Esperas em segundos |
| `bypassLevel` | 2 | Nível de OP que ignora proteção e esperas |
| `netherStructures` | minecraft:fortress, minecraft:bastion_remnant | Estruturas geradas no Nether, vazio para nenhuma |
| `endStructures` | minecraft:end_city | Estruturas geradas no End, vazio para nenhuma |
| `voidRescue` | true | Leva de volta à ilha quem cai no vazio |
| `resetCooldownHours` / `clearInventoryOnReset` | 24 / false | Recomeçar a ilha |
| `clearInventoryOnDelete` | false | Esvazia o inventário dos membros quando a ilha é apagada |
| `teamNameLength` / `valueCooldown` / `saverMaxWidth` | 24 / 60 / 128 | Nome do time, espera do valor, largura no Salvador de Ilhas |

Os blocos acelerados pela melhoria de velocidade podem ser mudados por datapack (tags `voxyskyblock:growth_boost` e `voxyskyblock:growth_machines`), e os textos por resource pack.
