Enchanting Overhauled 3.0.0 introduces two data-driven registries that replace hardcoded transmutations and platform-specific loot modifiers: **`enchant_recipe`** and **`loot_injection`**. Both work identically across **Fabric**, **Forge**, and **NeoForge**.

---

## 1. Creating Enchant Recipes (`enchant_recipe`)

Enchant Recipes define how mundane items transmute when enchanted in an **Enchanting Altar**, an **Anvil** (when enabled), via **Telekinetic Bartering** with an Enchanted Tome, or through the `enchanting_overhauled:enchant_randomly` loot function—as well as how they **reverse-transmute** in a **Grindstone** or when their stored enchantments are depleted.

* **Path:** `data/<namespace>/enchant_recipe/<recipe_id>.json`

### Attachment Modes
* **`"stored"`:** Attaches enchantments to `minecraft:stored_enchantments` (used for catalysts like `Book → Enchanted Book` and `Paper → Enchanted Page`).
* **`"applied"`:** Attaches enchantments to `minecraft:enchantments` (used when transmuting an unenchanted base item into active enchanted gear).
* **`"void"`:** Discards the enchantment after transmuting the item (used for consumable artifacts like `Golden Apple → Enchanted Golden Apple` and `Splash Potion → Bottle o' Enchanting`).

### Example 1: Stored Catalyst (`data/my_mod/enchant_recipe/rune_tablet.json`)

```json
{
  "input": "my_mod:blank_tablet",
  "output": "my_mod:enchanted_tablet",
  "attachment": "stored",
  "enchantability": 12
}
```

When a player enchants `my_mod:blank_tablet`, it transforms into `my_mod:enchanted_tablet` carrying `STORED_ENCHANTMENTS`. When disenchanted in a Grindstone—or when its final stored enchantment is consumed in an Altar or Lectern—it automatically reverts back to `my_mod:blank_tablet` (preserving any curses on the output).

### Example 2: Void Transmutation (`data/my_mod/enchant_recipe/arcane_crystal.json`)

```json
{
  "input": "#my_mod:raw_crystals",
  "output": "my_mod:charged_crystal",
  "attachment": "void",
  "enchantability": 1
}
```

*(Note: When `input` is a tag or list of items, reverse transmutation reverts to the first item resolved in the `input` set.)*

---

## 2. Cross-Platform Loot Injection (`loot_injection`)

In 2.1.6, loot injection required separate NeoForge Global Loot Modifiers and Fabric `loot_injections` maps. In **3.0.0**, both are superseded by a single unified dynamic registry: **`minecraft:loot_injection`**.

* **Path:** `data/<namespace>/loot_injection/<injection_id>.json`

### How It Works
On server boot and `/reload`, `LootInjectionHandler` reads every `loot_injection` JSON across all active datapacks. For each destination loot table listed in `targets`, it appends one new `LootPool` (`rolls = 1`) referencing each nested loot table in `injections`.

### Step 1: Create Your Nested Loot Table
Create a standard Minecraft loot table at `data/my_mod/loot_table/inject/arcane_relics.json`. You can use Enchanting Overhauled's custom enchanting loot functions to populate it with themed Tomes, Books, and Pages:

```json
{
  "pools": [
    {
      "rolls": 1,
      "entries": [
        {
          "type": "minecraft:item",
          "name": "enchanting_overhauled:enchanted_tome",
          "weight": 2,
          "functions": [
            {
              "function": "enchanting_overhauled:enchant_randomly",
              "treasure": true
            }
          ]
        },
        {
          "type": "minecraft:item",
          "name": "minecraft:paper",
          "weight": 5,
          "functions": [
            {
              "function": "enchanting_overhauled:enchant_randomly",
              "options": "#my_mod:theme/holy"
            }
          ]
        },
        {
          "type": "minecraft:empty",
          "weight": 13
        }
      ]
    }
  ]
}
```

> **Tip:** Notice how `enchanting_overhauled:enchant_randomly` on `minecraft:paper` automatically runs the `paper → enchanted_page` **Enchant Recipe** and delegates to `enchant_fleeting_source`!

### Step 2: Register the Injection Mapping
Create `data/my_mod/loot_injection/arcane_relics.json`:

```json
{
  "targets": [
    "minecraft:chests/stronghold_library",
    "minecraft:chests/ancient_city",
    "my_mod:chests/cathedral_vault"
  ],
  "injections": [
    "my_mod:inject/arcane_relics"
  ]
}
```

---

## 3. Choosing the Right Custom Loot Function

All 4 custom loot functions support optional `"conditions"`, `"options"` (enchantment ID, list, or `#tag`), and `"treasure"` (boolean, default `false`, evaluated when `options` is omitted):

| Function ID | Behavior |
| :--- | :--- |
| `enchanting_overhauled:enchant_randomly` | **Smart dispatcher:** evaluates `EnchantRecipe` first (returning immediately for `void` recipes), then delegates stored sources by item tag (`#enchantment_source/fleeting` → fleeting, `#enchantment_source/persistent` → persistent, else standard source), and applies a random-level enchantment to normal enchantable gear. |
| `enchanting_overhauled:enchant_fleeting_source` | Adds 1 enchantment strictly at its **minimum natural level** (`Level I`) into `STORED_ENCHANTMENTS`. |
| `enchanting_overhauled:enchant_source` | Adds 1 enchantment at a random level (`min..max`) into `STORED_ENCHANTMENTS`. |
| `enchanting_overhauled:enchant_persistent_source` | Populates `STORED_ENCHANTMENTS` with up to `min(tome_enchantment_amount, max_enchantment_amount)` compatible enchantments, rolling `maxLevel + 1` when `tomes_have_greater_enchantments` is enabled. |

*(Full field schemas are documented in **[Loot & Worldgen Reference](loot-&-worldgen-reference)**.)*

---

➡️ Next Page: **[AI Spells & Spell Fields](ai-spells-&-spell-fields)**
