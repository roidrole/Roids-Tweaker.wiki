Allows Addition and removal of villager professions, careers and trades. Comprised of three classes

# Commands
The main command is ```/ct villager```, split into three subcommands : professions, careers, trades, which each log the corresponding list. 
These lists are useful to know the indexes of stuff for getting/removing purposes, to get the names of professions and careers to use in CT and to debug your scripts.

# Villager :
The core class of the package, used for registering villagers and getting professions and careers

Import :
```ZenScript
import mods.roidtweaker.minecraft.villager.Villager;
```

| Method           | Parameters                                                                     | Description                                                                                                                                                                     |
|------------------|--------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| addProfession    | name as string, @Optional texture as string, @Optional zombieTexture as string | registers a new villager profession. Textures default to ```roidtweaker:textures/entity/villager/[name].png```                                                                  |
| addCareer        | profession as string, name as string                                           | Adds a new career to a profession                                                                                                                                               |
| addCareer        | profession as string, name as string[]                                         | Adds new careers to the specified profession. Recommended over calling the preceding function multiple times.                                                                   |
| removeProfession | profession as string                                                           | Prevents any profession with this resource location from being registered.                                                                                                      |
| clearCareers     | profession as string                                                           | Removes all careers from a profession. Note : Minecraft reacts quite poorly to a profession having no careers. You should add at least one to compensate.                       |
| removeCareer     | career as string                                                               | Prevents any career with this name from being registered. Requires #loader preinit or #loader contenttweaker.                                                                   |
| getCareer        | profession as string, careerIndex as int                                       | returns an IVillagerCareer object corresponding to the given profession and career id. Index is relative to the state of the registry after all removals, but otherwise current |
| getCareer        | profession as string, career as string                                         | Idem, but will try to find a profession whose name matches provided by looping through all.                                                                                     |
Note that the profession as string parameter takes the namespace:path format, ie minecraft:butcher

When adding a career, you should add a lang key for entity.Villager.INSERT_career_NaMe

# IVillagerCareer
Represents a Villager Career. Is used to add trades. It is recommended to save this object to a value if adding multiple

Import :
```ZenScript
import mods.roidtweaker.minecraft.villager.IVillagerCareer;
```

## Adding trades
The basic method for adding trades is the following : 
```ZenScript
addTrade(level as int, sell as IIngredient, buy1 as IIngredient, @Optional(null) buy2 as IIngredient)
```
The mod will create a trade with a random ItemStack matching the provided Ingredients. As such, the only supported IIngredient method is the .or(). This also supports meta wildcards

There are also two additional methods acting as shortcuts. They take the same parameters as the above. I will only list extra optional parameters : 

| method                   | Extra Optional Parameters        | Description                                                                                                            |
|--------------------------|----------------------------------|------------------------------------------------------------------------------------------------------------------------|
| addTradeForEnchantedItem | minLevel as int, maxLevel as int | Randomly enchants the output with an enchantment level chosen at random between min and max                            |
| addTradeForPotionItem    | potionKeys as string[]           | Will populate the Potion:"" tag of the output with a random potion id from the array, or all registered if unspecified |

## Removing trades
| method      | Parameters                                     | Description                                                                                                                                                                |
|-------------|------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| removeTrade | @Optional level as int, @Optional index as int | Removes the trade at the specified index. You can get the index by running /ct villager trades. If any parameter is unspecified, the level/profession's trades are cleared |