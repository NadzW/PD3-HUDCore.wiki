# WBP_***_Playing

The playing widget is a recreation of the base game WBP_UI_Widget_PlayingHUD widget.

<img width="853" height="323" alt="uP0QxF41kJ" src="https://github.com/user-attachments/assets/54be7222-911f-479a-9c47-d91f3bccdc3d" />


## Parent Class
`SBZHUDPlayingWidget`

## Defaults
* Widget Local Player Status [REQUIRED] - User widget of type `PD3HUDPlayerStatusWidget` or a child of

## Recommended User widgets to include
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