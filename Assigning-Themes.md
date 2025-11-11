# How to Assign a Theme

After defining your theme, you must tell the game which enchantments should use it. You do this with an assignment file. You can create any number of assignment files, and they will all be loaded and merged.

File: `data/my_mod/enchantment_theme_assignments/holy_enchantments.json`
```json
{
  "minecraft:smite": "my_mod:holy",
  "minecraft:mending": "my_mod:holy",
  "minecraft:fire_aspect": "enchanting_overhauled:nether"
}
```