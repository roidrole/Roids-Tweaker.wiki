Allows adding compostable items and setting the harvest level for crops

Importing class
```ZenScript
import mods.roidtweaker.mistyworld.MistyWorld;
```

## Methods
All methods are static

| Method name    | Parameters                                        | Description                                                     |
|----------------|---------------------------------------------------|-----------------------------------------------------------------|
| addCompostable | stack as IItemStack                               | Adds this stack as compostable                                  |
| addHarvestType | block as IBlockDefinition, min as int, max as int | Sets the tier of soil needed for harvest. See below             |


The soil types are the following:
- 1\. Clay Soils (flowering, marsh plants, cereals)
- 2\. Forest and Tropical Soils (vegetables)
- 3\. Sandy and Stony Soils (tubers)

This means that attempting to set a tier lower than 1 or greater than 3 will error.
You also cannot overwrite a default soil type.
