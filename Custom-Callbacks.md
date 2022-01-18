## Custom Callbacks
That's right, this library comes with easy-to-use callbacks! In the case you need to fix something that the library can't take into account (but you don't want to touch the library), just use any of the three callbacks I've created:

* MC_POST_COSTUME_INIT - Triggers once after your player is initiated at the start of a run and their costume has been added
* MC_POST_COSTUME_RESET - Triggers every time your player's costume is reset by the library
* MC_POST_COSTUME_DEINIT - Triggers if you switch PlayerTypes/characters in a run that hasn't been added to the library (From your mod or other mods!), removing the custom costumes and re-adding the item costumes.

All 3 callbacks return the player as an argument.

Example:
```Lua
local function postCostumeReset(player)
    if player:GetData().IsCool then
        player:AddNullCostume(COSTUME_COOL)
    end
end
costumeProtector.AddCallback("MC_POST_COSTUME_RESET", postCostumeReset)
```
