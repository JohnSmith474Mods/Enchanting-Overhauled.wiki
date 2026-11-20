## AI Spell Fields (`minecraft:ai_spell_field`)

* **Registry Key:** `minecraft:ai_spell_field`
* **Datapack Path:** `data/<namespace>/ai_spell_field/<id>.json`

### `AiSpellField` Schema

| Field | Type | Required | Default | Description |
| :--- | :--- | :---: | :---: | :--- |
| `weight` | `Integer` | No | `10` | Base selection weight (must be `> 0` to be selectable). |
| `role` | `SpellRole` | Yes | — | `"offensive"`, `"defensive"`, or `"supportive"`. Determines cooldowns and caster role buffs/debuffs. |
| `target` | `SpellTarget` | No | Role-derived | `"self"`, `"ally"`, or `"hostile"`. Defaults: `offensive → "hostile"`, `defensive → "self"`, `supportive → "ally"`. |
| `cast_type` | `CastType` | No | Target/role-derived | `"projectile"` (via Magic Missile) or `"direct"`. Defaults to `"direct"` if `target == "self"`, else `offensive → "projectile"`, `defensive/supportive → "direct"`. |
| `difficulty_gate` | `DifficultyGate` | No | `"easy"` | Minimum world difficulty required: `"easy"`, `"normal"`, or `"hard"`. |
| `griefing` | `Boolean` | No | `false` | If `true`, spell is disabled when the `mobGriefing` game rule is `false`. |
| `schools` | `HolderSet<MagicSchool>` | No | *(unrestricted)* | Single School ID, array of IDs, or `#magic_school_tag`. Omitting grants `1×` unrestricted affinity to all casters. |
| `theme` | `ResourceKey<EnchantmentTheme>` | No | `"enchanting_overhauled:common"` | Associated Theme ID for affinity matching. |
| `anchor` | `AnchorPayload` | No | *(one-shot)* | When present, attaches to the caster (if `visual_config` omitted on flying books) or spawns a persistent `SpellFieldAnchorEntity`. |
| `spell_field` | `SpellFieldComponent` | Yes | — | Standard **[Enchantment Core Spell Field](https://github.com/JohnSmith474Mods/Enchantment-Core/wiki/spell-field)** payload. |

### `AnchorPayload` Schema

| Field | Type | Required | Default | Description |
| :--- | :--- | :---: | :---: | :--- |
| `duration` | `Integer` (ticks) | No | `100` | Total lifetime of the anchor. |
| `tick_rate` | `Integer` (ticks) | No | `1` | Ticks between each Spell Field pulse. |
| `activation_delay` | `Integer` (ticks) | No | `0` | Delay before the first pulse executes. |
| `active_phase` | `Integer` (ticks) | No | `0` | Length of active window in oscillating cycles (`0` = continuous). |
| `rest_phase` | `Integer` (ticks) | No | `0` | Length of dormant pause between active windows (`0` = continuous). |
| `visual_config` | `AnchorVisualConfig` | No | *(none)* | Optional Enchantment Core anchor visual rendering configuration. |

---

## Custom `LevelBasedValue`

### `enchanting_overhauled:difficulty` (`DifficultyBasedValue`)
Registered in `BuiltInRegistries.ENCHANTMENT_LEVEL_BASED_VALUE_TYPE`. Ignores the nominal enchantment level and evaluates `value` using the active world difficulty (`PEACEFUL → 1`, `EASY → 1`, `NORMAL → 2`, `HARD → 3`).

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `type` | `String` | Yes | `"enchanting_overhauled:difficulty"` |
| `value` | `LevelBasedValue` | Yes | Inner level-based curve evaluated at the mapped difficulty integer (`1–3`). |

---

## Custom `SpellFieldEffect`

### `enchanting_overhauled:summon_mirage` (`SummonMirageEffect`)
Registered in `EnchantmentCoreRegistries.SPELL_FIELD_EFFECT_KEY`. Implements both `SpellFieldEntityEffect` and `SpellFieldVolumeEffect` (valid inside either `entity_effects` or `volume_effects`).

| Field | Type | Required | Default | Description |
| :--- | :--- | :---: | :---: | :--- |
| `type` | `String` | Yes | — | `"enchanting_overhauled:summon_mirage"` |
| `count` | `LevelBasedValue` | No | `3.0` | Number of orbital Mirage decoys to spawn. |
| `duration` | `LevelBasedValue` | No | `240.0` | Lifetime in ticks (clamped to `>= 20` at runtime). |
| `radius` | `LevelBasedValue` | No | `0.0` | Orbit radius in blocks (`<= 0` auto-scales to `max(1.65, caster.bbWidth × 2.2)`). |
| `redirect_aggro` | `Boolean` | No | `true` | Redirects hostile mobs within 16 blocks targeting the caster onto random Mirages. |
| `entity_filter` | `ContextAwarePredicate` | No | *(none)* | Optional target filter when invoked as a volume effect. |

---

## Custom Enchantment Effect Components

Registered in `BuiltInRegistries.ENCHANTMENT_EFFECT_COMPONENT_TYPE`:

| Component ID | Field | Type | Required | Behavior |
| :--- | :--- | :--- | :---: | :--- |
| `enchanting_overhauled:binding_chance` | `chance` | `LevelBasedValue` | Yes | Probability (`0.0–1.0`) that bound armor (slots `36–39`) is preserved on death and re-equipped on respawn. |
| `enchanting_overhauled:vanishing_chance` | `chance` | `LevelBasedValue` | Yes | Probability (`0.0–1.0`) that an item carrying `minecraft:prevent_equipment_drop` actually vanishes on death. |
| `enchanting_overhauled:silk_touch` | `chance` | `LevelBasedValue` | Yes | Probability (`0.0–1.0`) that a `minecraft:match_tool` Silk Touch loot predicate succeeds. |

---

## Custom Loot Condition, Criterion, Particle & Damage Types

### Loot Condition: `enchanting_overhauled:caster_hostile`
No parameters (`{ "condition": "enchanting_overhauled:caster_hostile" }`). Evaluates to `true` if the resolved spell caster (direct entity, projectile owner, Mirage owner, or persistent `SpellFieldAnchorEntity` tagged `enchanting_overhauled:angry_at_<uuid>`) is currently hostile toward `THIS_ENTITY`.

### Advancement Criterion: `enchanting_overhauled:activate_altar`
Triggers when a player activates a Deactivated or Disturbed Enchanting Altar with an Enchanted Tome.

| Field | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `player` | `ContextAwarePredicate` | No | Optional standard player predicate. |

### Particle Type: `enchanting_overhauled:enchant`
Tintable Standard Galactic Alphabet rune particle (`alwaysShow = true`) referencing `minecraft:sga_a` through `minecraft:sga_z`.

### Damage Types
* `enchanting_overhauled:arcane_retribution` (`message_id: "arcane_retribution"`, exhaustion `0.1`, scaling `"when_caused_by_living_non_player"`)
* `enchanting_overhauled:magic_missile` (`message_id: "enchanting_overhauled.magic_missile"`, exhaustion `0.1`, scaling `"when_caused_by_living_non_player"`, effects `"hurt"`)
