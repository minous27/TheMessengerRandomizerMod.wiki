# Welcome to the TheMessengerRandomizerMod wiki!

**This is the Work-in-Progress project for The Messenger Randomizer. Initial version of the mod currently in development.**
---
### Using the Randomizer
---

Now that you are all installed and ready to play, lets take a look some of the functionality the mod provides.

#### Setup Save File for Randomizer

The early versions of the randomizer mod are not setup to do really nice and fun things for you like properly prepare the game to be in the state we intend to start a randomizer seed in. Currently you start:

* In the Tower of Time HQ (right after Linear)
* You only have climbing claws
* Some of the initial Tower of Time HQ and map collection cutscenes have already been watched
* All of the portals are open

Until we get that working, you will need to set your game to be in this state to work well with the randomizer. If you are lazy like I am then I have a not-very-fun-but-still-more-fun-then-doing-it-yourself solution for you. Along with the zip file you grabbed for the randomizer mod there should also be a text file. This file is a properly configured game save file that contains three randomizer file slots ready to go for you. All you need to do is:

1. Download the 'RandomizerSaveGame.txt' file from [the github project](https://github.com/minous27/TheMessengerRandomizerMod/blob/master/Randomizer_Save_File.txt).
    * By default that is located at _'C:\Users\youruserhere\AppData\LocalLow\Sabotage Studio\The Messenger'_.
3. Backup your original 'SaveGame.txt' file.
4. Rename the randomizer save file to 'SaveGame.txt'.


You are all done! At this point you have the mod installed and the game in an apporiate state to begin running randomizer seeds. 


#### Generate a New Randomizer Seed

**As of v0.3.0, seed logic has been implemented.**

There are two different ways to generate randomizer seeds, Basic and No Logic. 

No Logic seeds work as they always have, they have no concern of whether the seed is completable or not. They randomly place items in checks and allow players to utilize whatever means necessary to complete them.

Basic seeds utilize the randomizer logic system to generate a mapping of checks-to-items to be certain that the seed is beatable without the use of Out of Bounds or Major Glitches (i.e. Leashing). These seeds will follow the logic rules documented in the [Basic Seed Logic Diagram](https://github.com/minous27/TheMessengerRandomizerMod/wiki/Basic-Seed-Logic-Diagram).

When you are ready to kick off a brand new seed: 

1. Start up the game in whatever way you normally do. 
2. Once you are on the Main Menu, select 'Options' -> 'Third Party Mod Options'.
    * For No Logic seeds, select 'Generate Random Seed'.
    * For Basic seeds, select 'Generate Basic Seed'.
3. You will be presented with a screen asking for a save slot number.
    * Provide a number between 1-3 that corresponds to which randomizer save file you want to create a seed for.
4. Press your confirm button to continue
    * By default this is the 'Start' button on a controller or the 'Enter' key on keyboard.
5. If you are returned to the Third Party Content screen, then the seed generation completed successfully and you may now start the file of your choice and begin playing.

**Not valid as of v0.3.0**
~~NOTE ABOUT EARLY RANDOMIZER SEEDS~~ 

~~Keep in mind that there is currently **NO LOGIC** in my seed generation code. This means that it is possible, and very likely, that a seed you generate will not be beatable and will cause a softlock at some point. If you are not really interested in messing around with likely unbeatable seeds then you can provide a pre-generated seed for your game to use.~~

#### Provide a Pre-Generated Seed

 The randomizer mod provides users the ability to specify specific seeds they wish to play, setting it to a particular save file. Below are the various ways you can provide seeds to the randomizer mod:

##### Option 1

As of v0.2, I have provided a mod option in the main menu for setting a seed for a specific save file called 'Set Randomizer Seed'. 

As of v0.3, Basic seed types were introduced to the mod. When following this option, the setting of randomizer seeds currently favors beatable seeds. So when you set a seed the system first checks to see if it is a beatable one. If so it marks it as such. The downside to this, if you have a seed that was generated as a no_logic seed and then check and it is also a beatable one then it will potentially generate different mappings than expected. Something to keep in mind, if this is something important to capture I will need to handle that at the option level so please provide feedback on this as you think of it(check the [Contact Us](#contact-us) section).

If for some reason the mod option is not working for you or you wish to bypass the Basic seed setting I will detail a work-around below. 

##### Option 2 (workaround in case Option 1 fails)

Courier provides the ability for mods like this one to store information in a save file to keep track of between play sessions so that you don't *HAVE* to finish it in single sitting. We can use the mod option save file to provide pre-generated seed numbers for the game to use so we can be certain what seed we will be working with. To do this:

1. Navigate to the same directory on your machine where the game's save files are located
    * As a refresher, the default location is _'C:\Users\youruserhere\AppData\LocalLow\Sabotage Studio\The Messenger'_.
2. Open the file 'ModSave.json' in whatever text editor you wish.
3. Provide the seed number in the 'minous27RandoSeeds' Mod Option
    * Depending on how familiar you are with JSON it may not be obvious how to do this and if this is your very first setup there may actually be nothing inside the 'Options' block. The value you will need to set is a pipe "|" deliminted string of numbers that represent seeds followed by a '+' character and ending with the type of seed they are in string format. The order they are in represent which file they are for.
    * If you have nothing in your 'Options', an easy way to initially fill it is to follow the above directions to generate a new seed and then back all the way out to the main menu to allow the game to save that data into the file for you. You can also type the string in yourself if you're feeling frisky.
    * Example mod option save string: 
    ```json 
    "Options": [
        {
            "optionKey": "minous27RandoSeeds",
            "optionValue": "|5261+Basic|38957+Basic|38957+No_Logic"
        }
    ]
    ```
    * You will replace the number with seed number you desire in the position that matches which file slot you intend to play on (so the first seed number represents the seed for the first save file).
4. Save the file when you are done.

Once these steps are complete if your game is already running you may have to restart it for these changes to take effect. You are now ready to select the applicable save file and begin playing some randomizer!

#### Teleport To HQ/Ninja Village

In v0.2, a new in-game mod option was added called *Teleport to HQ* that does exactly what you think it does. This was done for two reasons. First, I really liked it. It's honestly a function I kind of wish was in the vanilla game to help speed up luls in the metroidvania part of the game. Second, this kind of functionality really helps open up possibilities in randomizers as you can now be certain you can make it back to the ToT HQ no matter what items you have, preventing some soft locks.

As of v0.2.3, I have added checks to not allow users to teleport while already in the HQ or in a Shop. This will help prevent weird issues that require a game restart. <3

Also in v0.2.3 I have added the ability to teleport to Ninja Village from the mod options menu. This should significantly improve the experience of doing the old man quest chain. **HOWEVER! You will not start with this ability!** This option will become available once you have talked with the old man for the first time and picked up the seed. Afterwards, the ability should be available to use as you please.

It is important to note that this teleport functionality can really mess with the game if used at inapporiate times or places. I'll list the ones I know below.

* During Boss fights
* During Cutscenes

#### Active Regular/Windmill Shurikens

In v0.2.3, the Windmill Shuriken was added to the list of items you could find in the wild. But...the chest isn't always accessible...so how do you switch between the two? The answer is a **NEW MOD OPTION!** Once you find the Windmill Shuriken it will automatically equip. If you wish to switch between them, a Mod Option will be available to change between regular shurikens and windmill shurikens. No more having to go back to the shop to change!

#### Checking The Game Logs

I have added quite a bit of logging into the mod to allow us to know things about the randomizer and the seed you are playing. For example, when you start the file and begin play or generate a new seed the spoiler log that shows what items are where gets printed to the games log. If you wish to view this log and see that information, you can find it in the game's install directory (the same place where the games .exe file is). The file is called 'log.txt'. 

As a reminder, my example install destination is _'drive_name:\Steam\steamapps\common\The Messenger\'_.

---
### Contact Us
---

Any feedback on the randomizer would be greatly appreciated as it will only serve to improve the mod. If you wish to provide feedback/comments/issues or just want to stay up to date on the discussions, join [The Messenger Mods discord server!](https://discord.gg/xR5V8WH) 