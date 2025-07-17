# **_NOT FINISHED DOCUMENTING!!!_**

# WBP_***_PlayerStatus

The Player Status widget is a recreation of the base game WBP_UI_Widget_PlayerStatusWidget widget.

<img width="853" height="323" alt="image" src="https://github.com/user-attachments/assets/98114b4f-27cb-4243-8c6a-a88debd272c5" />


## Parent Class
`PD3HUDPlayerStatusWidget`

## Defaults
* Widget Combined Health Bar [REQUIRED] - User widget of type `PD3HUDPlayerCombinedHealthWidget`or a child of
* Widget Downed Counter [REQUIRED] - User widget of type `SBZDoubleAttributeWidget` or a child of 
* Widget Primary Weapon Ammo [REQUIRED] - User widget of type `PD3WeaponStatusWidget` or a child of
* Widget Secondary Weapon Ammo [REQUIRED] - User widget of type `PD3WeaponStatusWidget` or a child of
* Widget Overkill Weapon Ammo [REQUIRED] - User widget of type `PD3WeaponStatusWidget` or a child of
* Widget Custody Timer  - User widget of type `PD3DefeatTimer` or a child of
* Text Player Name [REQUIRED] - `TextBlock`
* Widget Player Defeat State [REQUIRED] - User widget of type `PD3HUDPlayerDefeatStateWidget` or a child of
* Widget Defeat Timer [REQUIRED] - User widget of type `PD3DefeatTimer` or a child of
* Widget Carry Status [REQUIRED] - User widget of type `PD3HUDPlayerCarryWidget` or a child of
* Widget Revive [REQUIRED] - User widget of type `PD3ReviveInteractionWidget` or a child of
// * Widget Defeat Timer [REQUIRED] - User widget of type `PD3DefeatTimer` or a child of

## Recommended User widgets to include
* RetainerBox_NeededForGlitchEfffect - A retainer box that wraps around the contents of the widget so that they are affected by Techies glitch effect. _`Needs to be initialized in the event graph`_

<img width="771" height="285" alt="Preview of Retainer box being initialized" src="https://github.com/user-attachments/assets/1efb598f-d996-473a-86fb-b3b7b9847d2c" />

* [WBP_***_ObjectiveContainer](./ObjectiveContainer-Widget)
* [WBP_***_PartyWidget](./Party-Widget)
* [WBP_***_Timer](./Timer-Widget)
* [WBP_***_HeistState](./HeistState-Widget)
* [WBP_***_Overlay](./Overlay-Widget)