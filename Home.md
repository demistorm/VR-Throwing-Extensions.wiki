# VR Throwing Extensions Wiki
*Note: My first time writing a wiki, I'm not sure what the best way to do this is but here goes. My apologies if it is overly verbose...*

The goal of this mod is to add the ability to immersively drop and throw items in Vivecraft. But then it was discovered that throwing weapons is a lot of fun and then it branched out from there with different weapon effects, flatscreen mode, and on and on.

This wiki will be an overview of the mod's features and settings. Hope you find it helpful!

Any questions after reading? [Discord](https://discord.gg/7uttzPbTGq)

---

# Basic Usage
How to catch and throw!
## VR
**Throwing**: Simply hold your attack/destroy keybind, make a throwing motion, and release! Hold your place/use keybind at the same time to throw the whole stack.

**Catching**: To catch a thrown item (or stack of items), reach towards it with an empty hand and simply hold your attack/destroy keybind. Like an opposite throw! In Multiplayer, other players can catch items too! Catching works for all thrown items except for [Throwable Projectiles](https://github.com/demistorm/VR-Throwing-Extensions/wiki#throwable-projectiles) and [TNT](https://github.com/demistorm/VR-Throwing-Extensions/wiki#throwable-tnt).

**Offhand**: Offhand throwing/catching (1.4.0+) works identically to the main hand. To use it on Vivecraft, go into SteamVR's controller bindings, modded tab, and select whatever button/trigger you want to activate it and then have fun! (I personally unbound Vivecraft's teleport binding and then binded offhand throwing to that input)

For details on rebinding these keybinds, refer to [Rebinding Controls](https://github.com/demistorm/VR-Throwing-Extensions/wiki#rebinding-controls).

## Flatscreen
To **throw**, hold the drop key (default "Q"), make an arc with the mouse, and release! The charge meter will turn white when the throw has enough force to throw. To **catch**, hold the drop key with an empty hotbar slot and viola!

Not all VR features are available in Flatscreen mode (e.g. offhand throwing, TNT tossing), but most do! 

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
Throwable Projectiles (enabled by default) are defined in this mod as items that when used, spawn a projectile. They are throwable when they are added to the Throwable Projectiles config (projectile-items.json). There is an interactive menu in the mod settings that allows adding items too, either vanilla or modded. **Make sure to enter the right item_id or it will not work.** You can use the command **/itemID** to get an item's id in-game. There is also a more detailed output with the command /itemInfo (1.21.1+). Alternatively, you can use **/addProjectileItemID** to directly add a held item to the list. 

Throwing an enabled "throwable projectile" will spawn the vanilla/modded projectile entity with the same position and velocity as if you are throwing any other VTE projectile. This allows you to use projectiles in an incredibly immersive way with all of the features of the mod ([Aim Assist](https://github.com/demistorm/VR-Throwing-Extensions/wiki#aim-assist) for instance)! 

---

To "throw" these projectiles, by default it is performed the same as throwing any other item with this mod. Just hold the attack/destroy keybind, make a throwing motion, and release! 

Keep in mind, it isn't just items like snowballs and ender pearls that work with this method. Even things like fishing poles actually spawn in an entity and it works great for things like that too. Untested, but hypothetically this system could work even for magic staffs or the like. It also works with items like pokeballs from Cobblemon (actually tested) and more.

If you want to throw a catchable form of the item (want to pass it to a friend as an example) without its effects, hold the place/use keybind while throwing it and it will throw as a "generic" projectile in its item form. 

---

There is also a "Crouch Behavior" option. This has can be NORMAL or INVERTED. By default, it is NORMAL. What this means is that the throwable projectiles will work with regular throws but if the player is crouched, throws will throw it in its "generic" form like throwing regular blocks or food, etc. This allows you to primarily use the item as intended, immersively throwing it, but then if you want to pass it to a friend or toss it into your lava bin, just switch to crouched mode and throw the item, with the place/use keybind still working to throw the whole stack. If on INVERTED mode, it is the opposite. Throwing normally will throw the generic projectile, while crouching will allow you to throw the projectile with it's effects. 

Important Note: **All of the default throwable projectiles in the config are disabled by default when ImmersiveMC is present. It is recommended to read that [section](https://github.com/demistorm/VR-Throwing-Extensions/wiki#immersivemc-compatibility) at the end of this wiki for more info.**

---

<p align="center">
  <img src="https://github.com/user-attachments/assets/80e5b410-7e84-4d26-b628-c0fcea031636" width="90%" />
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/1b00d9f3-a3a0-4028-9289-2f6ec1d01a22" width="49%" />
  <img src="https://github.com/user-attachments/assets/97a54f1b-8b6f-4817-9704-1f69e7b1ce7e" width="49%" />
</p>

---

# Placing Blocks
It is off by default, but enabling the "Place Blocks on Throw" setting allows players to, well, throw blocks and if they hit another block, place them. This works for any kind of placeable block, be it a painting, door, crafting table, or dirt. It also honors directional blocks like wood. Water/lava/fish buckets are also able to be placed this way (1.4.1+)!

The "Only Place Lights" option restricts placing blocks to only torches and lanterns. This provides a fun way to light up a cave without making it a royal pain just handing some cobblestone to your buddy. 

The Crouch Behavior option works the same as with Throwable Projectiles but here however it defaults to INVERTED. That means that to place blocks on throw, the player must be crouched (either physically crouching or in crouch-mode via Vivecraft/Visor). It can become the default throw behavior by switching to NORMAL which means the player would need to crouch to throw the item in its generic form.

---

<p align="center">
  <img src="https://github.com/user-attachments/assets/bf8c3a53-9698-444b-893a-f5f0c66684ce" width="90%" />
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/eaa8ce5b-b1e9-483c-b150-071c959fca7d" width="49%" />
  <img src="https://github.com/user-attachments/assets/9aa9dafc-1c87-4667-b0e1-3c34b556a79b" width="49%" />
</p>

---

# Extras
Various smaller features of the mod.

---

## Throwable TNT
TNT can be thrown like grenades! With flint and steel in the offhand, TNT in the main hand, simply swipe the TNT with the flint and steel while holding the throw keybind like a regular throw. It will light and the TNT smoke will fade from black to red to orange to white. This process takes 5 seconds and once it reaches white, it will explode. *Yes, even in your hand.* You have been warned.

Throwing the TNT will continue the same countdown from when it was held, so depending on your goals, timing is key. Remember, white means boom.

<p align="center">
  <img src="https://github.com/user-attachments/assets/091a554f-5541-4136-9a8d-32eea3340fbf" width="49%" />
  <img src="https://github.com/user-attachments/assets/1811c1e2-bcbe-44b4-b34a-831b69ad6b22" width="49%" />
</p>

---

## Aim Assist
Aim Assist (enabled by default) does exactly what it sounds like. Takes throws from wow I can't throw to wow, look at me! Just kidding, but it does help. There's a couple helpful things to know about Aim Assist in this mod. First, some technicals. The max distance it checks for entities is **25 blocks**. Anything further than that is probably luck anyways. Another thing to note is that **aim assist works in a 35° angle** from the direction of the throw. Sometimes if it is at the edge of that window it can feel a little forced, but trust me when I tell you, it helps when you need it. 

When enabled, aim assist is used on every throw made. So it assists with throwing items, weapons, throwable projectiles, every throw. Raw VR throwing is never consistent, especially with inside out tracking like the Rifts, Quests and Frames of the world. Since humans are amazing, it is still possible to get pretty good at it but I highly recommend leaving this setting on for a less frustrating experience. 

Aim Assist uses an entity prioritization system. This does mean that sometimes the system picks a different entity than the one you meant to hit but the idea is to save your buddy the pain of getting a netherite axe to the face when a creeper is about to blow up next to them. Now it is a fairly complex priority system but moral of the story: Aim assist calculates a score for each entity within range based on trajectory, distance, and angle trying to figure out which one you most likely meant to hit. Then it multiplies that score by a value depending on the type of entity. The priority list goes **Hostile Mobs -> Neutral Mobs -> Players** So given a group of three entities, a zombie, a sheep, and a player, if they are all right next to each other, the system will target the zombie. If just a sheep and a player, it will target the sheep. However, if the player is a little closer and more in-line with the direction of the throw, it is very likely that the system will choose the player. Hope that all makes sense.

---

## Blood Particles
Blood particles (on by default) simply add more immersion and an easy way to tell when a mob has a weapon embedded in them. It has it's own config because it is purely clientside, the server has no say whether you see these particles or not. They can be disabled for anyone that doesn't think blood belongs in Minecraft, all other effects will continue working all the same.

---

## Rebinding Controls
Because most VR controllers don't have many buttons, default keybinds are kind of a pain. In most cases, Minecraft does not allow two actions to use the same keybinding. To avoid this, the mainhand throw/catch keys and throw stack/modifier keys don't set *any* default keybinding and instead use whatever key is set to attack/destroy and place/use respectively.

**(Vivecraft)** To rebind, open up SteamVR's binding menu for Vivecraft, go to the modded tab, and bind the desired VTE inputs to whatever your heart desires. This **will not** work right away. *Then* you need to go to Minecraft's controls menu -> keybinds -> scroll towards the bottom, and pick a random keyboard key you don't use for that input. Once that is set in Minecraft's menu, your controller binding should be working! 

This second step is necessary so that VTE can check that the bound key has changed and not to use the hardcoded defaults anymore. This is because VTE can't see SteamVR's bindings. 

**(Visor)** Rebinding in Visor is similar. Minecraft's controls menu -> keybinds -> scroll towards the bottom, and pick a random keyboard key you don't use for the input you want to rebind. Then go to Visor's controls setting, create a new binding, then choose the VR controller key you want to use and the keyboard key you want it to simulate, pick the key you bound the VTE input to in MC keybinds, and viola, your binding should be operational! 

---

## Conflicting Items
Several vanilla items are incompatible with VTE due to how they are used. An easy example is the bow. In Vivecraft, you use the grip or trigger to pull the string and launch the arrow. If VTE allowed throwing bows willy nilly, there would be an exhaustive amount of reports about how players are accidentally throwing bows into spiders' heads, not firing arrows. Other items include the crossbow, which technically works as is but there is talk of roomscale features being added to it in the future, in which case that would not work anymore. Plus I doubt someone wants to send their ranged weapon flying *as* the ranged weapon. 

However, in the spirit of the mod, it is possible (with default settings) to throw these disabled items. You need to be crouched (or in Vivecraft/Visor crouch mode), then hold the **place/use keybind**, and then with the throw the item should throw like any other non-disabled item. An extra step, but it's just to make sure. 

The current (as of 1.3.0) list of conflicting items:
```
Vanilla Items {
   minecraft:bow
   minecraft:crossbow
}

Modded Items {
   vivecraft.item.climbclaws (Vivecraft's Climbing Claws)
   vivecraft.item.jumpboots (Vivecraft's Jump Boots)
}
```
*Brackets just because I think they work well here. Also been staring at too many .json configs*

In the Mod Compats menu inside of Extras, the override can be toggled so that it is flat-out impossible to throw disabled items if it becomes a problem. Currently there is no way to add items to the disabled list but that may change in the future. If a player finds a conflicting item that has not yet been disabled, please let Halfstorm know in #support [Discord](https://discord.gg/7uttzPbTGq) so that I may fix it.

---

## ImmersiveMC Compatibility
By default, all vanilla projectiles that are "thrown" (splash potions, ender pearls, snowballs, etc) are ignored by the mod, since otherwise it conflicts with ImmersiveMC's vanilla projectile throwing system. Toggling off "ImmersiveMC Throwables" in the Compat Toggles screen under Extras... without disabling the throwing immersive in ImmersiveMC's settings will cause some very strange behaviors. When the toggle is set to "OFF", all projectiles listed in the Throwable Projectiles menu will be enabled, even if previously they were disabled from the ImmersiveMC compatibility. For the best throwing experience, I recommend disabling ImmersiveMC's throwing immersive and turning off the compatibility in the Mod Compat settings. This allows the rest of the mod's features to work even for those items, being able to choose whether to "use" the item or to throw the item form of it for your lava bin or your friend falling into the void. 

**While I recommend using my mod's throwing system over ImmersiveMC's, an inherent issue/feature of VTE's system is that it is purposely made to be generic to accompany all kinds of vanilla and modded projectiles. Whereas ImmersiveMC is able to tailor the throwing system for each item separately. However in practice, the only projectile I have issues with is the trident because of it's charging mechanism. If this is important to you, I recommend using ImmersiveMC's throwing system.**