# Introduction
Menu Option is an abstract class that is used for assigning values from the in game menu to options. In qASIC you already have: slider, toggle and dropdown. You can create your own by creating a new script and interfering from MenuOption.

#  Parameters:
* NameText - text that should display current value. This is optional
* OptionLabelName - text that should be displayed before the value. This is optional
* OptionName - name of the options to change
* Save - if the value should be saved

# Methods:
* LoadOption() - called on start. This is where the value of the object should be assigned (fe. this is where you should set the value of the slider). Example: 
```cs
public override void LoadOption()
{
    if (!OptionsController.TryGetUserSetting(OptionName, out string optionValue) ||
        !bool.TryParse(optionValue, out bool value) || _toggle == null) return;
    _toggle.SetIsOnWithoutNotify(value);
}
```
* GetPropertyName(object property) - returns the name of the object. Override this, if you would like to change the naming
* SetValue(object value, bool log) - Sets value of the specified setting if it is active