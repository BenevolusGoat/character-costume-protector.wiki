## Updating the player
In the case that you want to update the player's attributes, you can call a unique function: "UpdatePlayer".

```Lua
costumeProtector:UpdatePlayer(
    EntityPlayer,
    PlayerType,
    Normal Spritesheet,
    Flight Costume,
    Flight Spritesheet,
    Extra Costume
)
```
All of these aside from the EntityPlayer and PlayerType are optional. The end of the function will trigger a costume reset.

***

## Removing players
You can also remove players from the protection system in the middle of a run! Triggering either of these functions will act as if you switched from a protected to a non-protected character, which removes their costumes if any, adds all removed costumes, and removes them from the library's system. This can only be used on a character that is already protected, otherwise these will return an error.

```Lua
costumeProtector:RemovePlayer(EntityPlayer, PlayerType)
costumeProtector:RemoveAllPlayers(EntityPlayer)
```