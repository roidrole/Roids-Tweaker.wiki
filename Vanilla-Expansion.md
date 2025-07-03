Adds missing features from crafttweaker itself. 

List of expansions :
- [IEntityXP](https://github.com/roidrole/Roids-Tweaker/wiki/Vanilla-Expansion#ientityxp-expansion)
- [IIngredient](https://github.com/roidrole/Roids-Tweaker/wiki/Vanilla-Expansion#iingredient-expansion)
- [IItemStack](https://github.com/roidrole/Roids-Tweaker/wiki/Vanilla-Expansion#iitemstack-expansion)
- [IPlayer](https://github.com/roidrole/Roids-Tweaker/wiki/Vanilla-Expansion#iplayer-expansion)
- [IRandom](https://github.com/roidrole/Roids-Tweaker/wiki/Vanilla-Expansion#irandom-expansion)
- [IServer](https://github.com/roidrole/Roids-Tweaker/wiki/Vanilla-Expansion#iserver-expansion)
- [IWorld](https://github.com/roidrole/Roids-Tweaker/wiki/Vanilla-Expansion#iworld-expansion)

## IEntityXP Expansion
| Method | Parameters   |
|--------|--------------|
| setXP  | value as int |

## IIngredient Expansion
| Method   | Description                                                                 |
|----------|-----------------------------------------------------------------------------|
| spread() | Returns an IIngredient[] of length this.count populated by this.setCount(1) |

## IItemStack Expansion
| Methods              | Return Type | Description                                                  |
|----------------------|-------------|--------------------------------------------------------------|
| asData()             | IData       | Serializes an ItemStack into its NBT form (also a ZenCaster) |
| fromData(IData data) | IItemStack  | Deserialize from NBT (Static method - ne need for an object) |
| isEnergyStorage()    | boolean     | Returns true if the itemstack is capable of storing energy   |

| ZenGetter | Return Type    | Description                                                                                                       |
|-----------|----------------|-------------------------------------------------------------------------------------------------------------------|
| energy    | IEnergyStorage | Get an IEnergyStorage instance from the item stack. Will produce an error if the item is not an energy container. |

## IPlayer Expansion
You can call these methods on an IPlayer instance.

| Methods                                                                                                            | Description                                                                                                                                                                        |
|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| void addExperience(int amount)                                                                                     | adds experiece points, instead of levels                                                                                                                                           |
| void removeExperience(int amount)                                                                                  | removes experience points                                                                                                                                                          |
| int getTotalXP()                                                                                                   | returns total XP amount the player has                                                                                                                                             |
| void playSound(String soundResourceLocation, float volume, float pitch)                                            | Note: Client and server players have different behaviors. For more info see how forge handles sound events. Check for whether the world is remote to determine what side it is on. |
| sendPlaySoundPacket(String soundResourceLocation, String soundCategory, Position3f pos, float volume, float pitch) | Makes the player play a sound on their client                                                                                                                                      |
| boolean isPlayerMP()                                                                                               | returns true if the IPlayer's internal object is an instance of EntityPlayerMP (server side player)                                                                                |
| boolean isFake()                                                                                                   | returns true if the IPlayer's internal object is an instance of FakePlayer                                                                                                         |
| IAdvancementProgress getAdvancementProgress(IAdvancement advancement)                                              | Get the progress of an advancement. Note that the player must be an instance of EntityPlayerMP or this will return null                                                            |

## IRandom Expansion
| Methods      | Description                                                                                                                                     |
|--------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| nextGaussian | Returns a random double following a [Standard Normal Deviation](https://en.wikipedia.org/wiki/Normal_distribution#Standard_normal_distribution) |

## IServer Expansion
| ZenGetter              | Return Type    | Description                                         |
|------------------------|----------------|-----------------------------------------------------|
| players                | IPlayer[]      | A list of all players on the server                 |
| playerCount            | int            |                                                     |
| maxPlayers             | int            |                                                     |
| getServerCommandSender | ICommandSender | Static method. Returns this server's command sender |

| Methods                                                                   | Description                                                                                                                     |
|---------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| IPlayer getPlayerByUUID(String uuid)                                      |                                                                                                                                 |
| IPlayer getPlayerByUsername(String name)                                  |                                                                                                                                 |
| void broadcastMessage(ITextComponent message, @Optional boolean isSystem) | Sends a message to all players and print in server logs. If isSystem is true it's a system message, otherwise it's chat message |

## IWorld Expansion
| Methods                                                                            | Parameters                                                                                                                                         |
|------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| void setOrCreateGameRule                                                           | key as string, value as string                                                                                                                     |
| [IGameRule](https://github.com/roidrole/Roids-Tweaker/wiki/Gamerules) getGameRules |                                                                                                                                                    |
| void playSound                                                                     | soundResourceLocation as string, soundCategory as string, location as Position3f, volume as float, pitch as float, @Optional distanceDelay as bool |
| boolean canSeeSky                                                                  | pos as IBlockPos                                                                                                                                   |
| boolean canSnowAt                                                                  | pos as IBlockPos, lightCheck as bool                                                                                                               |
| boolean canBlockFreeze                                                             | pos as IBlockPos, noWaterAdj as bool                                                                                                               |
| int getSkyLight                                                                    | pos as IBlockPos                                                                                                                                   |
| int getBlockLight                                                                  | pos as IBlockPos                                                                                                                                   |
| boolean setSpawnerEntity                                                           | pos as IBlockPos, entity as IEntityLivingBase                                                                                                      |
| IEntityXp createEntityXp                                                           | value as int                                                                                                                                       |
| void spawnEntityXp                                                                 | value as int, pos as IBlockPos                                                                                                                     |
