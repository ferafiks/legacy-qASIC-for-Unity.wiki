This script is used for controlling a value using a toggle in the settings menu of your game.

### Parameters:
* NameText - text that should display current value. This is optional.
* OptionLabelName - text that should be displayed before the value. This is optional.
* OptionName - name of the options to change.
* Save - if the value should be saved.
* InvertEvent - if the passed value of the event should be inverted.
* OnValueChanged - UnityEvent that is triggered whenever the value is changed (fe. SetActive framerate limit slider when vsync is on)

### Usage:
Attach the script to the same GameObject as the targeted toggle. Then add SetValue(bool state) to the OnValueChanged UnityEvent on the toggle.