# Index

- [Intro](#Intro)
- [Prepare Original Mod Pack](#Prepare-Original-Mod-Pack)
- [Creating A New Mod Pack](#Creating-A-New-Mod-Pack)
  - [Guided Tutorial Example](#Guided-Tutorial-Example)

## Intro
This process is mostly straight forward, however it does expect you to have knowledge on [creating a Mod Pack](https://github.com/Relink-Mod-Manager/Relink-Mod-Manager/wiki/Create-Mod-Pack) prior to following it. The process will ultimately lead into the same steps, just the initial setup of your own original mod and converting an existing one is a bit different.

## Prepare Original Mod Pack
Setup a clean workspace directory for where you will perform your Mod Pack changes. The easiest way of performing that is taking your original Mod Pack that you want to convert, and extract it's contents to a new sub-folder based on the existing file name.

In WinRAR for example that would be `Extract To "<name>"` when right clicking the ZIP file in Explorer.

![image](https://github.com/Relink-Mod-Manager/Relink-Mod-Manager/assets/6924950/29b32d1c-b781-43b5-a1c1-2e7d80f9066b)

## Creating A New Mod Pack
Now that the original Mod Pack files are extracted, it's time to begin creating a new, Relink Mod Manager, compatible Mod Pack.

1. Click **File** in the top left of the **Relink Mod Manager**.
2. Select **Create Mod Pack**.
3. Navigate into the folder created for the extraction.
4. Fill in the Mod Metadata as accurately as possible to the original Mod Pack.
   - Crediting the original **Mod Author** instead of yourself, if you did not make the original, is a great idea!
4. Select the root folder of the original Mod Pack
   - For example, if the Mod Pack had the folder structure `MyMod/GBFR/data/UI/...` you would want to select the `GBFR` folder during the **Set Directory** stage of [creating a mod pack](https://github.com/Relink-Mod-Manager/Relink-Mod-Manager/wiki/Create-Mod-Pack#selecting-files-in-mod-pack).
5. The rest of the creation steps for standard Mod Pack creation can be followed to the end to finish the conversion process.
   - When adding [**Mod File Bindings**](https://github.com/Relink-Mod-Manager/Relink-Mod-Manager/wiki/Create-Mod-Pack#adding-bindings) to a **Mod Option**, it may be easiest to use the **Add All Unreferenced Files As New Bindings** button if the original Mod had no configuration options for the user to change.

### Guided Tutorial Example
Below will be the steps taken for converting the **Reloaded II Mod Manager** Mod Pack of [**Mute Sierokarte and Parrot**](https://www.nexusmods.com/granbluefantasyrelink/mods/52) into a **Relink Mod Manager** Mod Pack version. Download a copy of the Mod and follow along!

1. Copy `gbfrelink.audio.mute_parrot-52-1-0-0-1708304619.zip` into `%USERPROFILE%\Desktop\Modding Workspace\`
2. Extract into `%USERPROFILE%\Desktop\Modding Workspace\gbfrelink.audio.mute_parrot-52-1-0-0-1708304619\`
3. Launch **Relink Mod Manager**.
4. Select **File** > **Create Mod Pack**.
5. Fill in Metadata based on values in `%USERPROFILE%\Desktop\Modding Workspace\gbfrelink.audio.mute_parrot-52-1-0-0-1708304619\gbfrelink.audio.mute_parrot\ModConfig.json`
   - `Mod Name`: `Mute Sierokarte and Parrot`
   - `Description`: `Mutes Sierokarte in ENG and JP, along with her parrot. To stop you from going insane when mass transmuting.`
   - `Author`: `Von Sapponatime`
   - `Version`: `1.0.0`
6. Click **Set Directory** and Select `%USERPROFILE%\Desktop\Modding Workspace\gbfrelink.audio.mute_parrot-52-1-0-0-1708304619\gbfrelink.audio.mute_parrot\GBFR`
7. Enter `Core Files` for **New Group Name** textbox and Click **Add New Group** button.
8. Change **Selection Type** from **Single** to **Multi**.
9. Enter `English` for **Add New Option** textbox and Click **Add New Option** button.
10. Enter `Japanese` for **Add New Option** textbox and Click **Add New Option** button.
11. Click **Edit Bindings** for `English` **Mod Option**.
12. Enter `Mutes English voice overs` for **Option Description** textbox.
13. Click **Add New Binding** button.
14. Select `data\sound\English(US)\vo_np0200_m.bnk` for **Mod File Path**.
15. Click **Copy Mod File Path Down** button to right of **Mod File Path** dropdown.
16. Click **Close** button.
17. Click **Edit Bindings** for `Japanese` **Mod Option**.
18. Enter `Mutes Japanese voice overs` for **Option Description** textbox.
19. Click **Add New Binding** button.
20. Select `data\sound\Japanese\vo_np0200_m.bnk` for **Mod File Path**.
21. Click **Copy Mod File Path Down** button to right of **Mod File Path** dropdown.
22. Click **Close** button.
23. Click **Save Mod Pack** button.
24. Back up the selected directory twice to `%USERPROFILE%\Desktop\Modding Workspace\`
25. Leave the File Name as `Mute Sierokarte and Parrot`
26. Click **OK**.

The **Mute Sierokarte and Parrot** Mod Pack has just been fully converted over to a **Relink Mod Manager** Mod Pack waiting to be imported and shared with users! It now also has support for user options to select which voices languages they specifically want it to apply to.
