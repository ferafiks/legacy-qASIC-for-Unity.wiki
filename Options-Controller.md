Options Controller is responsible for finding options, loading them, changing values and saving. It uses reflections to get every OptionsSetting attribute to change settings on the fly.

### How to reduce lag
You need to add OptionsLoad script into your scene, where you can customize the save location and template for it. This script will also load all attributes on awake, which causes lag that will not be noticible, when the game is starting. You can select LoadOnce to reduce lag even more.

### Functions:
* TryGetUserSetting(string key, out string value) - returns true if the key exists in the loaded config.
* Save() - saves user preferences to the specified path in the OptionsLoad script.
* LoadSettings() - finds every OptionsSetting attribute and converts them to a list. This causes major lag, so please do it at the start.
* ChangeOptions(string optionName, object parameter, bool log, bool save) - changes specified option.