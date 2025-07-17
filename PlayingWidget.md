# WBP_***_Playing

The main widget is a recreation of the base game WBP_SM_ActionPhase widget and acts as the main widget for your custom HUD.

<img width="853" height="323" alt="Preview of WBP_***_MAIN" src="https://github.com/user-attachments/assets/6f56d190-5e7a-40aa-ae48-ba95eea09386" />

Parent Class: `SBZActionPhaseBaseWidget`

## Defaults: 
* Widget Local Player Status [REQUIRED] - User widget of type `PD3HUDPlayerStatusWidget` or a child of

## Recommended User widgets to include:
* RetainerBox_NeededForGlitchEfffect - A retainer box that wraps around the contents of the widget so that they are affected by Techies glitch effect. _`Needs to be initialized in the event graph`_

<img width="771" height="285" alt="Preview of Retainer box being initialized" src="https://github.com/user-attachments/assets/1efb598f-d996-473a-86fb-b3b7b9847d2c" />

* [WBP_***_ActionNotification](./ActionNotificationWidget)
* [WBP_***_MaskOnNotification](./MaskOnNotificationWidget)
* [WBP_***_DefeatTimer](./DefeatTimerWidget)
* [WBP_***_EscapeCounter](./EscapeCounterWidget)
* [WBP_***_VoipWidget](./VoipWidgetWidget)
* [WBP_***_PagerWidget](./PagerWidgetWidget)
* [WBP_***_DamageIndicatorContainer](./DamageIndicatorContainerWidget)
* [WBP_***_PlayerStatus](./PlayerStatusWidget) [_`SEE DEFAULTS`_]
* [WBP_***_HitIndicators](./HitIndicatorsWidget)