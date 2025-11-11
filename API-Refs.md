# API Reference

EnchantmentTheme (`data/<namespace>/enchantment_theme/<id>.json`)\
This file defines the theme itself.
|Field|Type|Description|
|-|-|-|
|`name`|Text|The display name of the theme.|
|`color_code`|Optional<Integer>|An optional integer color code (e.g. `16777088` for yellow) used by the enchantments name in the GUI. If omitted, the name is not colored by the theme, allowing the GUI to control it.|
|`power_providers`|List<PowerProvider>|A list of objects that define which blocks grant enchanting power for this theme.|
|`effects`|Optional<EffectData>|An optional object that defines the particle and sound effects for this theme.|

_Hint: The JSON file format does **not** accept hexadecimal integers. It is recommended to convert a hexadecimal_ `0xFFFF80` _representations to a decimal_ `16777088` _representations._

***
### Effect Data Records
`EffectData` **(Object for** `effects` **field)**\
Defines the ambient effects for an altar of this theme.
|Field|Type|Description|
|-|-|-|
|`iterations`|Integer|The number of times to try and spawn an effect each tick.|
|`chance`|Integer|The chance (as in "1 in X") for each iteration to succeed. 10 means a 1-in-10 (10%) chance per iteration.|
|`particle`|Optional<ParticleEffectData>|An object defining the particle to spawn.|
|`sound`|Optional<SoundEffectData>|An object defining the sound to play.|\

\
`ParticleEffectData` **(Object for** `particle` **field)**
|Field|Type|Description|
|-|-|-|
|`effect`|Particle ID|The resource ID of the particle (e.g., `"minecraft:soul"`).|
|`velocity`|Vec3d`[x,y,z]`|Base velocity vector.|
|`velovity_variance`|Vec3d`[x,y,z]`|Random variance added to the velocity.|
|`offset`|Vec3d`[x,y,z]`|Base spawn offset from the block's center/spawn point.|
|`offset_variance`|Vec3d`[x,y,z]`|Random variance added to the offset.|

\
`SoundEffectData` **(Object for** `sound` **field)**
|Field|Type|Description|
|-|-|-|
|`effect`|Sound ID|The resource ID of the sound event (e.g., `"minecraft:particle.soul_escape"`).|
|`volume`|Float|The base volume (1.0 is default).|
|`volume_variance`|Float|Random variance added to the volume.|
|`pitch`|Float|The base pitch (1.0 is default).|
|`pitch_variance`|Float|Random variance added to the pitch.|

***
### Power Provider Records
`PowerProvider` **(Object in** `power_providers` **list)**\
Defines a single block type or tag that provides power.
|Field|Type|Description|
|-|-|-|
|`blocks`|Block ID or Tag|A single block ID (`"minecraft:bookshelf"`), a list of IDs (`["id1", "id2"]`), or a block tag (`"#minecraft:logs"`).|
|`power`|Integer|The base amount of power this block provides.|
|`bonuses`|Optional<List<PowerBonus>>|A list of conditional bonuses to apply to the base power.|

PowerBonus **(Object in** `bonuses` **list)**\
This is a "dispatch codec," meaning the object's structure changes based on the value of its type field.

\
**Type**: `add_if_block_state`\
Adds a flat bonus if a block state property matches a value.
|Field|Type|Description|
|-|-|-|
|`type`|String|Must be `"add_if_block_state"`.|
|`property`|String|The name of the block state property (e.g., `"lit"`).|
|`value`|String|The string value the property must have (e.g., `"true"`).|
|`bonus`|Integer|The flat power bonus to add if the check passes.|

\
**Type**: `count_items_in_inventory`\
Counts items in a block's inventory (like a Chiseled Bookshelf or Chest) and adds power for each.
|Field|Type|Description|
|-|-|-|
|`type`|String|Must be `"count_items_in_inventory"`.|
|`items`|Item ID or Tag|An item ID (`"minecraft:book"`), list, or item tag (`"#minecraft:books"`) to count.|
|`bonus_per_item`|Integer|The amount of power to add for each matching item.|

\
**Type**: `multiply_by_block_state`\
Multiplies the base power by the integer value of a block state property.
|Field|Type|Description|
|-|-|-|
|`type`|String|Must be `"multiply_by_block_state".`|
|`property`|String|The name of the integer property to use as a multiplier (e.g., `"pickles"` for Sea Pickles, which returns 1-4).|

***
### Theme Assignment
**Theme Assignment (**`data/<namespace>/enchantment_theme_assignments/<name>.json`**)**

This file is a simple key-value map.
* Key: The string Resource ID of an enchantment (e.g., `"minecraft:sharpness"`).
* Value: The string Resource ID of a defined enchantment theme (e.g., `"my_mod:holy"`).

Example: `data/my_mod/assignments/my_mod_enchants.json`
```json
{
  "my_mod:holy_smite": "my_mod:holy",
  "my_mod:unholy_smite": "enchanting_overhauled:nether",
  "minecraft:silk_touch": "enchanting_overhauled:default"
}
```