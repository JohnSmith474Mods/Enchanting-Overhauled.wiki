## Loot Injection Registry (`minecraft:loot_injection`)

* **Registry Key:** `minecraft:loot_injection`
* **Datapack Path:** `data/<namespace>/loot_injection/<id>.json`

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `targets` | `List<ResourceKey<LootTable>>` | Yes | Destination loot table IDs to modify. |
| `injections` | `List<ResourceKey<LootTable>>` | Yes | Loot table IDs appended to each target as individual 1-roll nested `LootPool`s. |

---

## Custom Loot Functions

Registered in `BuiltInRegistries.LOOT_FUNCTION_TYPE`:
* `enchanting_overhauled:enchant_randomly`
* `enchanting_overhauled:enchant_fleeting_source`
* `enchanting_overhauled:enchant_source`
* `enchanting_overhauled:enchant_persistent_source`

All four extend `LootItemConditionalFunction` and share identical fields:

| Field | Type | Required | Default | Description |
| :--- | :--- | :---: | :---: | :--- |
| `function` | `String` | Yes | — | One of the four registered function IDs above. |
| `conditions` | `List<LootItemCondition>` | No | `[]` | Standard Minecraft loot conditions. |
| `options` | `HolderSet<Enchantment>` | No | `#minecraft:on_random_loot` | Explicit enchantment ID, array of IDs, or `#enchantment_tag` candidate pool. |
| `treasure` | `Boolean` | No | `false` | When `options` is omitted, controls whether `#minecraft:treasure` enchantments are permitted. |

---

## Custom Structure Type (`enchanting_overhauled:updating_jigsaw`)

Registered in `BuiltInRegistries.STRUCTURE_TYPE`. Runs identical placement to `minecraft:jigsaw` followed by 3 neighbor-shape update passes across piece boundaries.

| Field | Type | Required | Default | Description |
| :--- | :--- | :---: | :---: | :--- |
| `type` | `String` | Yes | — | `"enchanting_overhauled:updating_jigsaw"` |
| `biomes` | `HolderSet<Biome>` | Yes | — | Standard structure biome predicate. |
| `spawn_overrides` | `Map<MobCategory, StructureSpawnOverride>` | Yes | — | Standard structure spawn overrides. |
| `step` | `GenerationStep.Decoration` | Yes | — | Worldgen decoration step (e.g., `"surface_structures"`). |
| `terrain_adaptation` | `TerrainAdjustment` | No | `"none"` | Terrain blending mode (`"none"`, `"bury"`, `"beard_thin"`, `"beard_box"`, `"encapsulate"`). |
| `start_pool` | `Holder<StructureTemplatePool>` | Yes | — | Root template pool ID. |
| `start_jigsaw_name` | `ResourceLocation` | No | *(none)* | Optional named starting jigsaw block. |
| `size` | `Integer` (`0–20`) | Yes | — | Maximum jigsaw expansion depth. |
| `start_height` | `HeightProvider` | Yes | — | Vertical placement height provider. |
| `use_expansion_hack` | `Boolean` | Yes | — | Vanilla village-style expansion flag. |
| `project_start_to_heightmap` | `Heightmap.Types` | No | *(none)* | Optional heightmap projection (e.g., `"WORLD_SURFACE_WG"`). |
| `max_distance_from_center` | `Integer` (`1–128`) | Yes | — | Horizontal bounding limit (`+ 12 <= 128` when `terrain_adaptation != "none"`). |
| `pool_aliases` | `List<PoolAliasBinding>` | No | `[]` | Optional jigsaw pool alias bindings. |
| `dimension_padding` | `DimensionPadding` | No | `0` | Vertical padding from world height limits. |
| `liquid_settings` | `LiquidSettings` | No | `"apply_waterlogging"` | Waterlogging behavior (`"apply_waterlogging"` or `"ignore_waterlogging"`). |

---

## Custom Structure Processors

Registered in `BuiltInRegistries.STRUCTURE_PROCESSOR`:

### 1. `enchanting_overhauled:overgrowth`

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `processor_type` | `String` | Yes | `"enchanting_overhauled:overgrowth"` |
| `probability` | `Float` | Yes | Chance to place persistent `minecraft:jungle_leaves` in air directly above `oak_planks`, `bookshelf`, or `obsidian`. |

### 2. `enchanting_overhauled:add_vines`

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `processor_type` | `String` | Yes | `"enchanting_overhauled:add_vines"` |
| `probability` | `Float` | Yes | Chance to place `minecraft:vine` in horizontally adjacent air blocks anchored to sturdy faces. |

### 3. `enchanting_overhauled:processor_list`

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `processor_type` | `String` | Yes | `"enchanting_overhauled:processor_list"` |
| `processors` | `List<Holder<StructureProcessorList>>` | Yes | Ordered list of `minecraft:worldgen/processor_list` IDs executed sequentially. |

### 4. `enchanting_overhauled:rule`

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `processor_type` | `String` | Yes | `"enchanting_overhauled:rule"` |
| `rules` | `List<OverhauledRule>` | Yes | Ordered rule entries evaluated with deterministic per-`BlockPos` seeding. |

#### `OverhauledRule`

| Field | Type | Required | Default | Description |
| :--- | :--- | :---: | :---: | :--- |
| `input_predicate` | `RuleTest` or `List<RuleTest>` | No | `[AlwaysTrue]` | Matches template block (lists evaluate as logical OR). |
| `location_predicate` | `RuleTest` or `List<RuleTest>` | No | `[AlwaysTrue]` | Matches existing world block (lists evaluate as logical OR). |
| `position_predicate` | `PosRuleTest` | No | `PosAlwaysTrue` | Position predicate. |
| `probability` | `Float` (`0.0–1.0`) | No | `1.0` | Chance to apply the rule when all predicates pass. |
| `copy_properties` | `Boolean` | No | `false` | Copies all shared `BlockState` properties from the matched state onto the output state. |
| `output` | `RuleOutput` | Yes | — | Dispatched block output provider (see below). |

#### `RuleOutput` (Dispatched on `"type"`)

* **`"type": "constant"`**
  * `state` (`BlockState`, **required**): Always resolves to this block state.
* **`"type": "weighted"`**
  * `outputs` (`SimpleWeightedRandomList<BlockState>`, **required**): Array of `{ "data": BlockState, "weight": int }`.
* **`"type": "gradient"`**
  * `states` (`List<BlockState>`, **required**): Ordered palette indexed across `[0, 1]`.
  * `axis` (`SpatialVector`, optional, default `{"x": 0, "y": 1, "z": 0}`): Direction vector combining world axes (`x`, `y`, `z`) and template-local axes (`right`, `up`, `forward`)—all optional `float`s defaulting to `0.0`.
  * `min_distance` (`Float`, optional, default `0.0`): Start of gradient range.
  * `max_distance` (`Float`, optional, default `15.0`): End of gradient range.
  * `reverse` (`Boolean`, optional, default `false`): Flips `t` to `1 - t`.
  * `noise` (`Float`, optional, default `0.0`): Random jitter added to the normalized curve value.
  * `curve` (`GradientCurve`, optional, default `{"type": "linear"}`): Shaping curve (see below).

#### `GradientCurve` (Dispatched on `"type"`)

| Type | Optional Fields & Defaults | Formula `f(t)` for `t ∈ [0, 1]` |
| :--- | :--- | :--- |
| `"linear"` | *(none)* | `clamp(t, 0, 1)` |
| `"sigmoid"` | `steepness` (`10.0`), `midpoint` (`0.5`) | `1 / (1 + e^(-steepness × (t - midpoint)))` |
| `"logarithmic"` | `base_multiplier` (`9.0`) | `ln(1 + m × t) / ln(1 + m)` |
| `"polynomial"` | `exponent` (`2.0`) | `t^exponent` |
| `"exponential"` | `base` (`e ≈ 2.7182817`) | `(base^t - 1) / (base - 1)` *(returns `t` if `base == 1`)* |
