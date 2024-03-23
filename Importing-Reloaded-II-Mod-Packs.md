# Index

- [Intro](#Intro)
- [Preparing Original Reloaded II Mod Pack](#Preparing-Original-Reloaded-II-Mod-Pack)
- [Importing The Mod](#Importing-The-Mod)
  - [Additional Details](#Additional-Details)

## Intro
In order to prevent needing to [manually convert](https://github.com/Zetas-Workshop/Relink-Mod-Manager/wiki/Converting-Mod-Pack-To-Relink-Mod-Manager-Format) every existing **Reloaded II Mod Pack** prior to using it in **Relink Mod Manager**, you can choose to just directly import it in. This does come with the trade-off that you won't have a set of nice configuration options to only enable part of the mod. If you want that functionality you will still want to go through the [converting Mod](https://github.com/Zetas-Workshop/Relink-Mod-Manager/wiki/Converting-Mod-Pack-To-Relink-Mod-Manager-Format) process (it's pretty quick!).

> [!IMPORTANT]
> This page is specifically only for importing **Reloaded II Mods**, if you have a Mod Pack already made for **Relink Mod Manager** please follow the normal [importing Mods guide](https://github.com/Zetas-Workshop/Relink-Mod-Manager/wiki/Mod-Importing)!

> [!WARNING]
> If you are moving over from **Reloaded II** please disable/uninstall all of your mods within there first. Attempting to install mods from two different Mod Managers at the same time is likely to cause problems. You should not have any of the following in your game installation directory: `scripts` folder, `.asi` files, or `winmm.dll`.

## Preparing Original Reloaded II Mod Pack
Just like you are used to with **Reloaded II Mods**, extract your downloaded Mod Pack Archive file to somewhere on your PC if you haven't already. If you're looking to bring over your already used **Reloaded II Mods**, your existing Reloaded II `Mods` folder will work as-is and you can move onto the next step!

## Importing The Mod
If you are already familiar with [importing mods](https://github.com/Zetas-Workshop/Relink-Mod-Manager/wiki/Mod-Importing) in **Relink Mod Manager**, this next step will look near identical to your normal flow.

1. Click the **Import Mods** button in the bottom left of the **Imported Mods** panel.
2. When the file selector appears, change the **File Type** dropdown in the bottom right to `Reloaded II JSON Files`

![image](https://github.com/Zetas-Workshop/Relink-Mod-Manager/assets/6924950/404f63b5-d05a-48f6-abeb-fb691372f419)

3. Navigate to your **_extracted_** **Reloaded II Mod** folder.
   - Typically this will be another folder inside of `%USERPROFILE%\Desktop\Reloaded-II\Mods`
     - Ex: `%USERPROFILE%\Desktop\Reloaded-II\Mods\gbfrelink.audio.mute_parrot`
4. Select the `ModConfig.json` file.

![image](https://github.com/Zetas-Workshop/Relink-Mod-Manager/assets/6924950/9e212964-514b-460a-ad6c-f07a049d475e)

5. Wait for the import process to complete.

Once the process completes, your **Reloaded II Mod** will now have been imported into **Relink Mod Manager**!

### Additional Details
To support importing **Reloaded II Mods**, the **Relink Mod Manager** will _temporarily_ copy them into a sub-folder named `ReloadedUpgrades` in your **Mod Archive Storage**. This is done so the **Relink Mod Manager** can automatically create a brand new Mod Pack ZIP Archive based on the original files that gets imported and copied into your **Mod Archive Storage** once it's complete.

Mods imported via this method will have a note (`[Auto-Upgraded Reloaded II Mod]`) added to the start of the Mod's description indicating it was automatically upgraded to a proper **Relink Mod Manager** Mod Pack.

![image](https://github.com/Zetas-Workshop/Relink-Mod-Manager/assets/6924950/2f112d76-5085-45f5-91ab-5154f1671dda)


Afterwards, you are free to delete your original extracted **Reloaded II Mod** if you wish. The new ZIP Archive in your Relink **Mod Archive Storage** is what will be used going forward. It can even be used for distribution to other users. However, it is very strongly recommended that you follow the guide on how to [manually convert a Reloaded II Mod](https://github.com/Zetas-Workshop/Relink-Mod-Manager/wiki/Converting-Mod-Pack-To-Relink-Mod-Manager-Format) over to **Relink Mod Manager's Mod Pack** format to enable more options for your Mod users! It's not that much more work, really!
