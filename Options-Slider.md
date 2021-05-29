# Introduction
This script is used for controlling a setting using a slider. Just attach it to a slider and change the tag.

# Properties:
* NameText - text that should display current value. This is optional.
* OptionLabelName - text that should be displayed before the value. This is optional.
* OptionName - name of the options to change.
* Save - if the value should be saved.

# Usage:
Attach the script to a slider. Add PreviewValue to the OnValueChanged UnityEvent on the slider. Then add SetValue() to the PointerUp UnityEvent in the Event Trigger to ensure, that any changes will be saved and logged to the console.