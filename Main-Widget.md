# WBP_***_MAIN

The main widget is a recreation of the base game WBP_SM_ActionPhase widget and acts as the main widget for your custom HUD.

<img width="853" height="323" alt="Preview of WBP_***_MAIN" src="https://github.com/user-attachments/assets/6f56d190-5e7a-40aa-ae48-ba95eea09386" />

## Parent Class
`SBZActionPhaseBaseWidget`

## Defaults 
* Widget Playing [REQUIRED] - User widget of type `SBZHUDPlayingWidget `or a child of
* Widget Spectating [REQUIRED] - User widget of type `SBZWidgetBase` or a child of 
* Widget Shared [REQUIRED] - User widget of type `SBZWidgetBase` or a child of
* Widget Controls Reference [REQUIRED] - User widget of type `SBZControlsReferenceWidget` or a child of
* Widget Chat [REQUIRED] - User widget of type `SBZHUDChat` or a child of
* Open Chat Action Name - The action name that should be clicked to open the chat (`UI_OpenChat`)
* Open HUDOverlay Action Name - The action name that should be clicked to open the HUD Overlay (`HUDOverlay`)
* Is Chat Disabled - Whether to disable the chat or not 
* HUD Overlay Key Mapping Array - _`NOT FIGURED OUT YET / CAN BE EMPTY`_
* Chat Key Mapping Array - _`NOT FIGURED OUT YET / CAN BE EMPTY`_

## Recommended User widgets to include
* [WBP_***_Playing](./Playing-Widget) [_`SEE DEFAULTS`_]
* [WBP_***_Spectating](./Spectating-Widget) [_`SEE DEFAULTS`_]
* [WBP_***_Chat](./Chat-Widget) [_`SEE DEFAULTS`_]
* [WBP_***_ViewTargets](./ViewTargets-Widget)
* [WBP_***_ControlsReference](./ControlsReference-Widget) [_`SEE DEFAULTS`_]
* [WBP_***_Shared](./Shared-Widget) [_`SEE DEFAULTS`_] - _`Needs to be initialized in the event graph`_
<img width="990" height="731" alt="dguNdzhjtI" src="https://github.com/user-attachments/assets/1eafcb77-9c93-4241-9cb9-3c32016ea872" />
<img width="1150" height="242" alt="JRmqWeFTil" src="https://github.com/user-attachments/assets/7f96a5a7-123e-41da-a4d9-653a22cae2fc" />

