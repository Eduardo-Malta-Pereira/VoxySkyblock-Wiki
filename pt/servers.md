# Donos de servidor

[Início](README.md) | [English](../servers.md)

## Criar o mundo

Antes de o mundo existir, coloque no `server.properties`:

```
level-type=voxyskyblock\:voxy_skyblock
```

No modo solo, escolha o tipo de mundo **Voxy Skyblock**. O mundo normal é vazio, o Nether gera fortalezas e bastiões, e o End mantém a ilha do dragão e gera cidades do End longe dela. As duas listas mudam em `netherStructures` e `endStructures` (veja [Configuração](configuration.md)); só chunks novos mudam. Mundos criados com outro mod de skyblock não são convertidos.

Para manter o mundo normal e colocar as ilhas em uma dimensão própria, use `separateDimension = true` antes da primeira ilha.

Em um mundo novo o mod cria, uma única vez, uma pequena plataforma no spawn com uma placa. Ela é de blocos comuns e não é protegida pelo mod. Defina o seu spawn com `/is setspawn`.

## Ilhas iniciais próprias

O mod traz duas: **Clássica** e **Vazio**. Para criar as suas, como operador:

1. Construa a ilha e coloque um **Marcador de Nascimento** onde os jogadores vão aparecer.
2. Com o **Salvador de Ilhas** na mão, clique esquerdo em um canto e direito no canto oposto.
3. Agachado, clique direito para abrir o menu e salvar.

Os dois itens ficam na aba de ferramentas do criativo. As ilhas salvas vão para `config/voxyskyblock/islands/` como `.nbt` (com o conteúdo dos baús) e `.json` (nome, descrição, ordem). Com arquivos na pasta, só eles aparecem. No primeiro salvamento as duas ilhas do mod são copiadas para lá.

Se a ilha for maior que a borda inicial (`islandSize`), a borda corta a ilha e o Salvador de Ilhas avisa ao salvar. Os jogadores alcançam o resto com as melhorias de tamanho. Para dar a uma ilha a própria borda inicial, coloque `"size": 60` no `.json` dela; o `islandSize` da config é o padrão.

## Proteção

A proteção das ilhas vem só do FTB Chunks e do FTB Teams: cada ilha vira um grupo com chunks em claim, o que cobre também explosões, pistões e máquinas. Os chunks da ilha contam no limite de claims do time. Sem o FTB, o mod não protege nada.

Os donos das ilhas podem liberar blocos, itens ou entidades por id (ou `#tag`) para um cargo, mesmo dentro da claim, no menu em **Usos liberados** ou com `/is allow <cargo> add|remove <id>`. Placas vêm liberadas para visitantes, para as placas de loja de plugins funcionarem (`newIslandVisitorAllowed`).

`/is bypass` permite que um operador atravesse as bordas.

## Pagamentos

Com Vault e um plugin de economia em um servidor híbrido, os preços são cobrados em dinheiro (`upgradeMoney`, `flightMoney`, `growthMoney`, `yieldMoney`). Sem eles, são pagos com o `paymentItem` (`upgradePrices`, `flightPrice` e assim por diante). Cada melhoria pode ser desligada com `sizeUpgradesEnabled`, `flightEnabled`, `growthEnabled` e `yieldEnabled`.

## Recompensas de missão

`/is upgrade <jogador>` dá o próximo tamanho e `/is size <jogador> <blocos>` define o tamanho.

## Bom saber

- Faça um backup antes de adicionar o mod a um mundo importante.
- Ilhas apagadas ou recomeçadas continuam no mundo; o espaço delas ainda não é reaproveitado.
- Lojas, warps, geradores e banco não fazem parte do mod.
