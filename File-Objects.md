**Bold** keys are REQUIRED, everything else is optional!

- **[Item stacks](#item-stacks)**
  - [Examples](#examples)
- **[Recipes](#recipes)**
  - [Examples](#examples-1)

# Item stacks

- **`material`:** The material of the item stack *https://helpch.at/docs/MC_VERSION/org/bukkit/Material.html*
- `count`: The number of items the item stack should have
- `damage`: If the stack has durability, how much damage should the stack have (max durability - damage = new durability)
- `enchantments`: All of the different (potentially unsafe) enchantments the stack should have (key is the enchantment, value is the level) *https://helpch.at/docs/MC_VERSION/org/bukkit/enchantments/Enchantment.html*
- `name`: The display name of the stack, color codes are supported (using `&`)
- `lore`: The lines of the lore of the stack, color codes are supported (using `&`)
- `unbreakable`: Whether the stack should be marked as unbreakable or not
- `flags`: The list of item flags the stack should have *https://helpch.at/docs/MC_VERSION/org/bukkit/inventory/ItemFlag.html*
- `attribute-modifiers` (1.13.2+): The list of attribute modifiers the stack should have (key is the attribute, value is the amount) *https://helpch.at/docs/MC_VERSION/org/bukkit/attribute/Attribute.html*
- `custom-model-data` (1.14+): The custom model data the stack should have

## Examples

```yml
item: # This is just the parent node, it doesn't *have* to be 'item'
  material: DIAMOND_PICKAXE # https://helpch.at/docs/MC_VERSION/org/bukkit/Material.html
  count: 1
  damage: 561 # Since Diamond Pickaxes have 1,561 durability, the new durability will be 1,000
  name: "&c&lGOD PICKAXE"
  lore:
    - "&7The most epic pickaxe in the game!"
    - "&7&oMake sure not to drop it..."
  unbreakable: true
  enchantments: # https://helpch.at/docs/MC_VERSION/org/bukkit/enchantments/Enchantment.html
    DIG_SPEED: 5 # Efficiency 5
    LOOT_BONUS_MOBS: 2 # Looting 2
  flags: # https://helpch.at/docs/MC_VERSION/org/bukkit/inventory/ItemFlag.html
    - HIDE_UNBREAKABLE
    - HIDE_ENCHANTS
  attribute-modifiers: # 1.13.2+, https://helpch.at/docs/MC_VERSION/org/bukkit/attribute/Attribute.html
    GENERIC_ATTACK_DAMAGE: 50
    GENERIX_MAX_HEALTH: 30
  custom-model-data: 4508 # 1.14+
```
```yml
item: # This is just the parent node, it doesn't *have* to be 'item'
  material: APPLE # https://helpch.at/docs/MC_VERSION/org/bukkit/Material.html
  count: 32
```

# Recipes

## Examples
