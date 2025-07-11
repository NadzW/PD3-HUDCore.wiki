# **Quick Start**
This guide walks you through setting up the template project using Unreal Engine 4.27 and the HUDCore framework.

## **1. Clone the Project**
* Clone the HUDCore project from GitHub.
* Ensure you have Unreal Engine 4.27 installed from the EGS Launcher and it's prerequisites. https://dev.epicgames.com/documentation/en-us/unreal-engine/installing-unreal-engine?application_version=4.27 
* Open the PAYDAY3.uproject file. (If you get an error about the "AssetDumper" or "AssetGenerator" Plugins, you can simply delete them from the Plugins folder as you will most likely not need them. If the project still fails to open, make sure you have the [UE4.27 Prerequisites](https://dev.epicgames.com/documentation/en-us/unreal-engine/setting-up-visual-studio-for-unreal-engine?application_version=4.27) and [attempt to build the project from the solution.](https://www.youtube.com/watch?v=6mFhtvdYQWI))

## **2. UAM / TEMPO Configuration**
* Navigate to `Content/Mods/_NadzMods/HUDCore/EditorWidgets` in the content browser, right click on both widgets and run them. This should open two useful widgets. One for easily packaging your HUD into a mod and one for easily renaming the template assets.
The helper widget is based off of the [Unreal Auto Mod Plugin](https://github.com/Mythical-Github/UnrealAutoModInEditor) so follow the steps in this [guide](https://github.com/Tempo-Organization/tempo-cli) to properly configure your settings. 
   * Make sure you have `"launch_type": "steam",` set instead of `"launch_type": "exe",` or PAYDAY3 will crash once the game loads from this plugin.
   * Make sure your `manually_specified_assets` matches this so that only your modded HUD assets are included in your mod .pak
`
"manually_specified_assets": {
        "asset_paths": [""],
        "tree_paths": ["Content/Mods/HUDs/"]
      }
`

## **3.Rename HUD Assets**
* Use the Renamer Editor Utility Widget to rename the HUD template assets:
   * In the content browser, search for `TemplateHUD` and select all assets that show up. These should now be listed in the renamer utility widget.
   * In the Text To Replace box, enter `TemplateHUD`.
   * In the Target Text box, enter your custom HUDs name (E.G. MyCustomHUD)
   * Click the Rename button and wait for it to batch rename all the assets
* Rename the `TemplateHUD` folder in `/Content/Mods/HUDs` to your custom HUDs name
* Open the DA asset in `/Content/Mods/HUDs/Data` and update the following fields:
   * Unique Name = Your Custom HUDs name (This should always remain the same. Changing it between updates will cause your saved settings to reset)
   * Display Name = The display text that will show up in the settings 

## **4. Customize Your HUD Widgets**
It is recommended that you already know the basics of UMG before making your customisations. 
* Open and edit any of the provided template widgets in /HUDs to:
   * Change visuals
   * Add new widgets
* Save your changes.

## **5. Package and Install the Mod**
Once everything is renamed, configured and you have made your HUD modifications:
* Open the Helper Utility Widget.
* Click the `Package Mod and Play` button.
   * This will:
      * Cook the assets
      * Package the mod
      * Install it into your Payday 3 mods directory
      * Launch the game for immediate testing