## Whitelisting item costumes:
Want to support some specific items that you're fine with having on your character? Just give them a whitelist! This is a simple function you can call that goes right after the "AddPlayer" function. This accepts an unlimited amount of ONLY collectible items. Example below:
```Lua
costumeProtector:ItemCostumeWhitelist(
    PLAYER_EEVEE,
    {
    [CollectibleType.COLLECTIBLE_SAD_ONION] = true,
    [CollectibleType.COLLECTIBLE_PONY] = true,
    [CollectibleType.COLLECTIBLE_SPOON_BENDER] = false
    }
)
```
When the library resets your costume, it checks if you have the item or the effect of the item in order to apply that item's costume, with some manual exceptions to where some are only added with their effect active. This mainly applies to active items. You can edit this "only on effect" list if you wish, or even add your own custom items to it.

On a side note, if you would like to update your whitelist mid-run for any reason, simply call the same function again with your updated specifications. This is mainly useful for disabling already whitelisted costumes if you no longer want them.

```Lua
costumeProtector:ItemCostumeWhitelist(
    PLAYER_EEVEE,
    {
    [CollectibleType.COLLECTIBLE_SAD_ONION] = false,
    [CollectibleType.COLLECTIBLE_PONY] = false,
    [CollectibleType.COLLECTIBLE_SPOON_BENDER] = false
    }
)
```

***

## Whitelisting null costumes:
Same as the item costumes, but for null costumes instead! Null costumes are costumes that exist in the game but aren't directly connected to anything, being added in specific cases, such as transformations, pills, and more. Example below:
```Lua
costumeProtector:NullItemCostumeWhitelist(
    PLAYER_EEVEE,
    {
    [NullItemID.ID_GUPPY] = true,
    [NullItemID.ID_BOB] = true,
    [NullItemID.ID_I_FOUND_PILLS] = true
    }
)
```
When the library resets your costume, it only checks if you have these null effects active in order to apply them. Some NullItemIDs (IDs for null costumes) do not double as a check for their effect, making them useless.


***

## Whitelisting trinket costumes:
Although a total of 3 trinket costumes exist, it's still important to account for them. This includes Red Patch, Tick, and Azazel's Stump.
```Lua
costumeProtector:TrinketCostumeWhitelist(
    PLAYER_EEVEE,
    {
    [TrinketType.TRINKET_TICK] = true,
    [TrinketType.TRINKET_RED_PATCH] = true,
    [TrinketType.TRINKET_AZAZELS_STUMP] = true
    }
)
```