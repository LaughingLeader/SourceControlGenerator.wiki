SCG comes with Divinity: Original Sin 2 Classic and Definitive Edition modules, which allows SCG to detect DOS2/DOS2DE mods for backing up and creating git repositories (with junctions!).

# Current Features:

### Managed Projects List

* Once the DOS2 data path is set, new and existing mod projects can be added to the managed projects list.

* Managed mod projects display a variety of useful information:  
[![The managed projects view.](https://i.imgur.com/rinIQTcl.jpg## )](https://i.imgur.com/rinIQTc.png)

* Each mod project entry contains a set of shortcuts for navigating to its various folders within the DOS2 data folder:  
[![Mod folder shortcuts.](https://i.imgur.com/kjqxdzD.png)](https://i.imgur.com/kjqxdzD.png)

* Projects with a Readme have a button that opens it up within the Markdown Converter:  
[![The readme Markdown Converter shortcut.](https://i.imgur.com/fJRhRPm.png)](https://i.imgur.com/fJRhRPm.png)

* Markdown can be converted and saved to Steam Workshop BBCode, Nexus Mods BBCode, and Larian Forums UBBCode, all at once:  
[![The readme Markdown Converter shortcut.](https://i.imgur.com/pgY4Axwl.png)](https://i.imgur.com/pgY4Axw.png)

### Easy Pak Creation
No longer do you need to open up the Divinity editor individually for each mod you want to publish locally - Selected projects can be packaged with the click of a button. 

### Junctions
When creating git repositories for mod projects, junctions are created for the various mod folders within the Data folder. The following folders are junctioned by default:
* Editor/Mods/ModName_UUID
* Mods/ModName_UUID
* Projects/ModName
* Public/ModName_UUID

Junctions allow the mod to be source controlled by git, without physically moving the folders out of the data folder.