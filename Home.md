# Yu-Gi-Oh! Master Duel Modding homepage!

This Guide will go through the process of creating mods for Yu-Gi-Oh! Master Duel. Currently tested mods are music/sound changes, texture changes and mesh changes. Not tested for anything else yet.

On the right side of this wiki page, you can navigate through all the modding sections.

**I will not take any responsibility if someone uses this guide for nefarious purposes like cheating or gaining advantage over others. Just keep in mind that if you have this kind of intention, I would like to kindly ask you to leave, because you may be ruining the modding scene for this game (Konami might update the game so it will check for modified files on every startup, then bye bye modding).**

---

Guide maintained by these people: [SethPDA](https://discord.com/users/SethPDA#1193)

Guide last updated: **2021-Feb-06**

Works with Game Version:  **1.0.1**

Tested on following platforms: **Steam**

---

## Required tools:

**Asset Studio** *v0.16.21* (https://github.com/Perfare/AssetStudio)

**Unity Assets Advanced Editor** *v1.2 - called Second Release* or the latest *Build* (https://github.com/Igor55x/UAAE)

**Unity Engine 2020.3.18f1** (currently, this is the Unity version of which the game is built with. It may be required in the future to update Unity in order to meet the version of the game's Unity version). (https://unity3d.com/get-unity/download?thank-you=update&download_nid=65149&os=Win)

---

### First things first. ###

So the Steam version of the game is structured as follows: 
```
\Yu-Gi-Oh!  Master Duel\LocalData
\Yu-Gi-Oh!  Master Duel\LocalSave
\Yu-Gi-Oh!  Master Duel\masterduel_Data
```
The `masterduel_Data` folder contains music, graphics and code related to the title screen of the game. This sorta works like a launcher for the game (especially on the mobile version). All the cards and other graphics, music, core gameplay is located in `LocalData`. This is what you need to work with. This is also the folder which gets updated when the game tells you that it needs to download some files. If Steam tells you it has an update, it most likely will update the `masterduel_Data` folder. But for this tutorial, let's concentrate on `LocalData` folder.