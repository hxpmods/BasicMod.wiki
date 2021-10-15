# Adding a Salt using BasicMod
_A cheat mod, such as [Alchemist's Best Friend](https://www.nexusmods.com/potioncraftalchemistsimulator/mods/7), is highly recommended as you follow along this tutorial, as it will let you spawn in your objects for testing._

One of the easiest things to add to the game using BasicMod is a new salt. In fact, it’s so easy, we can do it with a few lines:

> using BasicMod;
> using BasicMod.Factories;
> using BepInEx;
> using System;

> namespace TutorialMod
> {

>     [BepInPlugin(pluginGuid, pluginName, pluginVersion)]
>     [BepInDependency("potioncraft.basicmod")]
>     public class TutorialMod : BaseUnityPlugin
>     {
>         public const string pluginGuid = "potioncraft.hxp.tutorialmod";
>         public const string pluginName = "A BasicMod Tutorial";
>         public const string pluginVersion = "0.0.1";


>         public void Awake()
>         {
>             SaltFactory.onPreRegisterSaltEvent += (_, e) =>
>             {
>                 ModSalt dsalt = SaltFactory.CreateSalt("Tutorial Salt");
>             };
>         }

>     }

> }


BasicMod uses events to make sure we load in things at the right time, without requiring Harmony patching on the users end.

`SaltFactory.onPreRegisterSaltEvent += (_, e) => { /*Insert Code here.*/};`

This line of code above, tells us that we want any code written between the two curly braces to execute just before the BasicMod SaltFactory will register Salts into the game.

`ModSalt dsalt = SaltFactory.CreateSalt("Tutorial Salt");`

This next line has the SaltFactory create a salt named “Tutorial Salt”, and then saves a reference to that salt as a variable. You should now be able to compile, install the .DLL as normal, and be able to load Tutorial Salt into the game.



