# Adding a Salt using BasicMod
_A cheat mod, such as [Alchemist's Best Friend](https://www.nexusmods.com/potioncraftalchemistsimulator/mods/7), is highly recommended as you follow along this tutorial, as it will let you spawn in your objects for testing._

One of the easiest things to add to the game using BasicMod is a new salt. In fact, it’s so easy, we can do it with a few lines:

    using BasicMod;
    using BasicMod.Factories;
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


             public void Awake()
             {
                 SaltFactory.onPreRegisterSaltEvent += (_, e) =>
                 {
                     ModSalt dsalt = SaltFactory.CreateSalt("Tutorial Salt");
                 };
             }

         }

     }


BasicMod uses events to make sure we load in things at the right time, without requiring Harmony patching on the users end.

`SaltFactory.onPreRegisterSaltEvent += (_, e) => { /*Insert Code here.*/};`

This line of code above, tells us that we want any code written between the two curly braces to execute just before the BasicMod SaltFactory will register Salts into the game.

`ModSalt dsalt = SaltFactory.CreateSalt("Tutorial Salt");`

This next line has the SaltFactory create a salt named “Tutorial Salt”, and then saves a reference to that salt as a variable. You should now be able to compile, install the .DLL as normal, and be able to load Tutorial Salt into the game.

# Creating custom behaviours

Now, you can pour it into the cauldron, but it won’t do much just yet. To get our salts to do anything, you have to set their `ModSalt.saltBehaviour` property. To do that, we’ll want to create our own class that extends SaltBehaviour. We’ll do this in the same file, but you may want to organise your SaltBehaviours some other way.

    public class TutorialSaltBehaviour : SaltBehaviour
        {
             public override void OnCauldronDissolve()
             {
                 
             }
         }


Your SaltBehaviour must override OnCauldronDissolve().This method is called whenever a grain of your salt would be dissolved in the cauldron. From here you can do pretty much anything you want. 

Since it’s been about 3 weeks since the Herb Lady has visited and I’ve had to spend all my gold on mushrooms and crystals, I’m going to make pouring the salt into the cauldron help fill my coffers by giving the player gold.

        public class TutorialSaltBehaviour : SaltBehaviour
        {
            public override void OnCauldronDissolve()
            {
                Managers.Player.AddGold(3);
            }
        }

From here, simply set the .saltBehaviour to a new instance of your salt behaviour. With this, our code looks like this:

    using BasicMod;
    using BasicMod.Factories;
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


            public void Awake()
            {
                SaltFactory.onPreRegisterSaltEvent += (_, e) =>
                {
                    ModSalt dsalt = SaltFactory.CreateSalt("Tutorial Salt");
                    dsalt.saltBehaviour = new TutorialSaltBehaviour();
                };
            }

            public class TutorialSaltBehaviour : SaltBehaviour
            {
                public override void OnCauldronDissolve()
                {
                    Managers.Player.AddGold(3);
                }
            }

        }

    } 

Now, if you load the game, you should find yourself suddenly beating the rat race one grain at a time! 

_Note: A salt that adds gold may not closely represent what you want to do. I encourage people to look through the base game code, and through my mod MoreSalts, to see how different salt behaviours can be implemented._

# Customising your Salt with BasicMod

So, now that you’re rich beyond belief, you may find yourself wanting to further customize the way your salt looks in game. There are a few methods and parameters you can use to do this.

    public void Awake()
        {
            SaltFactory.onPreRegisterSaltEvent += (_, e) =>
            {
                ModSalt dsalt = SaltFactory.CreateSalt("Midas Salt");
                dsalt.description = "Why waste all that money on a printer?";

                Color gold = new Color(0.83f, 0.69f, 0.22f);
                Color silver = new Color(0.75f, 0.75f, 0.75f);

                dsalt.pileBgColor = gold;
                dsalt.pileDetailsColor =silver;
                dsalt.particleBgColor = gold;
                dsalt.particleScratchesColor = silver;

                dsalt.saltBehaviour = new TutorialSaltBehaviour();

            };
        }

This code will add a description to your salt and change the colour of it's pile and particles.

The next step is giving your salt a different image for it’s box. In Assets, you should find two images named “Default Salt Box Bottom.png” and “Default Salt Box Top.png”. I recommend using them as a starting point for your graphics.

![](https://github.com/hxpmods/BasicMod/blob/main/Assets/Default%20Salt%20Box%20Bottom.png)
![](https://github.com/hxpmods/BasicMod/blob/main/Assets/Default%20Salt%20Box%20Top.png)

Once you’re happy with your design, make sure to save them as .png’s inside BepInEx/Assets. The specific file name doesn’t matter.

![](https://github.com/hxpmods/BasicMod/blob/main/TutorialAssets/Tutorial%20Salt%20Box%20Bottom.png)
![](https://github.com/hxpmods/BasicMod/blob/main/TutorialAssets/Tutorial%20Salt%20Box%20Top.png)

_Is now a good time to mention I’m looking for an artist to collaborate on MoreSalts with.._

Then, set the graphics paths for the salts to your new art like this:

`dsalt.SetGraphicsPaths("Tutorial Salt Box Bottom.png", "Tutorial Salt Box Top.png");`

When you compile and load you should find your new look Salt in the game:
![](https://github.com/hxpmods/BasicMod/blob/main/TutorialAssets/Result.png)





