**You must start a new game when you install Requiem. The changes made by this mod are too complicated to be applied to existing savegames. Requiem will refuse to start in existing savegames.**

Requiem makes some significant changes to the game. Some of these changes are applied using external tooling to both Requiem and third party mods in your setup. You therefore need to generate a patch plugin for your personal load-order as part of the installation process. This patch plugin is created by the _Reqtificator_ and is called `Requiem for the Indifferent.esp`.

# Requirements

In addition to Requiem itself (available at [NexusMods](https://www.nexusmods.com/skyrimspecialedition/mods/60888)), you will need the following dependencies as well:

* Skyrim Special Edition v1.6.1170 (Steam release) or v1.6.1179 (GOG release)
* [Skyrim Script Extender](http://skse.silverlock.org/)
* [SkyUI](https://www.nexusmods.com/skyrimspecialedition/mods/12604)
* [Unofficial Skyrim Special Edition Patch](https://www.nexusmods.com/skyrimspecialedition/mods/266)

Furthermore, the following SKSE plugins are highly recommended. These are important fixes for Skyrim bugs that significantly affect Requiem gameplay.

* [Bug Fixes SSE](https://www.nexusmods.com/skyrimspecialedition/mods/33261)
* [Dual Casting Fix](https://www.nexusmods.com/skyrimspecialedition/mods/92454)
* [SSE Engine Fixes](https://www.nexusmods.com/skyrimspecialedition/mods/17230)
* [Scrambled Bugs](https://www.nexusmods.com/skyrimspecialedition/mods/43532) - You need to enable the following patches by editing `Data/SKSE/Plugins/ScrambledBugs.json`:
    * Perk Entry Points: Apply Multiple Spells
    * Power Attack Stamina
    * Soul Gems: Black
* [Script Effect Archetype Crash Fix (Scrambled Bugs)](https://www.nexusmods.com/skyrimspecialedition/mods/43532)
* [Vendor Respawn Fix (Scrambled Bugs)](https://www.nexusmods.com/skyrimspecialedition/mods/43532)

# Installation Process

1. Go to the downloads tab in Mod Organizer and double-click on the file to start the installation. ![install MO - download](https://user-images.githubusercontent.com/25909324/176745462-ea68abd9-3fe0-4149-8358-8cb65e340499.png)
1. Follow the instructions in the installer and choose the options you want to install.
1. Activate the mod in MO's mod list. ![install MO - activate mod](https://user-images.githubusercontent.com/25909324/176746038-8f0927c0-cea5-4ece-9b9f-3db39ff0acf7.png)
1. Activate the plugin `Requiem.esp` in your plugin list. ![install MO - activate plugin](https://user-images.githubusercontent.com/25909324/176746164-4a111452-9f7c-4250-96e7-abc54bc221ba.png)
1. Go to MO's executable configuration menu and create a new executable with the these settings:  
Name: `Reqtificator`  
Binary: `C:\WINDOWS\system32\cmd.exe`  
Start In: `<path to the data folder in your skyrim installation>`  
Arguments: `/K Reqtificator.bat`  
![install MO - executable config](https://user-images.githubusercontent.com/25909324/176747047-db07a98e-2eaf-4228-a985-4d024d757718.png)
1. After creating the new executable, select it from your executable list and run it. ![install MO - run reqtificator](https://user-images.githubusercontent.com/25909324/176747182-eb16d2ad-051c-4818-b1c4-012fb7416dab.png)
1. Choose the options you want in the Reqtificator's main menu and then start the patch creation. ![install MO - reqtificator options](https://user-images.githubusercontent.com/25909324/176747343-aa78ce89-3c23-40a9-855b-e42e762b12b6.png)
1. Enable the generated `Requiem for the Indifferent.esp` in your plugin list. ![install MO - activate plugin](https://user-images.githubusercontent.com/25909324/176747439-dc9d776a-2b61-4f21-8e68-b3ada3585564.png)
1. Start Skyrim and enjoy Requiem!

The content of the `Requiem for the Indifferent.esp` depends strongly on your load order. You need to recreate this patch by running the Reqtificator again whenever you add, remove, update or reorder any plugins.