# Introduction
Options Controller is responsible for loading, saving and changing options. By using [Menu Options](https://github.com/DockFrankenstein/qASIC/wiki/Menu-Option) you can create a settings menu very quickly.

# How to reduce lag
You need to add [OptionsLoad](https://github.com/DockFrankenstein/qASIC/wiki/Options-Load) script into your scene, where you can customize the save location and template for it. This script will also load all attributes on awake, which will reduce the lag when the game is running.

# Methods:
* TryGetUserSetting - returns true if the key exists in the loaded config
* Save - saves user preferences to the specified path in the OptionsLoad script
* LoadSettings - finds every OptionsSetting attribute and converts them to a list. This causes major lag, so please do it at the start
* ChangeOptions - changes specified option