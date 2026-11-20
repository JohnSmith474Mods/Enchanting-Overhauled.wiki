Enchanting Overhauled 3.0.0 is built around **five custom synced dynamic datapack registries**, standard Minecraft tags, and a collection of reusable multi-loader worldgen, loot, and **Enchantment Core** extensions.

Every dynamic registry uses the `minecraft` registry namespace (`ResourceLocation.withDefaultNamespace(...)`), meaning datapacks place files directly under `data/<your_namespace>/<registry_name>/` and changes are automatically reloaded and synchronized to clients on world boot and `/reload` across **Fabric**, **Forge**, and **NeoForge**.

---

## The 5 Dynamic Datapack Registries

| Registry ID | Datapack Folder Path | Purpose |
| :--- | :--- | :--- |
| `minecraft:enchantment_theme` | `data/<namespace>/enchantment_theme/<id>.json` | Defines Altar power-providing blocks, conditional power bonuses, display colors, and ambient particle/sound effects. Enchantments are assigned via `#<namespace>:theme/<id>` tags. |
| `minecraft:magic_school` | `data/<namespace>/magic_school/<id>.json` | Defines arcane disciplines that govern dynamic item/entity naming (`<Theme> <Item> of <School>`) and AI spell affinities. Enchantments are assigned via `#<namespace>:school/<id>` tags; sibling relationships use `#<namespace>:cycle/<cycle_id>` tags. |
| `minecraft:enchant_recipe` | `data/<namespace>/enchant_recipe/<id>.json` | Defines forward item transmutations on enchanting (`stored`, `applied`, or `void` attachment) and automatic reverse transmutations in Grindstones and upon catalyst depletion. |
| `minecraft:ai_spell_field` | `data/<namespace>/ai_spell_field/<id>.json` | Defines spells cast by autonomous **Enchanted Book** and **Enchanted Tome** entities using Enchantment Core's `SpellFieldComponent`, gated by difficulty, `mobGriefing`, and Theme/School affinities. |
| `minecraft:loot_injection` | `data/<namespace>/loot_injection/<id>.json` | Cross-platform loot table injection: appends arbitrary nested loot tables as new pools into any list of target loot tables without loader-specific Global Loot Modifiers or Fabric events. |

---

## Reusable Extensions & Utilities

Beyond its five custom registries, Enchanting Overhauled registers general-purpose codecs that any datapack or mod can use:

* **Loot Functions (`enchanting_overhauled:*`):** `enchant_randomly`, `enchant_fleeting_source`, `enchant_source`, `enchant_persistent_source`.
* **Loot Condition:** `enchanting_overhauled:caster_hostile`.
* **Structure Type:** `enchanting_overhauled:updating_jigsaw` (fixes disconnected stairs, walls, fences, and panes across jigsaw boundaries).
* **Structure Processors:** `enchanting_overhauled:rule` (`constant`, `weighted`, and spatial `gradient` outputs with 5 curve types), `enchanting_overhauled:processor_list`, `enchanting_overhauled:overgrowth`, and `enchanting_overhauled:add_vines`.
* **Enchantment Core Extensions:**
  * `LevelBasedValue`: `enchanting_overhauled:difficulty`
  * `SpellFieldEffect`: `enchanting_overhauled:summon_mirage`
* **Enchantment Effect Components:** `enchanting_overhauled:binding_chance`, `enchanting_overhauled:vanishing_chance`, `enchanting_overhauled:silk_touch`.
* **Dynamic Tooltips:** `OverhauledTooltipFormatter` (registered via Enchantment Core's `TooltipFormatterRegistry`) reading `.description.precise` and `.description.vague` language keys.

---

## Integration Checklist for Third-Party Mods & Modpacks

If you are adding custom enchantments to a modpack or addon mod alongside Enchanting Overhauled, follow this 4-step checklist for seamless integration:

1. **Assign an Enchantment Theme:** Append your enchantments to an existing `#enchanting_overhauled:theme/<id>` tag (or define your own Theme). Unassigned enchantments automatically fall back to `Common`.
2. **Assign a Magic School:** Append every custom enchantment to exactly **one** `#enchanting_overhauled:school/<id>` tag so it doesn't fall back to `Aberration` (and avoids `AdminSchoolValidator` warnings for server operators).
3. **Add Descriptions:** Provide `enchantment.<ns>.<path>.description.precise` (with Enchantment Core `DESCRIPTION_ARGS` pointers) and/or `.description.vague` keys in `assets/<ns>/lang/en_us.json`.
4. **Configure Loot / Recipes (Optional):** Use `loot_injection` to place your custom books/pages/tomes in chests, or `enchant_recipe` to make custom items enchantable into transmuted outputs.

---

➡️ Next Page: **[Themes & Magic Schools](themes-&-magic-schools)**
