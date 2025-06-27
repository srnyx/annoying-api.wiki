**Bold** keys are REQUIRED, everything else is optional!

# Table of contents

- **[Sound](#sound-)**
  - [Examples](#examples)
- **[Potion effect](#potion-effect-)**
  - [Examples](#examples-1)
- **[Attribute modifier](#attribute-modifier-)**
  - [Example](#examples-2)
- **[Item stacks](#item-stacks-)**
  - [Examples](#examples-3)
- **[Recipes](#recipes-)**
  - [Example](#example)

# Sound [↑](#table-of-contents)

- **`sound`:** The ID/name of the sound that will be played *https://srnyx.com/docs/spigot/org/bukkit/Sound.html*
- `volume`: The volume at which the sound will be played (defaults to `1`)
- `pitch`: The pitch at which the sound will be played (defaults to `1`)
- `category` (1.11+): The category that the sound will be played through *https://srnyx.com/docs/spigot/org/bukkit/SoundCategory.html*

## Examples

```yml
sound: # SOUND (this is just the parent node, it won't always be 'sound')
  sound: ENTITY_GENERIC_EXPLODE # https://srnyx.com/docs/spigot/org/bukkit/Sound.html
  volume: 0.5
  pitch: 1.5
  category: BLOCKS # https://srnyx.com/docs/spigot/org/bukkit/SoundCategory.html
```
```yml
sound: # SOUND (this is just the parent node, it won't always be 'sound')
  sound: ENTITY_EXPERIENCE_ORB_PICKUP # https://srnyx.com/docs/spigot/org/bukkit/Sound.html
```

# Potion effect [↑](#table-of-contents)

- **`type`:** The type of the potion effect *https://srnyx.com/docs/spigot/org/bukkit/potion/PotionEffectType.html*
- **`duration`:** How long the effect will last for (in ticks)
- `amplifier`: The level of the effect, 0 being 1 in-game (defaults to `0`)
- `ambient`: Makes potion effect produce more, translucent, particles (defaults to `true`)
- `particles`: Whether this effect has particles (defaults to `true`)
- `icon` (1.13+): Whether this effect has an icon (defaults to `true`)

## Examples

```yml
potion-effect: # POTION EFFECT (this is just the parent node, it won't always be 'potion-effect')
  type: SPEED # https://srnyx.com/docs/spigot/org/bukkit/potion/PotionEffectType.html
  duration: 300 # 15 seconds
  amplifier: 4 # Level 5 in-game
  ambient: false
  particles: false
  icon: false
```
```yml
potion-effect: # POTION EFFECT (this is just the parent node, it won't always be 'potion-effect')
  type: SPEED # https://srnyx.com/docs/spigot/org/bukkit/potion/PotionEffectType.html
  duration: 300 # 15 seconds
```

# Attribute modifier [↑](#table-of-contents)

This is only available for 1.9 and higher!

- **`name`:** The unique string identifier for the modifier
- **`operation`:** The type of operation the modifier should use *https://srnyx.com/docs/spigot/org/bukkit/attribute/AttributeModifier.Operation.html*
- `amount`: The amount that will be applied using the given operation (defaults to `0`, so technically required)
- `slot` (1.13.2+): If supplied, the item must be on this equipment slot for the modifier to take effect *https://srnyx.com/docs/spigot/org/bukkit/inventory/EquipmentSlot.html*

*The attribute the modifier will affect is not included here, as it is usually the name of the key like in [Item stacks](#item-stacks-)*

## Examples

```yml
attribute-modifier: # ATTRIBUTE MODIFIER (this is just the parent node, it won't always be 'attribute-modifier')
  name: health_boost
  operation: ADD_NUMBER # https://srnyx.com/docs/spigot/org/bukkit/attribute/AttributeModifier.Operation.html
  amount: 5
  slot: HEAD # 1.13.2+, https://srnyx.com/docs/spigot/org/bukkit/inventory/EquipmentSlot.html
```
```yml
attribute-modifier: # ATTRIBUTE MODIFIER (this is just the parent node, it won't always be 'attribute-modifier')
  name: health_boost
  operation: MULTIPLY_SCALAR_1 # https://srnyx.com/docs/spigot/org/bukkit/attribute/AttributeModifier.Operation.html
```

# Item stacks [↑](#table-of-contents)

- **`material`:** The material of the item stack *https://srnyx.com/docs/spigot/org/bukkit/Material.html*
- `count`: The number of items the item stack should have
- `damage`: If the stack has durability, how much damage should the stack have (max durability - damage = new durability)
- `name`: The display name of the stack, color codes are supported (using `&`)
- `lore`: The lines of the lore of the stack, color codes are supported (using `&`)
- `enchantments`: All of the different (potentially unsafe) enchantments the stack should have (key is the enchantment, value is the level) *https://srnyx.com/docs/spigot/org/bukkit/enchantments/Enchantment.html*
- `flags`: The list of item flags the stack should have *https://srnyx.com/docs/spigot/org/bukkit/inventory/ItemFlag.html*
- `data`: All of the data that should be added to the item (for internal use), all keys/values are treated as strings (do not put lists, maps, etc...)
- `unbreakable` (1.11+): Whether the stack should be marked as unbreakable or not
- `attribute-modifiers` (1.13.2+): The list of attribute modifiers the stack should have (key is the attribute, value is the [modifier data](#attribute-modifiers-)) *https://srnyx.com/docs/spigot/org/bukkit/attribute/Attribute.html*
- `custom-model-data` (1.14+): The custom model data the stack should have

## Examples

```yml
item: # ITEM STACK (this is just the parent node, it won't always be 'item')
  material: DIAMOND_PICKAXE # https://srnyx.com/docs/spigot/org/bukkit/Material.html
  count: 1
  damage: 561 # Since Diamond Pickaxes have 1,561 durability, the new durability will be 1,000
  name: "&c&lGOD PICKAXE"
  lore:
    - "&7The most epic pickaxe in the game!"
    - "&7&oMake sure not to drop it..."
  enchantments: # https://srnyx.com/docs/spigot/org/bukkit/enchantments/Enchantment.html
    DIG_SPEED: 5 # Efficiency 5
    LOOT_BONUS_MOBS: 2 # Looting 2
  flags: # https://srnyx.com/docs/spigot/org/bukkit/inventory/ItemFlag.html
    - HIDE_UNBREAKABLE
    - HIDE_ENCHANTS
  data:
    owner: srnyx
    instakill: true
    points: 5
  unbreakable: true # 1.11+
  attribute-modifiers: # 1.13.2+, https://srnyx.com/docs/spigot/org/bukkit/attribute/Attribute.html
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
  material: APPLE # https://srnyx.com/docs/spigot/org/bukkit/Material.html
  count: 32
```

# Recipes [↑](#table-of-contents)

- **`ingredients`:** The character aliases and their corresponding materials (key is the character, value is the material) *https://srnyx.com/docs/spigot/org/bukkit/Material.html*
- **`shape`:** The shape the recipe should take, or, if shapeless, it will be used to get the amount of each ingredient. This should use the characters listed in `ingredients` and only be 3 rows
- **`result`:** The end result of the recipe (see **[Item stacks](#item-stacks-)** above for more info)
  - This may not always be required, depending on what the recipe is for and what the plugin is doing
- `shapeless`: Whether the recipe requires a specific shape (defaults to `false`)

## Example

```yml
recipe: # RECIPE (this is just the parent node, it won't always be 'recipe')
  ingredients: # https://srnyx.com/docs/spigot/org/bukkit/Material.html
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