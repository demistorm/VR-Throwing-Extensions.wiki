This mod is **required** on servers for the client mod to work. To install, just add the mod's .jar file for the Minecraft version and loader of your server to the /mods folder. Config files will be located in "yourserver/config/vr-throwing-extensions". Unfortunately it is only compatible with modloaders (Fabric, Forge, and NeoForge). There is no support for plugin-based servers (Spigot, Paper, Purpur, etc) at this time. 

Important Note: **Options in this config are authoritative, meaning that they override whatever the player's personal settings are.** Disabling Aim Assist here will disable it for all players, just like setting the Weapon Effect will determine the behavior for everyone. This can be disabled by setting "serverAuthoritative" to false. 

---

Default mod config (vr-throwing-extensions.json):
```
{
  "serverAuthoritative": true,   // true or false
  "weaponEffect": "BOOMERANG",   // Accepted options are BOOMERANG, EMBED, and OFF
  "aimAssist": true,             // true or false
  "throwableProjectiles": true,  // true or false
  "placeBlocksOnThrow": false,   // true or false
  "onlyPlaceLights": false,      // true or false
  "throwableTNT": true,          // true or false
  "immersiveMCThrowables": true, // true or false
  "throwConflictingItems": true, // true or false
  "crouchBehaviorProjectiles": "NORMAL",   // Accepted options are NORMAL and INVERTED
  "crouchBehaviorPlaceBlocks": "INVERTED", // Accepted options are NORMAL and INVERTED
  "thrownItemDamage": "ON" 		 // Accepted options are ON, WEAPONS_ONLY, and MOBS_ONLY
}
```

---

Similarly, items added to projectile-items.json will work for all players regardless of their local configs. Make sure that the item_id's (including the proper namespace) are correct or else **they will not work**. Vanilla and modded items are supported. You can get the item_id in-game by using **/itemId** with this mod installed.