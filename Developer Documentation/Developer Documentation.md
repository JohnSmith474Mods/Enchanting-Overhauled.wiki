Welcome to the **Developer Documentation** for Enchanting Overhauled 3.0.0! This chapter is designed for mod developers, addon authors, and modpack creators integrating with Enchanting Overhauled's data-driven registries, dynamic tooltips, AI spellcasting engine, cross-platform loot injection, and procedural worldgen tools.

All registries and extensions are governed by Minecraft's **DataFixerUpper (DFU)** codecs and work identically across **Fabric**, **Forge**, and **NeoForge** via standard datapacks—no Java code required unless you are writing deep programmatic integrations.

---

## Gradle Quickstart (Addon Developers)

To depend on Enchanting Overhauled and its transitive libraries in `build.gradle`, add the Modrinth Maven repository and substitute `[MOD_VERSION]`, `[GAME_VERSION]` (`1.21` / `1.21.1`), and `[PLATFORM]` (`fabric`, `forge`, or `neoforge`):

```groovy
repositories {
    maven {
        name = "Modrinth"
        url = "https://api.modrinth.com/maven"
    }
}

dependencies {
    modImplementation "maven.modrinth:enchanting-overhauled:[MOD_VERSION]+[GAME_VERSION]-[PLATFORM]"

    // Required transitive library dependencies
    modImplementation "maven.modrinth:enchantment-core:[EC_VERSION]+[GAME_VERSION]-[PLATFORM]"
    modImplementation "maven.modrinth:config-overhauled:[CO_VERSION]+[GAME_VERSION]-[PLATFORM]"
}
```

---

## Chapter Contents

### [Core Concepts](core-concepts)
An architectural overview of all **5 dynamic datapack registries**, how registry paths and tags work identically across Fabric/Forge/NeoForge, and how Enchanting Overhauled builds on **Enchantment Core** and **Config Overhauled**.

### [Themes & Magic Schools](themes-&-magic-schools)
Step-by-step guides to creating custom **Enchantment Themes** with block-state and inventory power bonuses, assigning modded enchantments to Themes, defining custom **Magic Schools** and **Magic Cycles**, using explicit NBT attribution, and satisfying `AdminSchoolValidator`.

### [Enchant Recipes & Loot Injection](enchant-recipes-&-loot-injection)
Learn how to define custom **Enchant Recipes** (`stored`, `applied`, `void`, and reverse Grindstone transmutations), inject custom loot tables cross-platform via `loot_injection`, and populate chests using the 4 custom enchanting loot functions.

### [AI Spells & Spell Fields](ai-spells-&-spell-fields)
Craft custom spells for living **Enchanted Tome** and **Enchanted Book** mobs using **Enchantment Core's** Spell Field API—complete with School/Cycle/Theme affinity weighting, persistent anchors, difficulty scaling, Mirage illusions, and collateral-safe targeting.

### [Worldgen & Structure Processors](worldgen-&-structure-processors)
Use Enchanting Overhauled's reusable worldgen utilities in your own structures: `updating_jigsaw` for seamless boundary block updates, `rule` processors with spatial `gradient` curves (`linear`, `sigmoid`, `logarithmic`, `polynomial`, `exponential`), `processor_list` chaining, `overgrowth`, and `add_vines`.

### [Enchantment Descriptions & Tooltips](enchantment-descriptions-&-tooltips)
Author dynamic `precise` and `vague` enchantment descriptions using Enchantment Core pointers alongside Enchanting Overhauled's `<theme:...>` and `<level:...>` style tags.
