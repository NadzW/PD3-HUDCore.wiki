This guide explains how to register new settings (toggles, floats, colors, etc.) and use them dynamically in your HUD mod. HUDCore automatically handles load, saving, and updating settings in-game - all you need to do is register and react to them properly.

## **1. Register Your Settings**
All custom settings must be registered in your mod’s Data Asset (DA).

### How to Register:
* Open your custom HUD’s Data Asset located in /Content/Mods/HUDs/Data.
* In the Groups array, add a new element for your settings group. You can make as many groups as you need to organise your settings however you like. 
   * Give the group a UniqueID and Display Text.
* In your group element, locate the arrays:
   * ToggleSettings
   * FloatSettings
   * ColorSettings
* Add a new entry to the appropriate array:
   * Unique ID: A unique string used to reference the setting (e.g., "ShowHealthBar" or "AmmoBarOpacity").
   * Display Text: The label shown to users in HUDCore’s settings menu.
   * Default Value: The initial state/value for your setting.

_`Make sure the Unique ID is descriptive and consistent. You'll use this as the key when accessing the setting’s value.`_

## **2: Access Setting Values in Your Widgets**
Wherever you need to use a setting (e.g., in a HUD widget or blueprint):

### **Use the appropriate function:**
* `GetToggleSettingValue`
* `GetFloatSettingValue`
* `GetColorSettingValue`

These functions return the value of your setting. You can use them to control visibility, opacity, colors, or any other visual logic.

These functions require two inputs:
* Config Name
   * Use `GetCategoryNameFromModName` function with the input being your HUDs `UniqueID`
* Unique Name
   * This would be the `UniqueId` of the setting that you added to the DA.

## **3: React to Setting Changes**
To dynamically update your HUD when a setting changes:
* In your widget or blueprint that uses the setting:
   * Use `Get HUDCore` to get a reference to HUDCore.
   * From the `HUDCore` result -> Bind to the `OnSettingChanged` event.
* In your event callback:
   * Call the appropriate GetSettingValue again (toggle/float/color).
   * Refresh your visuals accordingly.

### **Example Use Case**
Let’s say you want to add a setting called "CrosshairColor" to your HUD mod called "TestHUD":

1. Add it in the ColorSettings array of you DA_TestHUD with default color = White.
2. In your crosshair widget, use GetColorSettingValue("CrosshairColor") to set the brush color.
3. `Get HUDCore` -> Bind to OnSettingChanged, and re-fetch the color setting value when triggered and set the brush color.

<img width="788" height="445" alt="ilJJ3PwsJi" src="https://github.com/user-attachments/assets/f3891754-3ab8-41b8-b859-8d7b0a9ea5f8" />
