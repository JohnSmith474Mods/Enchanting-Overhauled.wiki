Enchanting Overhauled 3.0.0 ships a suite of general-purpose worldgen tools—originally engineered for **Scribe's Rise** and the **Enchanted Library**—that any modpack or addon can use inside standard Minecraft worldgen datapacks!

*(For exact field tables and defaults, see **[Loot & Worldgen Reference](loot-&-worldgen-reference)**.)*

---

## 1. Neighbor-Updating Jigsaw Structures (`enchanting_overhauled:updating_jigsaw`)

Standard `minecraft:jigsaw` structures place pieces independently, often leaving stairs un-cornered and walls, fences, iron bars, or glass panes visibly disconnected across piece boundaries or after block-replacing structure processors run.

Changing a structure's `"type"` from `"minecraft:jigsaw"` to `"enchanting_overhauled:updating_jigsaw"` accepts the exact same fields as vanilla jigsaw structures while executing a **3-pass post-placement neighbor-shape update** across all placed pieces so architectural trim connects seamlessly:

```json
{
  "type": "enchanting_overhauled:updating_jigsaw",
  "biomes": "#my_mod:has_structure/wizard_tower",
  "step": "surface_structures",
  "terrain_adaptation": "beard_thin",
  "spawn_overrides": {},
  "start_pool": "my_mod:wizard_tower/root",
  "size": 4,
  "start_height": {
    "absolute": 0
  },
  "project_start_to_heightmap": "WORLD_SURFACE_WG",
  "max_distance_from_center": 80,
  "use_expansion_hack": false
}
```

---

## 2. Procedural Degradation with `enchanting_overhauled:rule`

The `enchanting_overhauled:rule` structure processor upgrades vanilla rule processing with:
* **Logical-OR lists** for `input_predicate` and `location_predicate` (pass either a single `RuleTest` or an array of `RuleTest`s).
* **Automatic `copy_properties: true`** to preserve facing, half, shape, waterlogged, and wall connection states when swapping blocks (e.g., `polished_deepslate_stairs → deepslate_tile_stairs`).
* **Deterministic per-block-pos seeding** so results are reproducible.
* **Three Pluggable Output Types:** `constant`, `weighted`, and spatial **`gradient`**.

### Spatial Gradient Example (Weathering a Tower from Base to Roof)
The `gradient` output evaluates a block's position relative to the structure piece origin along a `SpatialVector` (`x`/`y`/`z` world axes or template-local `right`/`up`/`forward`), maps the normalized distance `t ∈ [0, 1]` through a **`GradientCurve`** (`linear`, `sigmoid`, `logarithmic`, `polynomial`, or `exponential`), optionally applies `noise`, and picks a block from `states`:

```json
{
  "processors": [
    {
      "processor_type": "enchanting_overhauled:rule",
      "rules": [
        {
          "input_predicate": [
            {
              "predicate_type": "minecraft:block_match",
              "block": "minecraft:stone_bricks"
            },
            {
              "predicate_type": "minecraft:block_match",
              "block": "minecraft:mossy_stone_bricks"
            }
          ],
          "probability": 0.75,
          "copy_properties": true,
          "output": {
            "type": "gradient",
            "axis": {
              "up": 1.0
            },
            "min_distance": 0.0,
            "max_distance": 15.0,
            "noise": 0.4,
            "curve": {
              "type": "sigmoid",
              "steepness": 8.0,
              "midpoint": 0.5
            },
            "states": [
              { "Name": "minecraft:stone_bricks" },
              { "Name": "minecraft:cracked_stone_bricks" },
              { "Name": "minecraft:cobblestone" },
              { "Name": "minecraft:gravel" }
            ]
          }
        }
      ]
    }
  ]
}
```

### Weighted Output Example (With Property Copying)

```json
{
  "input_predicate": {
    "predicate_type": "minecraft:block_match",
    "block": "minecraft:polished_deepslate_stairs"
  },
  "probability": 0.85,
  "copy_properties": true,
  "output": {
    "type": "weighted",
    "outputs": [
      { "data": { "Name": "minecraft:deepslate_tile_stairs" }, "weight": 2 },
      { "data": { "Name": "minecraft:cracked_deepslate_tiles" }, "weight": 1 }
    ]
  }
}
```

---

## 3. Chaining Processor Lists (`enchanting_overhauled:processor_list`)

Rather than duplicating giant processor JSONs for every degradation tier, compose reusable building blocks with `enchanting_overhauled:processor_list`, which sequentially pipes each block through a list of existing `minecraft:worldgen/processor_list` IDs:

```json
{
  "processors": [
    {
      "processor_type": "enchanting_overhauled:processor_list",
      "processors": [
        "enchanting_overhauled:roof/damaged",
        "enchanting_overhauled:wall/damaged",
        "enchanting_overhauled:frame/damaged",
        "my_mod:custom_interior_decay"
      ]
    }
  ]
}
```

---

## 4. Foliage Processors (`overgrowth` & `add_vines`)

For quick ruin dressing, combine the two lightweight vegetation processors:

```json
{
  "processors": [
    {
      "processor_type": "enchanting_overhauled:overgrowth",
      "probability": 0.15
    },
    {
      "processor_type": "enchanting_overhauled:add_vines",
      "probability": 0.25
    }
  ]
}
```

* **`overgrowth`:** Places persistent `minecraft:jungle_leaves` in air blocks directly above `oak_planks`, `bookshelf`, or `obsidian`.
* **`add_vines`:** Places `minecraft:vine` in horizontally adjacent air blocks anchored to sturdy block faces.

---

➡️ Next Page: **[Enchantment Descriptions & Tooltips](enchantment-descriptions-&-tooltips)**
