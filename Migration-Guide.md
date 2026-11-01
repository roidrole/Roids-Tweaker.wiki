# Migration Guide

A guide on how to migrate from the different included mods.
This is also an overview of breaking changes

### Mod list:
- [Alfinivia](#alfinivia)
- CraftTweaker Integration: Nothing to do
- [CraftTweakerUtils](#crafttweaker-utils)
- Extra Tweaker: Nothing to do
- [Immersive Engineering Tweaks](#immersive-engineering-tweaks)
- [Immersive Tweaker](#immersive-tweaker)
- MekaTweaker: Nothing to do
- MineralMixTweaker: Nothing to do
- [Random Things Tweaker](#random-things-tweaker)
- [Rocky Tweaks](#rocky-tweaks)
- Thermal Expansion Specialization Hooks: Nothing to do
- [Tweaked](#tweaked)
- [VanillaAnvilRepair](#vanillaanvilrepair)
- [Villager Trade Tables](#villager-trade-tables)
- [ZenCloche](#zencloche)
- [ZenUtils](#zenutils) (no, not that one, [this](https://www.curseforge.com/minecraft/mc-mods/zenutils) one)

## Alfinivia
Alfinivia, uniquely, is compatible with Roid's Tweaker because only some features were integrated. These features are: 
- Bullet Builder
- Chemthrower and Railgun bullets
- Misty World support

And here is what you need to do:
- Class renames;
  - `mods.alfinivia.ImmersiveEngineering` → `mods.roidtweaker.immersiveengineering.IEGuns`
  - `mods.alfinivia.MistyWorld` → `mods.roidtweaker.mistyworld.MistyWorld`
- If you used custom functions in the bullet builder, you might need to explicitly cast them. See [the wiki entry](Immersive-Engineering#ieguns)

## Crafttweaker Utils
- `mods.ctutils.utils.IRandom` has been removed in favor of expanding `crafttweaker.util.IRandom`. It also became the return type of `Math.getRandom()`
- `mods.ctutils.world.IExplosion` has been removed in favor of expanding `crafttweaker.world.IExplosion`
- `mods.ctutils.world.World` has been removed in favor of expanding `crafttweaker.world.IWorld`
- `#onside` → `#sideonly`

## Immersive Engineering Tweaks
- `mods.immsersivetweaks.MetalPress.addRecipe`, which was added to add a nbt-sensitive parameter has been replaced with `mods.immersiveengineering.MetalPress.addRecipeNBT`
  - The signature of both functions aren't the same, consult [the wiki entry](Immersive-Engineering#metal-press-expansion)
- `mods.immersivetweaks.Slag` → `mods.roidtweaker.immersiveengineering.SlagReplacer`
    - The signature of both functions aren't the same, consult [the wiki entry](Immersive-Engineering#slag-replacer)

## Immersive Tweaker
- `mods.immersivetweaker.Recycling.allowItemForRecycling` → `mods.immersiveengineering.ArcFurnace.addRecycling`
- `mods.immersivetweaker.Recycling.makeStackInvalidRecyclingOutput` → `mods.immersiveengineering.ArcFurnace.removeRecyclingOutput`

## Random Things Tweaker
- Imbuing was moved to its own class
  - `mods.rt.RandomThingsTweaker.addImbuingRecipe` → `mods.roidtweaker.randomthings.Imbuing.addRecipe`
      - The signature of both functions aren't the same, consult [the wiki entry](Random-Things#imbuing)
  - `mods.rt.RandomThingsTweaker.removeAllImbuingRecipes` → `mods.roidtweaker.randomthings.Imbuing.clearRecipes`
- `mods.rt.RandomThingsTweaker.addAnvilRecipe` → `mods.roidtweaker.minecraft.Anvil`

## Rocky Tweaks
- `mods.rockytweaks.Anvil` → `mods.roidtweaker.minecraft.Anvil`
- `mods.rockytweaks.Merchant` was removed in favor of [RoidTweaker's villager system](Villager) (`getCareer`, then `addTrade`)

## Tweaked
Rewrite everything into CraftTweaker. Everything you can do in tweaked can be done in CT.

Both mods are compatible.

## VanillaAnvilRepair
Only the CraftTweaker API has been merged into [Anvil](Anvil), specifically `addRepair`

If you were using the config and plan on continuing doing so, the mods are perfectly compatible.

## Villager Trade Tables
RoidTweaker's villager system is capable of everything that Villager Trade Tables can do.

It will require a rewrite of the trades that were added through Villager trade table.

Both mods are compatible.

## ZenCloche
ZenCloche has been rewritten and a lot of fluid/item functions have been merged and use IIngredient.

You will have to rewrite most of your script using ZenCloche. 
Equivalent functions exist, but due to the above merging, I will not list them all here

## ZenUtils
**This is not the popular Zen Utils, but another mod that shares its name**

- `zenutils.aabb.IAxisAlignedBB` → `crafttweaker.util.IAxisAlignedBB` with [IWorld expansion](Vanilla-Expansion#iworld-expansion) for `getEntityItemsWithinAABB` and `getEntitiesWithinAABB`

Note: you might need to write custom functions if you used to use the more advanced IAxisAlignedBB functions.