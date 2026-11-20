* **Registry Key:** `minecraft:enchantment_theme`
* **Datapack Path:** `data/<namespace>/enchantment_theme/<id>.json`
* **Enchantment Assignment Tag:** `data/<namespace>/tags/enchantment/theme/<id>.json` (`#<namespace>:theme/<id>`)
* **Fallback Theme:** `enchanting_overhauled:common` *(any theme with path `"common"` is treated as common)*

---

## `EnchantmentTheme`

| Field | Type | Required | Default | Description |
| :--- | :--- | :---: | :---: | :--- |
| `name` | `Component` (`ComponentSerialization.CODEC`) | Yes | — | Text component representing the Theme's display name (e.g., `{"text": "Infernal"}`). |
| `color_code` | `Integer` | No | *(none)* | Optional decimal RGB integer color (e.g., `16727808` for `#FF3F00`). If omitted, GUI/tooltip defaults apply. |
| `power_providers` | `List<PowerProvider>` | Yes | — | Blocks and conditional bonuses that supply Altar enchanting power for this Theme. |
| `effects` | `EffectData` | No | *(none)* | Ambient particles and sounds played near an activated Altar when this Theme is dominant. |

> **Note:** JSON does not accept hexadecimal literals. Convert `#RRGGBB` hex colors to decimal integers before placing them in `color_code`.

---

## `PowerProvider`

An entry inside `power_providers`:

| Field | Type | Required | Default | Description |
| :--- | :--- | :---: | :---: | :--- |
| `blocks` | `HolderSet<Block>` | Yes | — | Single block ID (`"minecraft:blue_ice"`), list of block IDs, or block tag (`"#minecraft:candles"`). |
| `power` | `Integer` | Yes | — | Base enchanting power contributed by a matching block. |
| `bonuses` | `List<PowerBonus>` | No | `[]` | Conditional power modifiers evaluated against the block's state or container inventory. |

---

## `PowerBonus` (Dispatch Codec on `"type"`)

### `"type": "add_if_block_state"` (`AddIfBlockStateBonus`)
Adds a flat bonus if the block has a property matching the expected string value (case-insensitive).

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `type` | `String` | Yes | `"add_if_block_state"` |
| `property` | `String` | Yes | Block state property name (e.g., `"lit"`). |
| `value` | `String` | Yes | Expected property value string (e.g., `"true"`). |
| `bonus` | `Integer` | Yes | Flat power added when the check passes. |

### `"type": "count_items_in_inventory"` (`CountItemsInInventoryBonus`)
Counts matching items across all slots of a `Container` block entity (e.g., Chiseled Bookshelf, Chest) and adds power per item.

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `type` | `String` | Yes | `"count_items_in_inventory"` |
| `items` | `HolderSet<Item>` | Yes | Single item ID (`"minecraft:enchanted_book"`), list of IDs, or item tag (`"#minecraft:books"`). |
| `bonus_per_item` | `Integer` | Yes | Power added per matching item count. |

### `"type": "multiply_by_block_state"` (`MultiplyByBlockStateBonus`)
Multiplies the provider's base `power` by the integer value of a block state `IntegerProperty` (`totalPower = totalPower - basePower + (basePower * propertyValue)`).

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `type` | `String` | Yes | `"multiply_by_block_state"` |
| `property` | `String` | Yes | Name of an integer block state property (e.g., `"candles"` or `"pickles"`). |

---

## `EffectData`

Optional object for the `effects` field:

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `iterations` | `Integer` | Yes | Number of spawn attempts per display tick (while a player is within 3 blocks of the Altar). |
| `chance` | `Integer` | Yes | Inverse probability (`1 / chance`) per iteration. |
| `particle` | `ParticleEffectData` | No | Optional particle spawn configuration. |
| `sound` | `SoundEffectData` | No | Optional sound playback configuration. |

### `ParticleEffectData`

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `effect` | `ParticleType` ID | Yes | Registered particle ID (e.g., `"minecraft:soul"`, `"enchanting_overhauled:enchant"`). |
| `velocity` | `Vec3` (`[x, y, z]`) | Yes | Base velocity vector. |
| `velocity_variance` | `Vec3` (`[x, y, z]`) | Yes | Random variance applied to velocity. |
| `offset` | `Vec3` (`[x, y, z]`) | Yes | Base spatial spawn offset. |
| `offset_variance` | `Vec3` (`[x, y, z]`) | Yes | Random variance applied to offset. |

### `SoundEffectData`

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `effect` | `SoundEvent` ID | Yes | Registered sound event ID (e.g., `"minecraft:particle.soul_escape"`). |
| `volume` | `Float` | Yes | Base volume (`1.0` standard). |
| `volume_variance` | `Float` | Yes | Random variance applied to volume. |
| `pitch` | `Float` | Yes | Base pitch (`1.0` standard). |
| `pitch_variance` | `Float` | Yes | Random variance applied to pitch. |

---

## Theme Assignment Tag

* **Path:** `data/<theme_namespace>/tags/enchantment/theme/<theme_id>.json`

```json
{
  "replace": false,
  "values": [
    "minecraft:fire_aspect",
    "my_mod:solar_flare"
  ]
}
```
