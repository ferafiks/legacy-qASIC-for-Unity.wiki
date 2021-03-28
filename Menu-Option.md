Menu Option is an abstract class that is used for assigning values from the in game menu to options. In qASIC you already have: slider, toggle and dropdown (you need to interfere from the OptionsDropdown to create a dropdown). You can create your own by creating a new script, while interfering from MenuOption.

###  Parameters:
* NameText - text that should display current value. This is optional.
* OptionLabelName - text that should be displayed before the value. This is optional.
* OptionName - name of the options to change.
* Save - if the value should be saved.

### Properties:
* IsActive {get; set; } - if the script should not ignore value changing.

### Abstract functions:
* LoadOption() - called on start. This is where the value of the object should be assigned (fe. this is where you should set the value of the slider). Template: `public override void LoadOption() { if (!OptionsController.TryGetUserSetting(OptionName, out string optionValue) || !bool.TryParse(optionValue, out bool value) || _toggle == null) { IsActive = true; return; } _toggle.isOn = value; IsActive = true; }`

### Virtual functions:
* GetPropertyName(object property) - returns the name of the object. Override this, if you would like to change the naming.

### Functions:
* SetValue(object value, bool log) - Sets value of the specified setting if it is active.