## Whitelisting item costumes:
Want to support some specific items that you're fine with having on your character? Just give them a whitelist! This is a simple function you can call that goes right after the "AddPlayer" function. This accepts an unlimited amount of ONLY collectible items. Example below:
```Lua
costumeProtector:AddItemCostumeWhitelist(
    PLAYER_EEVEE,
    {
    CollectibleType.COLLECTIBLE_SAD_ONION,
    CollectibleType.COLLECTIBLE_PONY
    }
)
```
When the library resets your costume, it checks if you have the item or the effect of the item in order to apply that item's costume, with some manual exceptions to where some are only added with their effect active. This mainly applies to active items. You can edit this "only on effect" list if you wish, or even add your own custom items to it.

***

## Whitelisting null costumes:
Same as the item costumes, but for null costumes instead! Null costumes are costumes that exist in the game but aren't directly connected to anything, being added in specific cases, such as transformations, pills, and more. Example below:
```Lua
costumeProtector:AddNullItemCostumeWhitelist(
    PLAYER_EEVEE,
    {
    NullItemID.ID_GUPPY,
    NullItemID.ID_BOB,
    NullItemID.ID_I_FOUND_PILLS
    }
)
```
When the library resets your costume, it only checks if you have these null effects active in order to apply them. Some NullItemIDs (IDs for null costumes) do not double as a check for their effect, making them useless.


***

## Whitelisting trinket costumes:
Although a total of 3 trinket costumes exist, it's still important to account for them. This includes Red Patch, Tick, and Azazel's Stump.
```Lua
costumeProtector:AddTrinketCostumeWhitelist(
    PLAYER_EEVEE,
    {
    TrinketType.TRINKET_TICK,
    TrinketType.TRINKET_RED_PATCH,
    TrinketType.TRINKET_AZAZELS_STUMP
    }
)
```