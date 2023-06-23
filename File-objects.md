# Table of contents

- **[Sound](#sound-)**
  - [Examples](#examples)
- **[Attribute modifier](#attribute-modifier-)**
  - [Example](#examples-1)
- **[Item stacks](#item-stacks-)**
  - [Examples](#examples-2)
- **[Recipes](#recipes-)**
  - [Example](#example)

**Bold** keys are REQUIRED, everything else is optional!

# Sound [↑](#table-of-contents)

- **`sound`:** The ID/name of the sound that will be played *https://helpch.at/docs/MC_VERSION/org/bukkit/Sound.html*
- `volume`: The volume at which the sound will be played (defaults to `1`)
- `pitch`: The pitch at which the sound will be played (defaults to `1`)
- `category` (1.11+): The category that the sound will be played through *https://helpch.at/docs/MC_VERSION/org/bukkit/SoundCategory.html*

## Examples

```yml
sound: # SOUND (this is just the parent node, it won't always be 'sound')
  sound: ENTITY_GENERIC_EXPLODE # https://helpch.at/docs/MC_VERSION/org/bukkit/Sound.html
  volume: 0.5
  pitch: 1.5
  category: BLOCKS # https://helpch.at/docs/MC_VERSION/org/bukkit/SoundCategory.html
```
```yml
sound: # SOUND (this is just the parent node, it won't always be 'sound')
  sound: ENTITY_EXPERIENCE_ORB_PICKUP # https://helpch.at/docs/MC_VERSION/org/bukkit/Sound.html
```

# Attribute modifier [↑](#table-of-contents)

This is only available for 1.9 and higher!

- **`name`:** The unique string identifier for the modifier
- **`operation`:** The type of operation the modifier should use *https://helpch.at/docs/MC_VERSION/org/bukkit/attribute/AttributeModifier.Operation.html*
- `amount`: The amount that will be applied using the given operation (defaults to `0`, so technically required)
- `slot` (1.13.2+): If supplied, the item must be on this equipment slot for the modifier to take effect *https://helpch.at/docs/MC_VERSION/org/bukkit/inventory/EquipmentSlot.html*

*The attribute the modifier will affect is not included here, as it is usually the name of the key like in [Item stacks](#item-stacks-)*

## Examples

```yml
attribute-modifier: # ATTRIBUTE MODIFIER (this is just the parent node, it won't always be 'attribute-modifier')
  name: health_boost
  operation: ADD_NUMBER # https://helpch.at/docs/MC_VERSION/org/bukkit/attribute/AttributeModifier.Operation.html
  amount: 5
  slot: HEAD # 1.13.2+, https://helpch.at/docs/MC_VERSION/org/bukkit/inventory/EquipmentSlot.html
```
```yml
attribute-modifier: # ATTRIBUTE MODIFIER (this is just the parent node, it won't always be 'attribute-modifier')
  name: health_boost
  operation: MULTIPLY_SCALAR_1 # https://helpch.at/docs/MC_VERSION/org/bukkit/attribute/AttributeModifier.Operation.html
```

# Item stacks [↑](#table-of-contents)

- **`material`:** The material of the item stack *https://helpch.at/docs/MC_VERSION/org/bukkit/Material.html*
- `count`: The number of items the item stack should have
- `damage`: If the stack has durability, how much damage should the stack have (max durability - damage = new durability)
- `name`: The display name of the stack, color codes are supported (using `&`)
- `lore`: The lines of the lore of the stack, color codes are supported (using `&`)
- `enchantments`: All of the different (potentially unsafe) enchantments the stack should have (key is the enchantment, value is the level) *https://helpch.at/docs/MC_VERSION/org/bukkit/enchantments/Enchantment.html*
- `flags`: The list of item flags the stack should have *https://helpch.at/docs/MC_VERSION/org/bukkit/inventory/ItemFlag.html*
- `data`: All of the data that should be added to the item (for internal use), all keys/values are treated as strings (do not put lists, maps, etc...)
- `unbreakable` (1.11+): Whether the stack should be marked as unbreakable or not
- `attribute-modifiers` (1.13.2+): The list of attribute modifiers the stack should have (key is the attribute, value is the [modifier data](#attribute-modifiers-)) *https://helpch.at/docs/MC_VERSION/org/bukkit/attribute/Attribute.html*
- `custom-model-data` (1.14+): The custom model data the stack should have

## Examples

```yml
item: # ITEM STACK (this is just the parent node, it won't always be 'item')
  material: DIAMOND_PICKAXE # https://helpch.at/docs/MC_VERSION/org/bukkit/Material.html
  count: 1
  damage: 561 # Since Diamond Pickaxes have 1,561 durability, the new durability will be 1,000
  name: "&c&lGOD PICKAXE"
  lore:
    - "&7The most epic pickaxe in the game!"
    - "&7&oMake sure not to drop it..."
  enchantments: # https://helpch.at/docs/MC_VERSION/org/bukkit/enchantments/Enchantment.html
    DIG_SPEED: 5 # Efficiency 5
    LOOT_BONUS_MOBS: 2 # Looting 2
  flags: # https://helpch.at/docs/MC_VERSION/org/bukkit/inventory/ItemFlag.html
    - HIDE_UNBREAKABLE
    - HIDE_ENCHANTS
  data:
    owner: srnyx
    instakill: true
    points: 5
  unbreakable: true # 1.11+
  attribute-modifiers: # 1.13.2+, https://helpch.at/docs/MC_VERSION/org/bukkit/attribute/Attribute.html
    GENERIC_ATTACK_DAMAGE:
      name: attack_boost
      operation: ADD_NUMBER
      amount: 20
    GENERIC_MAX_HEALTH:
      name: health_boost
      operation: ADD_SCALAR
      amount: 5
  custom-model-data: 4508 # 1.14+
```
```yml
item: # ITEM STACK (this is just the parent node, it won't always be 'item')
  material: APPLE # https://helpch.at/docs/MC_VERSION/org/bukkit/Material.html
  count: 32
```

# Recipes [↑](#table-of-contents)

- **`ingredients`:** The character aliases and their corresponding materials (key is the character, value is the material) *https://helpch.at/docs/MC_VERSION/org/bukkit/Material.html*
- **`shape`:** The shape the recipe should take, or, if shapeless, it will be used to get the amount of each ingredient. This should use the characters listed in `ingredients` and only be 3 rows
- **`result`:** The end result of the recipe (see **[Item stacks](#item-stacks)** above for more info)
- `shapeless`: Whether the recipe requires a specific shape

## Example

```yml
recipe: # RECIPE (this is just the parent node, it won't always be 'recipe')
  ingredients: # https://helpch.at/docs/MC_VERSION/org/bukkit/Material.html
    A: APPLE
    G: GOLD_BLOCK
  shape:
    - "GGG"
    - "GAG"
    - "GGG"
  shapeless: false
  result:
    material: ENCHANTED_GOLDEN_APPLE
```