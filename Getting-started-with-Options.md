# Introduction
Settings menus in unity are one of the most messy parts of every game. A giant list of random methods isn't the cleanest solution. In qASIC you can use the Options System for simple and quick settings in your game. Instead of the aforementioned giant list, qASIC uses a reflection based tag system. You can easily add a component to a toggle and assign a setting. There are some built in options like fullscreen, or resolution, but you can also add your own settings, or your own Menu scripts depending on your game. Even without a menu, you can use the `changeoption` command in the console.

# Setup
Before adding your own settings or menus, to ensure performance please add OptionsLoad to the scene. You can create it from `GameObject/qASIC/Options Load`

# Adding options to your menu
To change settings you need to attach a [MenuOption](https://github.com/DockFrankenstein/qASIC/wiki/Menu-Option) of your respected interactable and assign the tag of the target setting. You can also [write your own MenuOptions](https://github.com/DockFrankenstein/qASIC/wiki/Menu-Option) depending on your use case.

# Creating your own settings
To create your own setting, create a method with the OptionsSetting attribute. For more information visit [Creating your own setting](https://github.com/DockFrankenstein/qASIC/wiki/Creating-your-own-setting)