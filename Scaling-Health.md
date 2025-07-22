Provides access to ScalingHealth's difficulty.

ScalingHealth must be installed for this to work.

Contents :
- [DifficultyManager](https://github.com/roidrole/Roids-Tweaker/wiki/Scaling-Health#difficultymanager)
- [IPlayer Expansion](https://github.com/roidrole/Roids-Tweaker/wiki/Scaling-Health#iplayer-expansion)
- [IWorld Expansion](https://github.com/roidrole/Roids-Tweaker/wiki/Scaling-Health#iworld-expansion)

Importing class
``` ZenScript
import mods.ctintegration.scalinghealth.DifficultyManager;
```
## Methods
| Method                                                                                 | Description                |
|----------------------------------------------------------------------------------------|----------------------------|
| static void setDifficulty(IPlayer player, double value)                                | Sets difficulty for player |
| static void addDifficulty(IPlayer player, double value)                                |                            |
| static void addDifficulty(IPlayer player, double value, boolean affectWorldDifficulty) |                            |
| static double getDifficulty(IPlayer player)                                            |                            |
| static double getWorldDifficulty(IWorld world)                                         |                            |
| static void setWorldDifficulty(IWorld world, double value)                             |                            |
| static void addWorldDifficulty(IWorld world, double value)                             |                            |
| static IDate getLastTimePlayed(IPlayer player)                                         |                            |
| static float getMaxHealth(IPlayer player)                                              |                            |
| static void setMaxHealth(IPlayer player, float value)                                  |                            |
| static void addMaxHealth(IPlayer player, float value)                                  |                            |
| static double getAreaDifficulty(IPlayer player)                                        |                            |
| static double getAreaDifficulty(IWorld world, IBlockPos pos)                           |                            |

## IPlayer Expansion
You can call these methods on an IPlayer instance.

| Method                    | Parameters | Return Type |
|---------------------------|------------|-------------|
| getScalingHealthMaxHealth | [None]     | double      |
| setScalingHealthMaxHealth | double     | void        |
| getScalingHealthMaxHealth | [None]     | double      |
| setScalingHealthMaxHealth | double     | void        |
| getAreaDifficulty         | [None]     | double      |
| getLastTimePlayed         | [None]     | double      |

## IWorld Expansion
You can call these methods on an IWorld instance.

| Method             | Parameters       | Return Type | Description               |
|--------------------|------------------|-------------|---------------------------|
| getWorldDifficulty | [None]           | double      | Gets the world difficulty |
| setWorldDifficulty | value as double  | void        | Sets the world difficulty |
| getAreaDifficulty  | pos as IBlockPos | double      | Gets the area difficulty  | 

double IWorld#getAreaDifficultyAt(IBlockPos pos)
