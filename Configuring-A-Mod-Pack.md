# Index
- [Intro](#Intro)
- [Settings](#Settings)
  - [Volatile Mods](#Volatile-Mods)
    - [Restoring Game Files via Steam](#Restoring-Game-Files-via-Steam)
- [Conflicts](#Conflicts)
- [Metadata](#Metadata)

## Intro
Once you have a Mod Pack imported, you'll want to change its settings and most importantly, enable it for installation.

Continuing from the last page on [Mod Importing](https://github.com/Relink-Mod-Manager/Relink-Mod-Manager/wiki/Mod-Importing) where we're using **Mute Sierokarte and Parrot** as our example Mod, let's look at the **Mod Details** panel.

The top center of the panel puts the **Mod Name** on full display, with the author of the mod just below it. The right side shows the **Mod Version** number, and if the **Mod Author** includes it, a button to visit the website the Mod came from.

Below that, there are three main tabs of importance. [**Settings**](#Settings), [**Conflicts**](#Conflicts), and [**Metadata**](#Metadata). Additional tabs may appear under certain circumstances such as **Description** which will display if a Mod contains a very long or multiline description about what it is.

## Settings
The first line of the **Settings** tab is often a description of what the Mod is. Below that however is what we're more interested in, the actual settings of the Mod itself.

First up, we have the `Enabled` checkbox. This works as you might guess, if you check the box the Mod will become enabled and will be installed when **Install Mods** is clicked. If it's unchecked, the Mod is disabled and it's almost as if it wasn't there!

Just to the right of that we see `Priority`. This numeric setting controls the order of which Mods will be installed. A Mod with a **higher Priority** will be installed before a Mod with a **lower Priority**. This is important for when needing to sort out **Conflicts** between two or more enabled Mods. In general, leaving this at the default of `0` is perfectly acceptable. When multiple Mods have the same Priority the Mod Manager will install them based on the order they appear in the **Imported Mods** list.

![image](https://github.com/Relink-Mod-Manager/Relink-Mod-Manager/assets/6924950/a0f8ab86-29f0-4905-afd8-1bedf2e7cc20)

> [!NOTE]
> Jump to our section on [dealing with Mod Conflicts](#Conflicts) if you need to sort those out.

Now, if we look a bit further down we'll see the section unique to each Mod Pack. If a Mod supports options, such as toggling a feature on or off, using an alternate appearance/variant, etc. this is where they will appear. The exact formatting of this section is up to the **Mod Author** to decide when they're creating their Mod Pack to distribute.

In our example case, we see the Mod Author has created a Multi-Select Group named "Core Files" and gave it two options for us, `English` and `Japanese`. Since this Group was setup for Multi-Select, we can choose to check the box for each of the options and control if we end up installing either whatever the English or Japanese options do, or both at once.

If we hover over an option, this **Mod Author** was kind and set a description for them telling us exactly what they do. And as expected, checking the English option will mute the English voice overs of Sierokarte and Parrot. And of course the Japanese option only then mutes the Japanese voice overs.

![image](https://github.com/Relink-Mod-Manager/Relink-Mod-Manager/assets/6924950/2ed74e5e-2f6c-4518-b85d-c53c4053d9d9)

Now that we know what the options do, we're going to be playing in English today so we'll turn off the Japanese option and finally Enable the Mod.

> [!NOTE]
> While we are changing an option before enabling the Mod, that is not required. You are free to change the overall Mod enabled status or the Mod Options in whatever order you'd like! Ultimately, no changes will be applied until you click the [**Install Mods**](https://github.com/Relink-Mod-Manager/Relink-Mod-Manager/wiki/Install-and-Uninstall-Mods#installing) button at the top.

### Volatile Mods
Once we've enabled this example Mod, something else popped up! A Warning!? When a Mod Pack has an option enabled in it that results in changing a file that exists in either the `/data/Sound/` or `/data/UI/` directory of the game install, this is considered to be what we call a **Volatile Mod**. While these Mods are completely fine to use, they do require slightly extra care when it comes to their file changes. If we just blindly installed the Mod and replaced our game files, we would have no way to get them back. This is because the game does not store a number of Sound and UI related files in the standard Data Packs. Instead, it keeps them as loose files sitting in these directories.

![image](https://github.com/Relink-Mod-Manager/Relink-Mod-Manager/assets/6924950/bf132f8a-aefc-4158-a916-a1fcc311573d)

Thankfully, **Relink Mod Manager** takes care of this for you. If you install a **Volatile Mod**, the original game files in the above folders will be automatically backed up for you and placed into a new directory in your game install named `data_volatile_backups`. Once you uninstall the Mod which replaced these files, they will be automatically restored back into your game install as if nothing ever happened. However, things don't always go as planned. In the event you run into an issue with the restoration process, you will be informed of what went wrong and _potentially_ need to solve it manually.

Manually solving an error here is not as scary as it might first sound. Depending on the issue, you can go into your game install directory and just move the files from `data_volatile_backups` back into your `data` folder and be done. If however that does not solve the issue, you will need to use **Steam** and restore your files that way.

#### Restoring Game Files via Steam
1. In **Steam**, select **Granblue Fantasy: Relink**.
2. Right click it and open **Properties**.
3. Go to the **Installed Files** tab.
4. Click on **Verify integrity of game files**.
5. Allow the process to finish and then your game is back to normal!

## Conflicts
Within the **Conflicts** tab, you won't find much initially. In many cases you will be using Mod Packs that don't change the same files as each other. But every now and then you'll come across two Mods that you want to use and they happen to replace one or more the same files. When you come across these situations the most ideal outcome is that each Mod provides you with options to turn on or off a feature that results in it replacing the same file as another Mod. But that won't always be the case due to what the purpose of a Mod is.

When there are active **Mod Conflicts**, each Mod with a Conflict will be **colored Yellow** in the **Imported Mods** list to help clearly identify which Mods need their Conflicts resolved.

![image](https://github.com/Relink-Mod-Manager/Relink-Mod-Manager/assets/6924950/1a995708-564c-44d5-bf69-5dc4eb88fe7c)

> [!NOTE]
> The first Mod shown is always the currently selected Mod and is colored light blue to help indicate that. It will always be shown even when there are no Conflicts with other Mods.

For example, you might use a Mod that changes Katalina's model to remove her cape and change her armor color. But you also want to use another Mod that changes just her armor color to something different. If the first Mod does not provide an option to toggle off the armor color texture change, you will have encountered a **Mod Conflict** and need to resolve it.

Resolving these comes down to changing the **Mod Priority** which the Conflicts tab shows you the Mod Name and Mod Priority of all active conflicts. In order to achieve the above example's desired result, the second mod that only changes the armor color should be given a **Higher Priority** than the Mod that changes the model and armor color texture. Once that change is done, the Conflict is resolved!



## Metadata
When viewing the **Metadata** tab, we get the chance to see where the Mod Pack has been stored on the machine in addition to exactly how the Mod Pack is setup and the files included in it. This can be a great way to see and understand what files each option is changing under the hood and for **Mod Authors**, the ability to help debug potential issues with their Mod Packs.

![image](https://github.com/Relink-Mod-Manager/Relink-Mod-Manager/assets/6924950/026761a4-2e02-4c3d-97df-bf51fd12b5d4)

