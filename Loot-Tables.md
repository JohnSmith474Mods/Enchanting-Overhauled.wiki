Enchanting Overhauled injects the Enchanted Tomes into a variety of loot tables by default. However, this might not be enough for Modpack developers trying to balance their pack. It also would not allow Mod Developers to easily introduce compatibility between their mod and Enchanting Overhauled.

For these reasons, Enchanting Overhauled implements a data driven loot injection system which allows specifying which tables to inject into.

There exist 4 different loot rarity groups within Enchanting Overhauled, but only two of them are in use by default:
* `COMMON`: `5%` for generating an Enchanted Tome
* `UNCOMMON`: `20%` for generating an Enchanted Tome
* `RARE`: `45%` for generating an Enchanted Tome
* `EPIC`: `80%` for generating an Enchanted Tome

These loot chances can be configured in the games config.

## NeoForge
On NeoForge, the Global Loot Modifiers API is used in combination with the Enchanting Overhauled Config.
Specify the loot modifiers within the `data/neoforge/loot_modifiers/global_loot_modifiers.json` file like so:
```json
{
  "entries": [
    "<namespace>:<filename>",
    "<namespace>:<filename>"
  ],
  "replace": false
}
```
ModPack developers may want to set the `replace` flag to `true` if they wish to completely change all active loot modifiers. Mod developers should keep the flag `false` to ensure compatibility with other mods.

_Note that the_ `<filename>` _should **not** be suffixed with the_ `.json` _file ending._

The specified entries should then be located in the `data/<namespace>/loot_modifiers/` folder:

As an example, here is the `inject_tome_rare.json` loot modifier from Enchanting Overhauled 2.0.2 found at `data/enchanting_overhauled/loot_modifiers/`:
```json
{
  "type": "enchanting_overhauled:tome_injection",
  "conditions": [
    {
      "condition": "minecraft:any_of",
      "terms": [
        {
          "condition": "neoforge:loot_table_id",
          "loot_table_id": "minecraft:chests/ancient_city"
        },
        {
          "condition": "neoforge:loot_table_id",
          "loot_table_id": "minecraft:chests/bastion_treasure"
        },
        {
          "condition": "neoforge:loot_table_id",
          "loot_table_id": "minecraft:chests/buried_treasure"
        },
        {
          "condition": "neoforge:loot_table_id",
          "loot_table_id": "minecraft:chests/end_city_treasure"
        },
        {
          "condition": "neoforge:loot_table_id",
          "loot_table_id": "minecraft:chests/jungle_temple"
        },
        {
          "condition": "neoforge:loot_table_id",
          "loot_table_id": "minecraft:chests/stronghold_library"
        },
        {
          "condition": "neoforge:loot_table_id",
          "loot_table_id": "minecraft:chests/woodland_mansion"
        }
      ]
    }
  ],
  "rarity": "rare"
}
```

The `type` is set to `enchanting_overhauled:tome_injection`, although you could possibly use other types as well, just not with Enchanting Overhauled's configurable `rarity` option. More on this in the official [NeoForge Documentation](https://docs.neoforged.net/docs/1.20.6/resources/server/glm).

## Fabric
On Fabric, the loot table injection implementation is much simpler and less powerful.

### Adding new loot tables to inject into:
Create a `.json` file located at: `data/<namespace>/loot_injections`.
This file is a simple map, which assigns a loot table a rarity:
```json
{
  "minecraft:chests/ancient_city": "rare",
  "minecraft:chests/bastion_treasure": "rare",
  "minecraft:chests/buried_treasure": "rare",
  "minecraft:chests/end_city_treasure": "rare",
  "minecraft:chests/jungle_temple": "rare",
  "minecraft:chests/stronghold_library": "rare",
  "minecraft:chests/woodland_mansion": "rare",
  "minecraft:chests/desert_pyramid": "uncommon",
  "minecraft:chests/simple_dungeon": "uncommon"
}
```

The files of all namespaces are then merged during runtime.

To change the default loot table injections of Enchanting Overhauled, you must overwrite the default.json by creating a `default.json` file in your data pack's `data/enchanting_overhauled/loot_injections/` folder.