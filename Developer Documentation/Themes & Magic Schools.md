This guide shows how to create custom **Enchantment Themes**, define custom **Magic Schools** and **Magic Cycles**, assign enchantments to them via tags, and avoid `AdminSchoolValidator` warnings.

*(For exhaustive field tables and default values, see **[Enchantment Themes Reference](enchantment-themes-reference)** and **[Magic Schools & Recipes Reference](magic-schools-&-recipes-reference)**.)*

---

## 1. Creating a Custom Enchantment Theme

Create a JSON file at `data/<your_namespace>/enchantment_theme/<theme_id>.json`.

### Example: `data/my_mod/enchantment_theme/holy.json`

```json
{
  "name": {
    "text": "Holy"
  },
  "color_code": 16776960,
  "power_providers": [
    {
      "blocks": "minecraft:amethyst_block",
      "power": 2
    },
    {
      "blocks": "#minecraft:candles",
      "power": 1,
      "bonuses": [
        {
          "type": "multiply_by_block_state",
          "property": "candles"
        },
        {
          "type": "add_if_block_state",
          "property": "lit",
          "value": "true",
          "bonus": 1
        }
      ]
    },
    {
      "blocks": "minecraft:chiseled_bookshelf",
      "power": 1,
      "bonuses": [
        {
          "type": "count_items_in_inventory",
          "items": "minecraft:enchanted_book",
          "bonus_per_item": 2
        }
      ]
    }
  ],
  "effects": {
    "iterations": 24,
    "chance": 40,
    "particle": {
      "effect": "minecraft:enchant",
      "velocity": [0.0, 0.1, 0.0],
      "velocity_variance": [0.05, 0.01, 0.05],
      "offset": [0.0, 0.2, 0.0],
      "offset_variance": [0.5, 0.5, 0.5]
    },
    "sound": {
      "effect": "minecraft:block.amethyst_block.chime",
      "volume": 0.5,
      "volume_variance": 0.1,
      "pitch": 1.2,
      "pitch_variance": 0.2
    }
  }
}
```

> **Tip:** JSON does not support hexadecimal integer literals (`0xFFFF00`). Convert RGB hex colors to decimal integers (`16776960`). Also note that `multiply_by_block_state` multiplies the provider's base `power` by the integer block-state property (so `power` should be non-zero when using `multiply_by_block_state`, e.g., `1` for candles).

---

## 2. Assigning Enchantments to a Theme

Theme assignment uses standard Minecraft **enchantment tags** matching the Theme's namespace and ID:

* **Convention:** `data/<theme_namespace>/tags/enchantment/theme/<theme_id>.json`

To assign enchantments to your custom `my_mod:holy` theme:

### Example: `data/my_mod/tags/enchantment/theme/holy.json`

```json
{
  "replace": false,
  "values": [
    "my_mod:holy_smite",
    "minecraft:smite"
  ]
}
```

To add third-party enchantments to one of Enchanting Overhauled's built-in Themes (such as `enchanting_overhauled:infernal`), create `data/enchanting_overhauled/tags/enchantment/theme/infernal.json` with `"replace": false`:

```json
{
  "replace": false,
  "values": [
    "my_mod:solar_flare"
  ]
}
```

*(Any enchantment not present in any non-Common theme tag automatically falls back to `enchanting_overhauled:common`. Setting `"replace": true` lets modpacks completely reassign a built-in Theme's enchantment list.)*

---

## 3. Creating a Custom Magic School

Create a JSON file at `data/<your_namespace>/magic_school/<school_id>.json`:

### Example: `data/my_mod/magic_school/chronomancy.json`

```json
{
  "id": "chronomancy",
  "translation_key": "magic_school.my_mod.chronomancy",
  "color_code": 5636095
}
```

Then provide the display name in your language file (`assets/my_mod/lang/en_us.json`):

```json
{
  "magic_school.my_mod.chronomancy": "Chronomancy"
}
```

---

## 4. Assigning Enchantments to a Magic School & Magic Cycles

### Assigning Enchantments
Just like Themes, Magic Schools resolve membership via enchantment tags:

* **Convention:** `data/<school_namespace>/tags/enchantment/school/<school_id>.json`

```json
{
  "replace": false,
  "values": [
    "my_mod:time_dilation",
    "my_mod:temporal_anchor"
  ]
}
```

### Grouping Schools into a Magic Cycle
To link sibling Schools together (granting **`2×` AI spell affinity** and **`75%` minion cycle inheritance** between sibling Schools), add a Magic School tag whose path starts with `cycle/`:

* **Convention:** `data/<namespace>/tags/magic_school/cycle/<cycle_id>.json`

```json
{
  "replace": false,
  "values": [
    "my_mod:chronomancy",
    "enchanting_overhauled:divination",
    "enchanting_overhauled:translation"
  ]
}
```

---

## 5. `AdminSchoolValidator` Audits

On server start, `/reload`, and whenever an operator (permission level `2+`) logs in, `AdminSchoolValidator` scans every registered enchantment in `Registries.ENCHANTMENT`:

* **0 matching schools:** Flags the enchantment as **Aberrant (unassigned)**.
* **2+ matching schools:** Flags a **Multi-School Conflict**.

Assigning every custom enchantment to **exactly one** `#*:school/*` tag keeps server logs clean and ensures proper arcane naming and flying book spell affinities.

---

## 6. Explicit Theme & School NBT Overrides

For custom quest rewards, boss drops, or `/give` commands, you can override an item's or flying book's resolved Theme and School directly via `minecraft:custom_data` (or `ArcaneItemNamingUtil.setExplicitAttribution` in Java):

* `"enchanting_overhauled:theme"`: `"<namespace>:<theme_id>"`
* `"enchanting_overhauled:school"`: `"<namespace>:<school_id>"`

*(Explicit non-`common` / non-`aberration` overrides take priority over stored enchantment weighting.)*

---

➡️ Next Page: **[Enchant Recipes & Loot Injection](enchant-recipes-&-loot-injection)**
