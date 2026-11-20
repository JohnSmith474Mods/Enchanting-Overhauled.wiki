Autonomous **Enchanted Tome** and **Enchanted Book** mobs dynamically choose and cast spells defined in the **`minecraft:ai_spell_field`** datapack registry. Every AI spell wraps an **[Enchantment Core Spell Field](https://github.com/JohnSmith474Mods/Enchantment-Core/wiki/spell-fields)** (`spell_field`), letting you build complex Area of Effect magic, lingering pulsing anchors, difficulty-scaled attacks, and Mirage decoy formations purely in JSON.

---

## 1. Anatomy of an AI Spell (`data/<namespace>/ai_spell_field/<id>.json`)

An AI spell combines three layers:
1. **Selection & Gating Metadata:** `weight`, `role` (`offensive`, `defensive`, `supportive`), `target` (`self`, `ally`, `hostile`), `cast_type` (`projectile`, `direct`), `difficulty_gate` (`easy`, `normal`, `hard`), `griefing` (`mobGriefing` gate), `schools`, and `theme`.
2. **Optional Temporal Anchor (`anchor`):** Turns an instant one-shot spell into a lingering or pulsing `SpellFieldAnchorEntity` (or attaches it directly to the flying book when `visual_config` is omitted on a self-cast).
3. **Enchantment Core Payload (`spell_field`):** Standard Enchantment Core spatial volume, topology, entity/block/volume/visual effects, and target filters.

### Affinity Weighting Formula
When a flying book rolls a spell, each eligible spell's selection weight is multiplied by its School and Theme affinities:

$$\text{Effective Weight} = \text{baseWeight} \times M_{\text{school}} \times M_{\text{theme}}$$

* **$M_{\text{school}}$:**
  * **`3×`** if the caster's School is directly listed in `schools`.
  * **`2×`** if the caster's School shares a `#*:cycle/*` tag with any School in `schools`.
  * **`1×`** if `schools` is omitted OR the caster's School is `Aberration`.
  * **`0`** (ineligible) otherwise.
* **$M_{\text{theme}}$:**
  * **`3×`** for an exact non-`common` Theme match.
  * **`1×`** if either the spell's `theme` or the caster's Theme is `common`.
  * **`0`** (ineligible) if both have different non-`common` Themes.

---

## 2. Example: Projectile Offensive Spell with Difficulty Scaling

This example uses Enchanting Overhauled's `enchanting_overhauled:difficulty` level-based value (maps Peaceful/Easy → `1`, Normal → `2`, Hard → `3`) and `enchanting_overhauled:caster_hostile` loot condition so allies and pacified players wearing enchanted armor are spared:

### `data/my_mod/ai_spell_field/solar_burst.json`

```json
{
  "weight": 10,
  "role": "offensive",
  "target": "hostile",
  "cast_type": "projectile",
  "difficulty_gate": "normal",
  "griefing": false,
  "schools": "enchanting_overhauled:obliteration",
  "theme": "enchanting_overhauled:infernal",
  "anchor": {
    "duration": 40,
    "tick_rate": 10,
    "activation_delay": 4
  },
  "spell_field": {
    "volume": {
      "type": "enchantment_core:sphere",
      "radius": {
        "type": "enchanting_overhauled:difficulty",
        "value": {
          "type": "minecraft:linear",
          "base": 2.0,
          "per_level_above_first": 1.0
        }
      }
    },
    "entity_effects": [
      {
        "type": "minecraft:ignite",
        "duration": {
          "type": "enchanting_overhauled:difficulty",
          "value": {
            "type": "minecraft:linear",
            "base": 2.0,
            "per_level_above_first": 2.0
          }
        }
      }
    ]
  }
}
```

---

## 3. Example: Summoning Mirage Decoys (`enchanting_overhauled:summon_mirage`)

`enchanting_overhauled:summon_mirage` implements both `SpellFieldEntityEffect` and `SpellFieldVolumeEffect`, so it can be invoked inside either `entity_effects` or `volume_effects`—and works in regular player enchantments as well as AI spells!

```json
{
  "weight": 10,
  "role": "defensive",
  "target": "self",
  "cast_type": "direct",
  "difficulty_gate": "easy",
  "griefing": false,
  "schools": "enchanting_overhauled:deception",
  "spell_field": {
    "volume": {
      "type": "enchantment_core:sphere",
      "radius": 1.0
    },
    "volume_effects": [
      {
        "type": "enchanting_overhauled:summon_mirage",
        "count": 3.0,
        "duration": 600.0,
        "radius": 0.0,
        "redirect_aggro": true
      }
    ]
  }
}
```

Setting `radius` to `0.0` (or omitting it) automatically scales the orbital ring to `max(1.65, caster.bbWidth × 2.2)`.

---

## 4. Collateral-Safe Targeting & `caster_hostile`

Built-in AI spells filter targets using entity tags (`#enchanting_overhauled:enchanted_tome_allies`, `#enchanting_overhauled:enchanted_tome_neutral`, `#enchanting_overhauled:enchanted_tome_avoid_collateral`) combined with the **`enchanting_overhauled:caster_hostile`** loot condition:

```json
{
  "condition": "enchanting_overhauled:caster_hostile"
}
```

`caster_hostile` dynamically inspects the active caster context (supporting projectiles, Mirage chains, and persistent `SpellFieldAnchorEntity` anchors) and returns `true` only if the casting book is currently hostile toward the evaluated target—ensuring that pacified players wearing enchanted armor and bystanders aren't accidentally harmed by lingering AoE spells.

*(If you author a third-party spell without collateral predicates, server admins can enable `global.entity.enable_spell_area_clearance_checks` to enforce a 4.5-block collateral check before books cast.)*

*(For complete field schemas, see **[AI Spells & Extensions Reference](ai-spells-&-extensions-reference)**.)*

---

➡️ Next Page: **[Worldgen & Structure Processors](worldgen-&-structure-processors)**
