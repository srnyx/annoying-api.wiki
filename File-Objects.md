# Item stacks

- `material`: The material of the item stack *https://helpch.at/docs/MC_VERSION/org/bukkit/Material.html*
- `count`: The number of items the item stack should have
- `damage`: If the stack has durability, how much damage should the stack have (max durability - damage = new durability)
- `enchantments`: All of the different (potentially unsafe) enchantments the stack should have (key is the enchantment, value is the level) *https://helpch.at/docs/MC_VERSION/org/bukkit/enchantments/Enchantment.html*
- `name`: The display name of the stack, color codes are supported (using `&`)
- `lore`: The lines of the lore of the stack, color codes are supported (using `&`)
- `unbreakable`: Whether the stack should be marked as unbreakable or not
- `flags`: The list of item flags the stack should have *https://helpch.at/docs/MC_VERSION/org/bukkit/inventory/ItemFlag.html*

# Recipes