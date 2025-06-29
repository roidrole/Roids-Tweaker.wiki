Wraps F0R's API to make it accessible to CraftTweaker. Allows for modification of the world's ore data

### Components : 
- IWorld Expansion
- IF0RWorld
- IChunkData
- IFluidData
- IOreData

## IWorld Expansion
Used solely to get an IF0RWorld. Only one method

```ZenScript
IWorldObj.getF0RWorld();
```

## IF0RWorld
Used to get and set the F0R data in a world

| Method                | Parameters                     | Description                                   |
|-----------------------|--------------------------------|-----------------------------------------------|
| getAllLoadedChunkData | [No Params]                    | Returns the entire Map<ChunkPos, IChunkData>  |
| getLoadedChunkData    | IChunkPos pos                  | Gets the ChunkData of a chunk                 |
| setLoadedChunkData    | IChunkPos pos, IChunkData data | If loaded, updates the ChunkData of a chunk   |
| loadChunkData         | IChunkPos pos, IChunkData data | Unconditionally sets the ChunkData of a chunk |
| unloadChunkData       | IChunkPos pos                  | Removes this ChunkData from the map           |
| unloadAllChunkData    | [No Params]                    | Same, but for all chunks                      |