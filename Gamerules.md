Allows creation, modification, activation and deactivation of [gamerules](https://minecraft.wiki/w/Game_rule)

Internally, GameRules are just a way of storing data in the world. We do not expand on this concept, merely exposing it to CraftTweaker.

GameRules all have a string key and a 'shared' bool, string, int and double value that are all set simultaneously by setOrCreateGameRule if the provided string can be converted. 

Import : 
```ZenScript
import mods.ctutils.world.IGameRules;
```

You can get an IGameRule object from [IWorld](https://github.com/roidrole/Roids-Tweaker/wiki/Vanilla-Expansion#iworld-expansion).getGameRules()

This object contains information about all games rules.

With it, you can do the following : 


| Method              | Parameters                                     | Description                                                           | DefaultValue |
|---------------------|------------------------------------------------|-----------------------------------------------------------------------|--------------|
| getBoolean          | name as string                                 | Gets the boolean value of a GameRule                                  | false        |
| getString           | name as string                                 | Gets the string value of a GameRule                                   | ""           |
| getInt              | name as string                                 | Gets the int value of a GameRule                                      | 0            |
| getDouble           | name as string                                 | Gets the double value of a GameRule                                   | 0.0          |
| hasRule             | name as string                                 | Checks if GameRule exists                                             |
| getRules            | [None]                                         | Returns a list of all rule names                                      |
| addGameRule         | key as string, value as string, type as string | Adds a GameRule to this world                                         |
| setOrCreateGameRule | key as string, value as string                 | If GameRule exists, set the value. Otherwise, create it with type any |