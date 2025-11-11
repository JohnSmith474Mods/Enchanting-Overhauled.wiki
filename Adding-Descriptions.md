# How to Add/Override Descriptions

You can add new descriptions for your own enchantments or override existing ones by adding keys to any standard resource pack language file (`like assets/<namespace>/lang/en_us.json`).

The mod constructs the description key by appending `.desc` to the enchantment's translation key.
* **Enchantment Key**: `enchantment.<namespace>.<path>`
* **Description Key**: `enchantment.<namespace>.<path>.desc`

**Example**: `assets/my_mod/lang/en_us.json`
```json
{
  "enchantment.my_mod.holy_smite": "Holy Smite",
  "enchantment.my_mod.holy_smite.desc": "Increases damage against undead mobs, with a chance to heal the user.",

  "enchantment.minecraft.bane_of_arthropods.desc": "This description is now overridden to be whatever you want."
}
```
