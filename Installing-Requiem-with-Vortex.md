**You must start a new game when you install Requiem. The changes made by this mod are too complicated to be applied to existing savegames. Requiem will refuse to start in existing savegames.**

Requiem makes some significant changes to the game. Some of these changes are applied using external tooling to both Requiem and third party mods in your setup. You therefore need to generate a patch plugin for your personal load-order as part of the installation process. This patch plugin is created by the _Reqtificator_ and is called `Requiem for the Indifferent.esp`.

# Requirements

In addition to Requiem itself (available at [NexusMods](https://www.nexusmods.com/skyrimspecialedition/mods/60888)), you will need the following dependencies as well:

* Skyrim Special Edition v1.6.353
* [Skyrim Script Extender](http://skse.silverlock.org/)
* [SkyUI](https://www.nexusmods.com/skyrimspecialedition/mods/12604)
* [Unofficial Skyrim Special Edition Patch](https://www.nexusmods.com/skyrimspecialedition/mods/266)
* [SSE Engine Fixes](https://www.nexusmods.com/skyrimspecialedition/mods/17230) (not required, but highly recommended)
* [Bug Fixes SSE](https://www.nexusmods.com/skyrimspecialedition/mods/33261) (not required, but highly recommended)

# Installation Process

1. Go to the downloads tab and install the mod. ![install vortex - download](https://user-images.githubusercontent.com/25909324/176751276-47fbfb4e-515f-479f-8ed2-6eb2f7cfcbaf.png)
1. Follow the instructions in the installer and choose the options you want to install.
1. Go to the mods tab and enable Requiem. ![install vortex - activate mod](https://user-images.githubusercontent.com/25909324/176751435-3f09677c-8833-4a80-89fc-cab3dc6b3bec.png)
1. Go to the plugins tab and ensure that `Requiem.esp` is enabled. ![install vortex - activate plugin](https://user-images.githubusercontent.com/25909324/176752586-318bc612-48a3-4ee8-b7a3-b6677b8310d1.png)
1. Go to the main dashboard tab and add a new tool. ![install vortex - add executable](https://user-images.githubusercontent.com/25909324/176751567-4b78b83b-d596-4dea-b3f4-5ee752eebdcd.png)
1. Create the new tool with these settings:  
Name: `Reqtificator`  
Target: `Reqtificator.bat`  
Command Line: leave blank  
Start In: `<path to the data folder in your skyrim installation>`  
![install vortex - executable config](https://user-images.githubusercontent.com/25909324/176751650-18a3ecf7-e72c-433d-84fa-5da4b06a0206.png)  
1. Launch the Reqtificator. ![install vortex - run reqtificator](https://user-images.githubusercontent.com/25909324/176751837-7f80bb44-c354-4d36-9083-94e07753e997.png)
1. Choose the options you want in the Reqtificator's main menu and then start the patch creation. ![install vortex - reqtificator options](https://user-images.githubusercontent.com/25909324/176751889-93f2af51-8dc4-4479-8e96-31bcd69dad44.png)
1. Go back to the plugins tab and enable the `Requiem for the Indifferent.esp`. ![install vortex - activate patch](https://user-images.githubusercontent.com/25909324/176752297-8d1f48c3-0c6c-4b1c-b121-eff506afdf78.png)
1. Start Skyrim and enjoy Requiem!

The content of the `Requiem for the Indifferent.esp` depends strongly on your load order. You need to recreate this patch by running the Reqtificator again whenever you add, remove, update or reorder any plugins.