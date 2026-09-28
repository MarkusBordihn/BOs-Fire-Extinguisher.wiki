# Fire Extinguisher

The fire extinguisher puts out fires on the ground, on yourself and on other players. It clears all
fires within a radius instead of a single block, can freeze mobs and can be placed on the ground.

## Crafting

There are two variants: the standard fire extinguisher and the retro-themed copper fire
extinguisher. Both work the same.

### Fire Extinguisher

![Fire Extinguisher](images/screenshots/fire_extinguisher_normal.png)

<details>
   <summary>Crafting Recipe</summary>
   <img src="images/recipes/recipe_fire_extinguisher.png">
</details>

### Copper Fire Extinguisher

![Copper Fire Extinguisher](images/screenshots/fire_extinguisher_copper.png)

<details>
   <summary>Crafting Recipe</summary>
   <img src="images/recipes/recipe_fire_extinguisher_copper.png">
</details>

## Placement on the Ground

The fire extinguisher can be placed in four directions. To place it, sneak and press the right mouse
button.

## Usage

Target a burning block (or a block next to it) and press the right mouse button. Without a targeted
block the fire extinguisher does not activate.

Each spray uses up some durability. Between two sprays there is a short cooldown, set by
`fireExtinguisherCooldownTicks` (default `10` ticks).

## Refilling

A used fire extinguisher can be refilled at the [fire hydrant](FireStation#fire-hydrant).

## Soul Fire and Modded Fire

![Copper Fire Extinguisher on soul fire](images/screenshots/fire_extinguisher_soul_fire.png)

The fire extinguisher also puts out soul fire, campfires and soul campfires. Fire blocks from other
mods are extinguished when they extend the vanilla fire block or are listed in the `minecraft:fire`
block tag.

Other blocks can be added in two ways:

- A data pack adds them to the `fire_extinguisher:extinguishable` block tag.
- The `extinguishableBlocks` config option lists their ids, for example
  `extinguishableBlocks=burnt:fire_block,minecraft:magma_block`.
