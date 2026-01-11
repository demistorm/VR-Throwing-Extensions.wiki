# VR Throwing Extensions Wiki
*Note: My first time writing a wiki, I'm not sure what the best way to do this is but here goes. My apologies if it is overly verbose...*

The goal of this mod is to add the ability to immersively drop and throw items in Vivecraft. But then it was discovered that throwing weapons is a lot of fun and then it branched out from there.

This wiki will be an overview of the mod's features and settings. Hope you find it helpful!

Any questions after reading? [Discord](https://discord.gg/7uttzPbTGq)

---

# Weapon Effects
Weapons or tools (that deal more than 1 damage) can be thrown with VTE and will deal their full weapon damage + enchantments. This can be a fun and effective form of mid-range combat. 

---

There are multiple Weapon Effect options. I will outline each here.

**BOOMERANG**: This is the default option. Simply put, throwing any weapon will strike an entity (mob or player) and come flying back to wherever it was thrown. It *will* deal damage if it hits anything on its return path, including the player! For this reason, catching is essential. The most effective use of boomerang is throw, bounce, catch, then throw again and so on.

**EMBED**: For a more realistic experience, thrown weapons will lodge themselves in their targets. Multiple weapons can be embedded at the same time. Each embedded weapon deals 1 damage every second and a half. It is a proven strategy to throw an axe into a creeper and make a run for it until it dies. Embedded weapons can be pulled out by using the catching system. 

**OFF**: Weapons will still deal full damage when hitting the entity, but instead of embedding or boomeranging, the weapon will simply drop into its item form in the same way throwing a block of dirt or something does. 

---

# Throwable Projectiles
Throwable Projectiles are defined in this mod as items that when used, spawn a projectile. They are throwable when they are added to the Throwable Projectiles config (projectile-items.json). There is an interactive menu in the mod settings that allows adding items too, either vanilla or modded. **Make sure to enter the right item_id or it will not work.** You can use the command **/itemID** to get an item's id in-game. Alternatively, you can use **/addProjectileItemID** to directly add a held item to the list. 

---

To "throw" these projectiles, by default it is performed the same as throwing any other item with this mod. Just hold the attack/destroy keybind, make a throwing motion, and release! 

Keep in mind, it isn't just items like snowballs and ender pearls that work with this method. Even things like fishing poles actually spawn in an entity and it works great for things like that too. Untested, but hypothetically this system could work even for magic staffs or the like. It also works with items like pokeballs from Cobblemon (actually tested) and more.

If you want to throw a catchable form of the item (want to pass it to a friend as an example) without its effects, hold the place/use keybind while throwing it and it will throw as a "generic" projectile in its item form. 

There is also a "Crouch Behavior" option. This has can be NORMAL or INVERTED. By default, it is NORMAL. What this means is that the throwable projectiles will work with regular throws but if the player is crouched, throws will throw it in its "generic" form like throwing regular blocks or food, etc. This allows you to primarily use the item as intended, immersively throwing it, but then if you want to pass it to a friend or toss it into your lava bin, just switch to crouched mode and throw the item, with the place/use keybind still working to throw the whole stack. If on INVERTED mode, it is the opposite. Throwing normally will throw the generic projectile, while crouching will allow you to throw the projectile with it's effects. 

---

<img width="960" height="720" alt="Screenshot_20260110_170721" src="https://github.com/user-attachments/assets/80e5b410-7e84-4d26-b628-c0fcea031636" />

---

# Placing Blocks
It is off by default, but enabling the "Place Blocks on Throw" setting allows players to, well, throw blocks and if they hit another block, place them. This works for any kind of placeable block, be it a painting, door, crafting table, or dirt. It also honors directional blocks like wood. 

The "Only Place Lights" option restricts placing blocks to only torches and lanterns. This provides a fun way to light up a cave without making it a royal pain just handing some cobblestone to your buddy. 

The Crouch Behavior option works the same as with Throwable Projectiles but here however it defaults to INVERTED. That means that to place blocks on throw, the player must be crouched (either physically crouching or in crouch-mode via Vivecraft). It can become the default throw behavior by switching to NORMAL which means the player would need to crouch to throw the item in its generic form.

---

<img width="960" height="720" alt="Screenshot_20260110_173759" src="https://github.com/user-attachments/assets/bf8c3a53-9698-444b-893a-f5f0c66684ce" />

---

# Extras
Various smaller features of the mod.

---

### Throwable TNT
TNT can be thrown like grenades! With flint and steel in the offhand, TNT in the main hand, simply swipe the TNT with the flint and steel while holding the throw keybind like a regular throw. It will light and the smoke will fade from black to red to orange to white. This process takes 5 seconds and once it reaches white, it will explode. 