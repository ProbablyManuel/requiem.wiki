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

1. Go to the mods tab and enable Requiem.
![install vortex - enable mod](https://user-images.githubusercontent.com/25909324/201466161-d9f89baf-66c0-4a02-bff7-47fb90915f72.png)
1. Go to the main dashboard tab and add a new tool.
![install vortex - add tool](https://user-images.githubusercontent.com/25909324/201466188-8f189665-7cae-498b-a207-edd3732dfbb2.png)
1. Create the new tool with these settings:  
Name: `Reqtificator`  
Target: `<path to the data folder in your skyrim installation>\Reqtificator.bat`  
Command Line: leave blank  
Start In: leave blank  
![install vortex - configure tool](https://user-images.githubusercontent.com/25909324/201466236-5a2f0778-6c5f-48a0-b7af-59b644b823ca.png)
1. Launch the Reqtificator.
![install vortex - run tool](https://user-images.githubusercontent.com/25909324/201466261-9f5aca40-bd52-46e5-b5b8-4ab0085e2401.png)
1. Choose the options you want in the Reqtificator's main menu and then start the patch creation.
![install vortex - run reqtificator](https://user-images.githubusercontent.com/25909324/201466245-3af4e8f3-23e3-4d96-a1fb-d033ef3f977c.png)
1. Go back to the plugins tab and enable the `Requiem for the Indifferent.esp`.
![install vortex - enable patch](https://user-images.githubusercontent.com/25909324/201466280-1a9ef244-1a82-40a9-a453-96147ab95f24.png)
1. Start Skyrim and enjoy Requiem!

The content of the `Requiem for the Indifferent.esp` depends strongly on your load order. You need to recreate this patch by running the Reqtificator again whenever you add, remove, update or reorder any plugins.