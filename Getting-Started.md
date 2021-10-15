# Installing BasicMod

First, make sure you have **BasicMod** and **BepInEx** installed to Potion Craft. When you do, you will want to set it as a dependency in your Mod’s C# project. You can either set it directly to the installed mod in your Potion Craft, or copy the BasicMod.dll into your usual assembly folder.

Now we need to let BepInEx know our mod depends on BasicMod. This is done by adding this line: `[BepInDependency("potioncraft.basicmod")]` under where we declare the class as a BepInEx plug-in.

    using BepInEx;
    using System;

    namespace TutorialMod
    {

         [BepInPlugin(pluginGuid, pluginName, pluginVersion)]
         [BepInDependency("potioncraft.basicmod")]
         public class TutorialMod : BaseUnityPlugin
         {
             public const string pluginGuid = "potioncraft.hxp.tutorialmod";
             public const string pluginName = "A BasicMod Tutorial";
             public const string pluginVersion = "0.0.1";
         }

     }