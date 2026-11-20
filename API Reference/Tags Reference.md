Complete catalog of all tags defined or modified by Enchanting Overhauled 3.0.0.

---

## Item Tags (`data/enchanting_overhauled/tags/item/`)

| Tag | Default Values | Purpose |
| :--- | :--- | :--- |
| `#enchanting_overhauled:enchanting_fuel` | `minecraft:lapis_lazuli` | Accepted fuel in the Enchant Menu, Scribe Menu, and Enchanted Tome Telekinetic Bartering. |
| `#enchanting_overhauled:enchantment_source/persistent` | `enchanting_overhauled:enchanted_tome` | Never consumed in Altars, Lecterns, or Anvils; exempt from `UNTAGGED` and `FLEETING` tooltip obfuscation. |
| `#enchanting_overhauled:enchantment_source/fleeting` | `enchanting_overhauled:enchanted_page` | Always reverts to base item on single use (Altar/Scribe); rolls single min-level enchantments in `enchant_randomly`. |
| `#enchanting_overhauled:enchantable/all_melee` | `#minecraft:enchantable/weapon`, `#minecraft:enchantable/mining_loot`, `#minecraft:enchantable/trident`, `minecraft:mace` | Supported item pool for unified melee enchantments (`Sharpness`, `Smite`, `Extermination`, `Impaling`) in `adapted_enchantments`. |
| `#enchanting_overhauled:enchantable/all_ranged` | `#minecraft:enchantable/bow`, `#minecraft:enchantable/crossbow` | Supported item pool for unified ranged enchantments (`Power`, `Punch`, `Flame`, `Infinity`, `Multishot`, `Piercing`, `Quick Charge`) in `adapted_enchantments`. |
| `#enchanting_overhauled:all_ammunition` | `#minecraft:arrows`, `minecraft:firework_rocket` | Ammunition types saved by the adapted `Infinity` enchantment. |

### Modified Vanilla Item Tag (`scribe_menu` datapack)
* `#minecraft:lectern_books`: Appends `minecraft:enchanted_book` and `enchanting_overhauled:enchanted_tome`.

---

## Block Tags (`data/enchanting_overhauled/tags/block/`)

| Tag | Default Values | Purpose |
| :--- | :--- | :--- |
| `#enchanting_overhauled:enchanted_book_idle_target` | `minecraft:bookshelf`, `minecraft:chiseled_bookshelf`, `minecraft:lectern` | Valid roosting targets, minion-summoning sources, shelving targets, and Stronghold Library proximity anchors for flying book entities. |

### Modified Vanilla Block Tags (`enchanting_altar` datapack)
* `#minecraft:mineable/pickaxe` & `#minecraft:needs_diamond_tool`: Appends `enchanting_overhauled:deactivated_enchanting_table` and `enchanting_overhauled:disturbed_enchanting_table`.

---

## Entity Type Tags (`data/enchanting_overhauled/tags/entity_type/`)

| Tag | Default Values | Purpose |
| :--- | :--- | :--- |
| `#enchanting_overhauled:immune_to_magic_missile` | `enchanting_overhauled:enchanted_book`, `enchanting_overhauled:enchanted_tome` | Entities that Magic Missiles pass through without harming. |
| `#enchanting_overhauled:enchanted_tome_allies` | `enchanting_overhauled:enchanted_tome`, `enchanting_overhauled:enchanted_book` | Allied entities rallied on provocation (16-block radius) and spared by built-in offensive AI spells. |
| `#enchanting_overhauled:enchanted_tome_avoid_collateral` | `creeper`, `ender_dragon`, `wither`, `iron_golem`, `snow_golem` | High-risk collateral mobs excluded from flying book aggro and collateral spell damage. |
| `#enchanting_overhauled:enchanted_tome_neutral` | `#enchanting_overhauled:enchanted_tome_avoid_collateral`, `enchanting_overhauled:mirage`, + 46 passive/neutral vanilla mobs | Neutral bystanders ignored by unprovoked flying books and built-in AoE spells. |

---

## Biome Tags (`data/enchanting_overhauled/tags/worldgen/biome/`)

| Tag | Default Values | Purpose |
| :--- | :--- | :--- |
| `#enchanting_overhauled:has_structure/enchanted_library` | `#minecraft:is_mountain`, `#minecraft:is_hill`, `#minecraft:is_forest` | Biomes where the **Enchanted Library** structure generates (`enchanted_library_structure` pack). |
| `#enchanting_overhauled:has_structure/scribes_rise` | `#minecraft:is_mountain`, `#minecraft:is_hill`, `#minecraft:is_forest` | Biomes where the **Scribe's Rise** tower structure generates (`scribes_rise_structure` pack). |
| `#enchanting_overhauled:spawns_enchanted_book` | *(empty by default — modpack hook)* | Biomes where **Enchanted Book** mobs spawn naturally as monsters (weight `5`, group `1–4`). |

---

## Enchantment & Magic School Convention Tags

| Convention Tag Path | Purpose |
| :--- | :--- |
| `#<namespace>:theme/<theme_id>` (`data/<ns>/tags/enchantment/theme/<id>.json`) | Assigns enchantments to the matching `<namespace>:<theme_id>` Enchantment Theme. |
| `#<namespace>:school/<school_id>` (`data/<ns>/tags/enchantment/school/<id>.json`) | Assigns enchantments to the matching `<namespace>:<school_id>` Magic School. |
| `#<namespace>:cycle/<cycle_id>` (`data/<ns>/tags/magic_school/cycle/<id>.json`) | Groups sibling Magic Schools into a shared Magic Cycle (`2×` AI spell affinity & `75%` minion inheritance). Built-in cycles: `vitality`, `cognition`, `material`. |
