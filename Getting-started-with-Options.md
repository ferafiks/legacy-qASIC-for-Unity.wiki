# Introduction
Settings menus in unity are one of the most messy parts of every game. A giant list of random functions isn't the cleanest solution. In qASIC you can use the Options System for simple and quick settings in your game. Instead of the aforementioned giant list, qASIC uses a reflection based tag system. You can easily add a component to a toggle and assign a setting. There are some built in options like fullscreen, or resolution. You can add your own settings, or your own Menu scripts depending on your game. Even without a menu, you can use `changeoption` in the console.

# Setup
Before adding your own settings or menus to ensure performance, please add an OptionsLoad component to the scene. Getting every method takes a while, so to ensure the best experience OptionsLoad loads it at awake. You can attach it anywhere, or create it from `GameObject/qASIC/Options Load`

# Adding options to your menu
To change settings in qASIC all you need to do is add a MenuOption component and assign a tag. There are specific MenuOption scripts for different selectables. Fe. for toggles use [Options Toggle](https://github.com/DockFrankenstein/qASIC/wiki/Options-Toggle) and for sliders use [Options Slider](https://github.com/DockFrankenstein/qASIC/wiki/Options-Slider). You can also [write your own MenuOptions](https://github.com/DockFrankenstein/qASIC/wiki/Menu-Option) depending on your use case.

# Creating your own settings
To create your own setting, create a method with the OptionsSetting attribute. For more information visit [Creating your own setting](https://github.com/DockFrankenstein/qASIC/wiki/Creating-your-own-setting)