This page outlines common issues users may encounter and provides solutions or workarounds. If your problem isn’t listed here, please open an issue or contact support.

# **Before You Start**
Before troubleshooting, ensure the following:
* You are using the latest version of the project.
* You have followed all setup instructions correctly.

# **Common Issues**

## **Crashing on heist start**
Description:
After packaging your mod, you now crash on heist start.

### Symptoms:
* As soon as the heist intro finishes, the game crashes to the UE4 Error report screen

### Possible Causes:
* Missing defaults in one of your widgets.
<img width="439" height="465" alt="Untitled-1" src="https://github.com/user-attachments/assets/64f5bddf-ed6a-4a84-bbe6-f38286ba370c" />

### Solutions:
* Most widgets have default variables that need to be set as the parent classes require them on construct/initialization. 
Either name the widget you want to set to the default the same name as the variable or set the variable in the OnInitialize Event.
<img width="668" height="187" alt="image" src="https://github.com/user-attachments/assets/9a528d54-59ac-4e90-ad38-3046f7de3a70" />
