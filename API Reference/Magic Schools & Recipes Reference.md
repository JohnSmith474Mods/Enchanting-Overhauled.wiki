## Magic Schools (`minecraft:magic_school`)

* **Registry Key:** `minecraft:magic_school`
* **Datapack Path:** `data/<namespace>/magic_school/<id>.json`
* **Enchantment Assignment Tag:** `data/<namespace>/tags/enchantment/school/<id>.json` (`#<namespace>:school/<id>`)
* **Cycle Tag Convention:** `data/<namespace>/tags/magic_school/cycle/<cycle_id>.json` *(any `magic_school` tag whose path starts with `"cycle/"` is recognized as a Magic Cycle)*
* **Fallback School:** `enchanting_overhauled:aberration` (hardcoded fallback; color `16755200` / `#FFAA00`, translation key `"magic_school.enchanting_overhauled.aberration"`, prefix key `"magic_school.enchanting_overhauled.aberrant_prefix"`).

### `MagicSchool` Schema

| Field | Type | Required | Default | Description |
| :--- | :--- | :---: | :---: | :--- |
| `id` | `String` | Yes | — | School identifier string (e.g., `"abjuration"`). |
| `translation_key` | `String` | Yes | — | Language key for the School's display name (e.g., `"magic_school.enchanting_overhauled.abjuration"`). |
| `color_code` | `Integer` | No | `0xFFFFFFFF` (White) | Decimal RGB integer used to color the School suffix in dynamic item/entity names. |

### Example: `data/my_mod/magic_school/chronomancy.json`

```json
{
  "id": "chronomancy",
  "translation_key": "magic_school.my_mod.chronomancy",
  "color_code": 5636095
}
```

### Explicit NBT Attribution (`ArcaneItemNamingUtil`)

Stored inside `minecraft:custom_data` on an `ItemStack` (or via `ArcaneItemNamingUtil.setExplicitAttribution`):

| NBT Key | Type | Value Format |
| :--- | :--- | :--- |
| `"enchanting_overhauled:theme"` | `String` | Resource ID of an `enchantment_theme` (e.g., `"enchanting_overhauled:infernal"`). |
| `"enchanting_overhauled:school"` | `String` | Resource ID of a `magic_school` (e.g., `"enchanting_overhauled:obliteration"`). |

---

## Enchant Recipes (`minecraft:enchant_recipe`)

* **Registry Key:** `minecraft:enchant_recipe`
* **Datapack Path:** `data/<namespace>/enchant_recipe/<id>.json`

### `EnchantRecipe` Schema

| Field | Type | Required | Default | Description |
| :--- | :--- | :---: | :---: | :--- |
| `input` | `HolderSet<Item>` | Yes | — | Single item ID, list of item IDs, or `#item_tag` accepted for forward transmutation. On reverse transmutation (Grindstone / source depletion), reverts to the **first item** in this set. |
| `output` | `Holder<Item>` | Yes | — | Single output item ID produced when enchanted. |
| `attachment` | `EnchantmentAttachment` (`String`) | Yes | — | One of `"stored"`, `"applied"`, or `"void"` (see table below). |
| `enchantability` | `Integer` | No | `1` | Base enchantability contributed to Altar enchanting power and bonus level rolls (clamped to `>= 1`). |

### `EnchantmentAttachment` Values

| Value | Target Data Component | Behavior |
| :--- | :--- | :--- |
| `"stored"` | `minecraft:stored_enchantments` | Stores enchantments as a catalyst (e.g., `Book → Enchanted Book`, `Paper → Enchanted Page`). Bypasses `Enchantment.canEnchant` restrictions on Anvils. |
| `"applied"` | `minecraft:enchantments` | Applies enchantments directly onto the output item as active equipment enchantments. |
| `"void"` | *(none)* | Consumes/discards the enchantment and outputs the transmuted item cleanly (e.g., `Golden Apple → Enchanted Golden Apple`, `Splash Potion → Bottle o' Enchanting`). |

### Example: `data/enchanting_overhauled/enchant_recipe/enchanted_page.json`

```json
{
  "input": "minecraft:paper",
  "output": "enchanting_overhauled:enchanted_page",
  "attachment": "stored",
  "enchantability": 1
}
```
