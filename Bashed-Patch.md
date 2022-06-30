A Bashed Patch can be used with Requiem, but some options require special attention as described below.

The resulting Bashed Patch should be loaded before `Requiem for the Indifferent.esp` so that its content gets patched.

### Leveled List

This option must remain disabled because it will reintroduce leveled content into Requiem. Instead, you should use custom compatibility patches for mods that add new equipment and encounters to Skyrim. You can enable _Merge Leveled Characters_ and _Merge Leveled Items_ in the Reqtificator settings to have the Reqtificator merge leveled list changes from plugins that depend on Requiem. The generated `Requiem for the Indifferent.esp` is therefore a replacement for the Leveled List option of a Bashed Patch, but includes no leveled content.

### Import ...

Requiem is tagged with the necessary bash-tags to support these options. However, all compatibility patches and addons that depend on Requiem must also be properly tagged or the Bashed Patch may revert changes from these plugins. Thus, we recommend caution when enabling such options unless you are certain your plugins are tagged. The following types are not imported by Requiem and therefore safe to enable:
* Actors: AI Packages
* Cells
* Graphics
* Object Bounds
* Sounds

### Tweak ...

You may find that some of these tweaks are already contained in Requiem or significantly alter your Requiem experience.

### Merge Patches
The scope of what a Bashed Patch considers mergeable is so narrow that this option is safe to enable even though we generally advise against merging Requiem patches.