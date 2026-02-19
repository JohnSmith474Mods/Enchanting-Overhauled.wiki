# How to Assign a Theme

After defining your theme, you must tell the game which enchantments belong to it.

## 2.0
In mod versions 2.0 this can be done with an assignment file. You can create any number of assignment files, and they will all be loaded and merged.

File: `data/my_mod/enchantment_theme_assignments/holy_enchantments.json`
```json
{
  "minecraft:smite": "my_mod:holy",
  "minecraft:mending": "my_mod:holy",
  "minecraft:fire_aspect": "enchanting_overhauled:nether"
}
```
## 2.1+
From mod version 2.1 and onward, assigning themes is done via minecrafts tag system. Each theme you defined requires its own tag file. The name of the file must be the themes name.

File: `data/my_mod/tags/enchantment/theme/holy.json`
```json
{
  "replace": false,
  "values": [
    "minecraft:smite",
    "minecraft:mending"
  ]
}
```

The `replace` flag can be used to override existing theme assignments.