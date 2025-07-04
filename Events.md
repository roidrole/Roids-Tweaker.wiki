Adds a few missing events from the game.

### PlayerFirstJoinEvent
Import : 
```ZenScript
import mods.roidtweaker.events.CTPlayerFirstJoinEvent;
```
This event extends [IPlayerEvent](https://docs.blamejared.com/1.12/en/Vanilla/Events/Events/IPlayerEvent/) and has no additional methods.

It is fired when a player logs in for the first time. More specifically, it is fired *during* PlayerLoggedInEvent (low priority) if the player's username was absent from the usernamecache.json during normal priority.