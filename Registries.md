Allows blacklisting registry objects from being loaded.

**Requires config:`mixin category.allowRemovingRegistries=true`**

Basically taken from StellarCore, but adapted to work with ZenScript

## Import : 
```ZenScript
import mods.roidtweaker.forge.Registries;
```

## Methods
There is a single method:
```ZenScript
Registries.disable(registryName as string);
```
This will prevent the forge registry (specifically ForgeRegistries.TYPE.register()) form registering any item with this registry name.

This method can only prevent registry entries form being added and, as such, only applies to entries added after it is loaded. Use #loader preinit or #loader contenttweaker for best results.

Be cautious when using this functionality. Read your logs and look out for errors/crashes